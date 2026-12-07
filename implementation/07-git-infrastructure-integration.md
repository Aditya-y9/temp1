# Git Infrastructure Integration Implementation Plan

## Overview
Implement git-native agent workflow management inspired by Entire's approach - creating audit trails, decision history, and rollback capabilities through git infrastructure rather than external databases.

## Business Value
- Full audit trail of all agent decisions and actions
- Native rollback capability via git history
- Zero external dependencies for history/versioning
- Transparent decision-making visible in commits
- Compliance-friendly with built-in audit logs
- Familiar tooling (git) for debugging and inspection

## Architecture

```
Git-Native Agent Infrastructure:
┌─────────────────────────────────────────────────┐
│                 Agent Actions                    │
└────────────────┬────────────────────────────────┘
                 │
        ┌────────▼────────┐
        │ Git Trail       │
        │ Manager         │
        └────────┬────────┘
                 │
     ┌───────────┴───────────┐
     │                       │
┌────▼────┐          ┌──────▼──────┐
│ Atomic  │          │ Metadata    │
│ Commits │          │ Branches    │
└────┬────┘          └──────┬──────┘
     │                      │
     │  ┌────────────────┐  │
     └─►│ Git Repository │◄─┘
        │  .agent/       │
        │  trails/       │
        └────────┬────────┘
                 │
        ┌────────▼────────┐
        │ History Query   │
        │ & Rollback      │
        └─────────────────┘
```

## Technical Specification

### 1. Agent Trail System

```typescript
interface AgentTrail {
  id: string;
  timestamp: string;
  agent: {
    id: string;
    role: string;
    version: string;
  };
  action: {
    type: 'code_change' | 'test_run' | 'decision' | 'approval_request' | 'rollback';
    description: string;
    reasoning: string;
  };
  context: {
    task: string;
    conversationId: string;
    parentTrailId?: string;
  };
  changes: {
    files: Array<{
      path: string;
      operation: 'create' | 'modify' | 'delete';
      linesAdded: number;
      linesRemoved: number;
    }>;
    totalImpact: {
      filesChanged: number;
      linesAdded: number;
      linesRemoved: number;
    };
  };
  outcome: {
    success: boolean;
    testsRun?: number;
    testsPassed?: number;
    errors?: string[];
  };
  metadata: {
    duration: number;
    llmCalls: number;
    tokensUsed: number;
    cost?: number;
  };
}

class GitTrailManager {
  constructor(
    private gitService: GitService,
    private workspace: string
  ) {}
  
  async recordTrail(trail: AgentTrail): Promise<string> {
    // Create a dedicated commit for this agent action
    const commitMessage = this.formatTrailCommit(trail);
    
    // Stage changes
    await this.gitService.stageChanges(trail.changes.files.map(f => f.path));
    
    // Store trail metadata in .agent/trails/
    const trailFile = `.agent/trails/${trail.id}.json`;
    await this.gitService.writeFile(trailFile, JSON.stringify(trail, null, 2));
    await this.gitService.stageChanges([trailFile]);
    
    // Create commit with structured message
    const commitSha = await this.gitService.commit(commitMessage, {
      author: `${trail.agent.role} Agent <agent@ai-sdlc>`,
      metadata: {
        'agent-id': trail.agent.id,
        'agent-role': trail.agent.role,
        'trail-id': trail.id,
        'action-type': trail.action.type,
        'conversation-id': trail.context.conversationId
      }
    });
    
    console.log(`✓ Trail recorded: ${trail.id} (${commitSha.substring(0, 7)})`);
    
    return commitSha;
  }
  
  private formatTrailCommit(trail: AgentTrail): string {
    const header = `[${trail.agent.role}] ${trail.action.description}`;
    
    const body = `
${trail.action.reasoning}

Action: ${trail.action.type}
Agent: ${trail.agent.id} (${trail.agent.role})
Task: ${trail.context.task}
Conversation: ${trail.context.conversationId}

Changes:
${trail.changes.files.map(f => 
  `  ${f.operation.toUpperCase()}: ${f.path} (+${f.linesAdded}/-${f.linesRemoved})`
).join('\n')}

Impact: ${trail.changes.totalImpact.filesChanged} files, +${trail.changes.totalImpact.linesAdded}/-${trail.changes.totalImpact.linesRemoved} lines

${trail.outcome.success ? '✓ Success' : '✗ Failed'}
${trail.outcome.testsRun ? `Tests: ${trail.outcome.testsPassed}/${trail.outcome.testsRun} passed` : ''}
${trail.outcome.errors ? `Errors:\n${trail.outcome.errors.map(e => `  - ${e}`).join('\n')}` : ''}

Trail-Id: ${trail.id}
Duration: ${trail.metadata.duration}ms
LLM-Calls: ${trail.metadata.llmCalls}
Tokens: ${trail.metadata.tokensUsed}
${trail.metadata.cost ? `Cost: $${trail.metadata.cost.toFixed(4)}` : ''}
    `.trim();
    
    return `${header}\n\n${body}`;
  }
  
  async queryTrails(query: TrailQuery): Promise<AgentTrail[]> {
    const trails: AgentTrail[] = [];
    
    // Read trail metadata files
    const trailFiles = await this.gitService.listFiles('.agent/trails');
    
    for (const file of trailFiles) {
      if (!file.endsWith('.json')) continue;
      
      const content = await this.gitService.readFile(file);
      const trail: AgentTrail = JSON.parse(content);
      
      // Apply filters
      if (query.agentRole && trail.agent.role !== query.agentRole) continue;
      if (query.actionType && trail.action.type !== query.actionType) continue;
      if (query.conversationId && trail.context.conversationId !== query.conversationId) continue;
      if (query.since && new Date(trail.timestamp) < new Date(query.since)) continue;
      if (query.until && new Date(trail.timestamp) > new Date(query.until)) continue;
      if (query.success !== undefined && trail.outcome.success !== query.success) continue;
      
      trails.push(trail);
    }
    
    // Sort by timestamp (newest first)
    trails.sort((a, b) => 
      new Date(b.timestamp).getTime() - new Date(a.timestamp).getTime()
    );
    
    return trails.slice(0, query.limit || 50);
  }
  
  async getTrailChain(trailId: string): Promise<AgentTrail[]> {
    // Get the specified trail
    const trail = await this.getTrail(trailId);
    if (!trail) return [];
    
    // Build chain by following parent references
    const chain: AgentTrail[] = [trail];
    let current = trail;
    
    while (current.context.parentTrailId) {
      const parent = await this.getTrail(current.context.parentTrailId);
      if (!parent) break;
      
      chain.unshift(parent);
      current = parent;
    }
    
    return chain;
  }
  
  async getTrail(trailId: string): Promise<AgentTrail | null> {
    const trailFile = `.agent/trails/${trailId}.json`;
    
    try {
      const content = await this.gitService.readFile(trailFile);
      return JSON.parse(content);
    } catch (error) {
      return null;
    }
  }
  
  async rollbackToTrail(trailId: string): Promise<void> {
    // Find the commit associated with this trail
    const commits = await this.gitService.log({
      grepMessage: `Trail-Id: ${trailId}`
    });
    
    if (commits.length === 0) {
      throw new Error(`No commit found for trail ${trailId}`);
    }
    
    const targetCommit = commits[0];
    
    // Create a new branch for rollback
    const rollbackBranch = `rollback/${trailId}-${Date.now()}`;
    await this.gitService.createBranch(rollbackBranch);
    await this.gitService.checkout(rollbackBranch);
    
    // Revert to that commit
    await this.gitService.reset(targetCommit.sha, { hard: true });
    
    // Record rollback trail
    await this.recordTrail({
      id: generateId(),
      timestamp: new Date().toISOString(),
      agent: {
        id: 'system',
        role: 'rollback-manager',
        version: '1.0.0'
      },
      action: {
        type: 'rollback',
        description: `Rollback to trail ${trailId}`,
        reasoning: `User requested rollback to previous state`
      },
      context: {
        task: 'rollback',
        conversationId: generateId(),
        parentTrailId: trailId
      },
      changes: {
        files: [],
        totalImpact: { filesChanged: 0, linesAdded: 0, linesRemoved: 0 }
      },
      outcome: {
        success: true
      },
      metadata: {
        duration: 0,
        llmCalls: 0,
        tokensUsed: 0
      }
    });
    
    console.log(`✓ Rolled back to trail ${trailId} on branch ${rollbackBranch}`);
  }
}

interface TrailQuery {
  agentRole?: string;
  actionType?: string;
  conversationId?: string;
  since?: string;
  until?: string;
  success?: boolean;
  limit?: number;
}
```

### 2. Git Service Abstraction

```typescript
class GitService {
  constructor(private workspacePath: string) {}
  
  async init(): Promise<void> {
    await this.exec('git init');
    
    // Create .agent directory structure
    await this.createDirectory('.agent/trails');
    await this.createDirectory('.agent/metadata');
    
    // Create .gitignore for sensitive data
    await this.writeFile('.agent/.gitignore', [
      'secrets/',
      '*.key',
      'credentials.json'
    ].join('\n'));
  }
  
  async stageChanges(files: string[]): Promise<void> {
    for (const file of files) {
      await this.exec(`git add "${file}"`);
    }
  }
  
  async commit(message: string, options?: CommitOptions): Promise<string> {
    let cmd = 'git commit -m';
    
    // Add author if specified
    if (options?.author) {
      cmd += ` --author="${options.author}"`;
    }
    
    // Escape message for shell
    const escapedMessage = message.replace(/"/g, '\\"');
    cmd += ` "${escapedMessage}"`;
    
    // Add git trailers for metadata
    if (options?.metadata) {
      for (const [key, value] of Object.entries(options.metadata)) {
        cmd += ` --trailer "${key}: ${value}"`;
      }
    }
    
    const output = await this.exec(cmd);
    
    // Extract commit SHA
    const shaMatch = output.match(/\[.+\s+([a-f0-9]+)\]/);
    return shaMatch ? shaMatch[1] : '';
  }
  
  async log(options?: LogOptions): Promise<GitCommit[]> {
    let cmd = 'git log --format=%H%n%an%n%ae%n%at%n%s%n%b%n--END--';
    
    if (options?.grepMessage) {
      cmd += ` --grep="${options.grepMessage}"`;
    }
    
    if (options?.author) {
      cmd += ` --author="${options.author}"`;
    }
    
    if (options?.since) {
      cmd += ` --since="${options.since}"`;
    }
    
    if (options?.limit) {
      cmd += ` -n ${options.limit}`;
    }
    
    const output = await this.exec(cmd);
    
    // Parse commits
    const commits: GitCommit[] = [];
    const commitBlocks = output.split('--END--\n').filter(b => b.trim());
    
    for (const block of commitBlocks) {
      const lines = block.split('\n');
      commits.push({
        sha: lines[0],
        author: { name: lines[1], email: lines[2] },
        timestamp: parseInt(lines[3]) * 1000,
        subject: lines[4],
        body: lines.slice(5).join('\n').trim()
      });
    }
    
    return commits;
  }
  
  async createBranch(name: string, startPoint?: string): Promise<void> {
    let cmd = `git branch "${name}"`;
    if (startPoint) {
      cmd += ` "${startPoint}"`;
    }
    await this.exec(cmd);
  }
  
  async checkout(ref: string): Promise<void> {
    await this.exec(`git checkout "${ref}"`);
  }
  
  async reset(ref: string, options?: { hard?: boolean }): Promise<void> {
    let cmd = `git reset "${ref}"`;
    if (options?.hard) {
      cmd += ' --hard';
    }
    await this.exec(cmd);
  }
  
  async diff(options?: DiffOptions): Promise<string> {
    let cmd = 'git diff';
    
    if (options?.staged) {
      cmd += ' --staged';
    }
    
    if (options?.ref) {
      cmd += ` "${options.ref}"`;
    }
    
    if (options?.files) {
      cmd += ` -- ${options.files.map(f => `"${f}"`).join(' ')}`;
    }
    
    return await this.exec(cmd);
  }
  
  async listFiles(directory: string): Promise<string[]> {
    try {
      const output = await this.exec(`git ls-files "${directory}"`);
      return output.split('\n').filter(line => line.trim().length > 0);
    } catch (error) {
      return [];
    }
  }
  
  async readFile(path: string, ref?: string): Promise<string> {
    if (ref) {
      return await this.exec(`git show "${ref}:${path}"`);
    } else {
      const fs = require('fs').promises;
      return await fs.readFile(`${this.workspacePath}/${path}`, 'utf-8');
    }
  }
  
  async writeFile(path: string, content: string): Promise<void> {
    const fs = require('fs').promises;
    const fullPath = `${this.workspacePath}/${path}`;
    
    // Ensure directory exists
    const dir = fullPath.substring(0, fullPath.lastIndexOf('/'));
    await fs.mkdir(dir, { recursive: true });
    
    await fs.writeFile(fullPath, content, 'utf-8');
  }
  
  async createDirectory(path: string): Promise<void> {
    const fs = require('fs').promises;
    await fs.mkdir(`${this.workspacePath}/${path}`, { recursive: true });
  }
  
  private async exec(command: string): Promise<string> {
    const { exec } = require('child_process');
    const { promisify } = require('util');
    const execAsync = promisify(exec);
    
    try {
      const { stdout } = await execAsync(command, {
        cwd: this.workspacePath
      });
      return stdout;
    } catch (error: any) {
      throw new Error(`Git command failed: ${command}\n${error.message}`);
    }
  }
}

interface CommitOptions {
  author?: string;
  metadata?: Record<string, string>;
}

interface LogOptions {
  grepMessage?: string;
  author?: string;
  since?: string;
  limit?: number;
}

interface DiffOptions {
  staged?: boolean;
  ref?: string;
  files?: string[];
}

interface GitCommit {
  sha: string;
  author: {
    name: string;
    email: string;
  };
  timestamp: number;
  subject: string;
  body: string;
}
```

### 3. Agent Integration

```typescript
class AgentWithGitTrail {
  constructor(
    private agentId: string,
    private agentRole: string,
    private trailManager: GitTrailManager
  ) {}
  
  async executeAction(
    action: AgentAction,
    context: ActionContext
  ): Promise<ActionResult> {
    const trailId = generateId();
    const startTime = Date.now();
    
    // Record action start
    console.log(`[${this.agentRole}] Starting: ${action.description}`);
    
    try {
      // Execute the actual action
      const result = await this.performAction(action);
      
      // Calculate impact
      const changes = await this.calculateChanges(result.modifiedFiles);
      
      // Record successful trail
      await this.trailManager.recordTrail({
        id: trailId,
        timestamp: new Date().toISOString(),
        agent: {
          id: this.agentId,
          role: this.agentRole,
          version: '1.0.0'
        },
        action: {
          type: action.type,
          description: action.description,
          reasoning: action.reasoning
        },
        context: {
          task: context.taskId,
          conversationId: context.conversationId,
          parentTrailId: context.parentTrailId
        },
        changes,
        outcome: {
          success: true,
          testsRun: result.testsRun,
          testsPassed: result.testsPassed
        },
        metadata: {
          duration: Date.now() - startTime,
          llmCalls: result.llmCalls,
          tokensUsed: result.tokensUsed,
          cost: result.cost
        }
      });
      
      return { success: true, trailId, ...result };
      
    } catch (error: any) {
      // Record failed trail
      await this.trailManager.recordTrail({
        id: trailId,
        timestamp: new Date().toISOString(),
        agent: {
          id: this.agentId,
          role: this.agentRole,
          version: '1.0.0'
        },
        action: {
          type: action.type,
          description: action.description,
          reasoning: action.reasoning
        },
        context: {
          task: context.taskId,
          conversationId: context.conversationId,
          parentTrailId: context.parentTrailId
        },
        changes: {
          files: [],
          totalImpact: { filesChanged: 0, linesAdded: 0, linesRemoved: 0 }
        },
        outcome: {
          success: false,
          errors: [error.message]
        },
        metadata: {
          duration: Date.now() - startTime,
          llmCalls: 0,
          tokensUsed: 0
        }
      });
      
      throw error;
    }
  }
  
  private async performAction(action: AgentAction): Promise<any> {
    // Actual implementation logic
    return {};
  }
  
  private async calculateChanges(files: string[]): Promise<any> {
    // Calculate file changes from git diff
    return {
      files: [],
      totalImpact: { filesChanged: 0, linesAdded: 0, linesRemoved: 0 }
    };
  }
}
```

### 4. Trail Visualization

```typescript
class TrailVisualizer {
  async generateTimeline(trails: AgentTrail[]): Promise<string> {
    let timeline = '\nAgent Activity Timeline\n';
    timeline += '='.repeat(80) + '\n\n';
    
    for (const trail of trails) {
      const time = new Date(trail.timestamp).toLocaleString();
      const status = trail.outcome.success ? '✓' : '✗';
      
      timeline += `${status} ${time} | [${trail.agent.role}] ${trail.action.description}\n`;
      timeline += `  Trail: ${trail.id.substring(0, 8)}\n`;
      timeline += `  Impact: ${trail.changes.totalImpact.filesChanged} files, +${trail.changes.totalImpact.linesAdded}/-${trail.changes.totalImpact.linesRemoved}\n`;
      
      if (trail.outcome.testsRun) {
        timeline += `  Tests: ${trail.outcome.testsPassed}/${trail.outcome.testsRun} passed\n`;
      }
      
      timeline += '\n';
    }
    
    return timeline;
  }
  
  async generateGraph(trails: AgentTrail[]): Promise<string> {
    // Generate ASCII graph of trail dependencies
    let graph = '\nTrail Dependency Graph\n';
    graph += '='.repeat(80) + '\n\n';
    
    // Build dependency tree
    const trailMap = new Map(trails.map(t => [t.id, t]));
    const roots = trails.filter(t => !t.context.parentTrailId);
    
    for (const root of roots) {
      graph += this.renderTrailNode(root, trailMap, 0);
    }
    
    return graph;
  }
  
  private renderTrailNode(
    trail: AgentTrail,
    trailMap: Map<string, AgentTrail>,
    depth: number
  ): string {
    const indent = '  '.repeat(depth);
    const icon = trail.outcome.success ? '✓' : '✗';
    
    let output = `${indent}${icon} [${trail.agent.role}] ${trail.action.description}\n`;
    output += `${indent}  ${trail.id.substring(0, 8)} | ${trail.changes.totalImpact.filesChanged} files\n`;
    
    // Find children
    const children = Array.from(trailMap.values())
      .filter(t => t.context.parentTrailId === trail.id);
    
    for (const child of children) {
      output += this.renderTrailNode(child, trailMap, depth + 1);
    }
    
    return output;
  }
}
```

## Implementation Phases

### Phase 1: Git Service Foundation (Week 1)
- [ ] Implement GitService class
- [ ] Add commit, log, branch operations
- [ ] Test git command execution
- [ ] Error handling and validation

### Phase 2: Trail Recording (Week 2)
- [ ] Build GitTrailManager
- [ ] Implement trail metadata format
- [ ] Create trail recording workflow
- [ ] Add .agent/ directory structure

### Phase 3: Query & History (Week 3)
- [ ] Implement trail querying
- [ ] Build trail chain traversal
- [ ] Add filtering and sorting
- [ ] Create visualization tools

### Phase 4: Rollback System (Week 4)
- [ ] Implement rollback functionality
- [ ] Add branch management
- [ ] Create rollback UI
- [ ] Safety checks and confirmations

### Phase 5: Agent Integration (Week 5)
- [ ] Integrate with multi-agent system
- [ ] Add trail recording to all agents
- [ ] Update orchestrator
- [ ] End-to-end testing

## Success Metrics

### Reliability
- 100% of agent actions recorded
- Trail query time: < 1 second
- Rollback success rate: > 99%

### Storage
- Trail overhead: < 1MB per 100 actions
- Git repo size growth: < 10MB per day

### Usability
- Trail lookup time: < 2 seconds
- Visualization generation: < 5 seconds

## Documentation
- Git trail structure reference
- Rollback procedure guide
- Trail query API documentation
- Visualization examples

## Next Steps
1. Initialize git repository structure
2. Create .agent/ directory schema
3. Begin Phase 1 implementation
4. Set up test repository
