# Protocol Integration Layer Implementation Plan

## Overview
Implement industry-standard agent communication protocols (MCP, A2A, A2UI, AG-UI) to enable multi-agent coordination, external tool integration, and ecosystem interoperability as defined by 2026 standards.

## Business Value
- Interoperability with external AI agents and tools
- Future-proof architecture aligned with emerging standards
- Ecosystem integration (Anthropic MCP servers, OpenAI tools)
- Modular agent composition and marketplace readiness
- Reduces vendor lock-in for enterprise customers

## Architecture

```
Protocol Integration Layer:
┌─────────────────────────────────────────────────┐
│          Agent Communication Hub                 │
├─────────────────────────────────────────────────┤
│                                                  │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐     │
│  │   MCP    │  │   A2A    │  │  A2UI    │     │
│  │ Client   │  │ Protocol │  │ Bridge   │     │
│  └────┬─────┘  └────┬─────┘  └────┬─────┘     │
│       │             │              │            │
│  ┌────▼─────────────▼──────────────▼─────┐    │
│  │      Unified Message Router           │    │
│  │   (Protocol Translation & Routing)    │    │
│  └────┬──────────────────────────────────┘    │
│       │                                        │
│  ┌────▼─────────────────────────────────┐    │
│  │   Internal Agent Communication Bus    │    │
│  └────┬──────────────────────────────────┘    │
└───────┼────────────────────────────────────────┘
        │
   ┌────▼────┐  ┌────────┐  ┌────────┐
   │ Planner │  │ Coder  │  │ Tester │
   │  Agent  │  │ Agent  │  │ Agent  │
   └─────────┘  └────────┘  └────────┘
```

## Technical Specification

### 1. Model Context Protocol (MCP) Integration

MCP enables agents to access external tools and data sources through standardized servers.

```typescript
// MCP Client Implementation
import { Client } from '@modelcontextprotocol/sdk/client/index.js';
import { StdioClientTransport } from '@modelcontextprotocol/sdk/client/stdio.js';

class MCPClientManager {
  private clients: Map<string, Client> = new Map();
  private transports: Map<string, StdioClientTransport> = new Map();
  
  async connectToServer(serverName: string, config: MCPServerConfig): Promise<void> {
    // Create transport
    const transport = new StdioClientTransport({
      command: config.command,
      args: config.args,
      env: config.env
    });
    
    // Create client
    const client = new Client({
      name: 'ai-sdlc-agent',
      version: '1.0.0'
    }, {
      capabilities: {
        tools: {},
        resources: {},
        prompts: {}
      }
    });
    
    // Connect
    await client.connect(transport);
    
    // Store references
    this.clients.set(serverName, client);
    this.transports.set(serverName, transport);
    
    console.log(`Connected to MCP server: ${serverName}`);
    console.log(`Available tools:`, await client.listTools());
  }
  
  async callTool(serverName: string, toolName: string, args: any): Promise<any> {
    const client = this.clients.get(serverName);
    if (!client) {
      throw new Error(`MCP server ${serverName} not connected`);
    }
    
    const result = await client.callTool({
      name: toolName,
      arguments: args
    });
    
    return result;
  }
  
  async readResource(serverName: string, uri: string): Promise<string> {
    const client = this.clients.get(serverName);
    if (!client) {
      throw new Error(`MCP server ${serverName} not connected`);
    }
    
    const result = await client.readResource({ uri });
    return result.contents[0].text;
  }
  
  async getPrompt(serverName: string, promptName: string, args?: any): Promise<string> {
    const client = this.clients.get(serverName);
    if (!client) {
      throw new Error(`MCP server ${serverName} not connected`);
    }
    
    const result = await client.getPrompt({
      name: promptName,
      arguments: args
    });
    
    return result.messages.map(m => m.content.text).join('\n');
  }
  
  async disconnect(serverName: string): Promise<void> {
    const client = this.clients.get(serverName);
    const transport = this.transports.get(serverName);
    
    if (client) {
      await client.close();
      this.clients.delete(serverName);
    }
    
    if (transport) {
      await transport.close();
      this.transports.delete(serverName);
    }
  }
  
  async disconnectAll(): Promise<void> {
    const servers = Array.from(this.clients.keys());
    await Promise.all(servers.map(s => this.disconnect(s)));
  }
}

// Usage in agent
class CoderAgent {
  constructor(private mcpManager: MCPClientManager) {}
  
  async implementFeature(task: Task): Promise<void> {
    // Use filesystem MCP server
    const files = await this.mcpManager.callTool('filesystem', 'list_files', {
      path: task.targetDirectory
    });
    
    // Use GitHub MCP server for context
    const prContext = await this.mcpManager.callTool('github', 'get_pull_request', {
      owner: 'myorg',
      repo: 'myrepo',
      pr_number: task.prNumber
    });
    
    // Generate code with LLM
    const prompt = await this.mcpManager.getPrompt('code-generation', 'implement', {
      task: task.description,
      files: files,
      context: prContext
    });
    
    // Write result
    await this.mcpManager.callTool('filesystem', 'write_file', {
      path: task.outputPath,
      content: generatedCode
    });
  }
}
```

### 2. Agent-to-Agent (A2A) Protocol

A2A enables structured communication between autonomous agents.

```typescript
// A2A Message Format
interface A2AMessage {
  id: string;
  timestamp: string;
  sender: AgentIdentity;
  recipient: AgentIdentity;
  conversationId: string;
  messageType: 'request' | 'response' | 'notification' | 'query';
  priority: 'low' | 'normal' | 'high' | 'urgent';
  payload: {
    action?: string;
    data?: any;
    context?: Record<string, any>;
    capabilities?: string[];
  };
  metadata: {
    requestId?: string;
    correlationId?: string;
    ttl?: number;
    requiresAck?: boolean;
  };
}

interface AgentIdentity {
  id: string;
  role: string;
  capabilities: string[];
  endpoint?: string;
}

// A2A Protocol Handler
class A2AProtocolHandler {
  private messageQueue: A2AMessage[] = [];
  private subscriptions: Map<string, Set<(msg: A2AMessage) => void>> = new Map();
  private agents: Map<string, AgentIdentity> = new Map();
  
  registerAgent(identity: AgentIdentity): void {
    this.agents.set(identity.id, identity);
    console.log(`Registered agent: ${identity.id} (${identity.role})`);
  }
  
  async sendMessage(message: A2AMessage): Promise<void> {
    // Validate recipient exists
    if (!this.agents.has(message.recipient.id)) {
      throw new Error(`Unknown recipient: ${message.recipient.id}`);
    }
    
    // Add to queue
    this.messageQueue.push(message);
    
    // Notify subscribers
    const topic = `agent.${message.recipient.id}`;
    const handlers = this.subscriptions.get(topic) || new Set();
    
    for (const handler of handlers) {
      try {
        await handler(message);
      } catch (error) {
        console.error(`Error in message handler:`, error);
      }
    }
    
    // Log for observability
    console.log(`A2A: ${message.sender.role} → ${message.recipient.role}: ${message.messageType}`);
  }
  
  subscribe(agentId: string, handler: (msg: A2AMessage) => void): () => void {
    const topic = `agent.${agentId}`;
    
    if (!this.subscriptions.has(topic)) {
      this.subscriptions.set(topic, new Set());
    }
    
    this.subscriptions.get(topic)!.add(handler);
    
    // Return unsubscribe function
    return () => {
      this.subscriptions.get(topic)?.delete(handler);
    };
  }
  
  async queryCapabilities(agentId: string): Promise<string[]> {
    const agent = this.agents.get(agentId);
    if (!agent) {
      throw new Error(`Unknown agent: ${agentId}`);
    }
    
    return agent.capabilities;
  }
  
  async findAgentByCapability(capability: string): Promise<AgentIdentity[]> {
    return Array.from(this.agents.values())
      .filter(agent => agent.capabilities.includes(capability));
  }
  
  async requestAction(
    sender: AgentIdentity,
    recipient: AgentIdentity,
    action: string,
    data: any
  ): Promise<A2AMessage> {
    const message: A2AMessage = {
      id: generateId(),
      timestamp: new Date().toISOString(),
      sender,
      recipient,
      conversationId: generateId(),
      messageType: 'request',
      priority: 'normal',
      payload: { action, data },
      metadata: {
        requestId: generateId(),
        requiresAck: true,
        ttl: 300000 // 5 minutes
      }
    };
    
    await this.sendMessage(message);
    
    // Wait for response (simplified - real impl would use promises/callbacks)
    return new Promise((resolve) => {
      const unsubscribe = this.subscribe(sender.id, (msg) => {
        if (msg.metadata.requestId === message.metadata.requestId && 
            msg.messageType === 'response') {
          unsubscribe();
          resolve(msg);
        }
      });
      
      // Timeout
      setTimeout(() => {
        unsubscribe();
        resolve({
          ...message,
          messageType: 'response',
          payload: { error: 'Request timeout' }
        });
      }, message.metadata.ttl);
    });
  }
}

// Example: Planner delegates to Coder
class PlannerAgent {
  constructor(
    private identity: AgentIdentity,
    private a2a: A2AProtocolHandler
  ) {
    // Subscribe to responses
    this.a2a.subscribe(identity.id, this.handleMessage.bind(this));
  }
  
  async delegateImplementation(task: Task): Promise<void> {
    // Find coder agent
    const coders = await this.a2a.findAgentByCapability('code-implementation');
    if (coders.length === 0) {
      throw new Error('No coder agent available');
    }
    
    const coder = coders[0];
    
    // Send implementation request
    const response = await this.a2a.requestAction(
      this.identity,
      coder,
      'implement',
      {
        task: task.description,
        targetFiles: task.files,
        requirements: task.requirements
      }
    );
    
    if (response.payload.error) {
      console.error(`Implementation failed:`, response.payload.error);
      return;
    }
    
    console.log(`Implementation completed:`, response.payload.data);
  }
  
  private handleMessage(message: A2AMessage): void {
    console.log(`Planner received message:`, message);
    // Handle incoming messages
  }
}
```

### 3. Agent-to-UI (A2UI) Bridge

A2UI enables bidirectional communication between agents and human interfaces.

```typescript
// A2UI Message Types
interface A2UIMessage {
  type: 'progress' | 'approval_request' | 'question' | 'notification' | 'error';
  agentId: string;
  conversationId: string;
  timestamp: string;
  payload: any;
}

interface ApprovalRequest {
  action: string;
  description: string;
  impact: {
    files: string[];
    linesChanged: number;
    riskLevel: 'low' | 'medium' | 'high';
  };
  options: Array<{
    label: string;
    value: string;
    isDefault?: boolean;
  }>;
}

class A2UIBridge {
  private eventEmitter = new EventEmitter();
  private pendingApprovals: Map<string, {
    request: ApprovalRequest;
    resolve: (value: string) => void;
  }> = new Map();
  
  // Agent → UI: Send update
  emitProgress(agentId: string, progress: ProgressUpdate): void {
    this.emit({
      type: 'progress',
      agentId,
      conversationId: progress.conversationId,
      timestamp: new Date().toISOString(),
      payload: progress
    });
  }
  
  // Agent → UI: Request approval
  async requestApproval(agentId: string, request: ApprovalRequest): Promise<string> {
    const requestId = generateId();
    
    return new Promise((resolve) => {
      this.pendingApprovals.set(requestId, { request, resolve });
      
      this.emit({
        type: 'approval_request',
        agentId,
        conversationId: request.conversationId,
        timestamp: new Date().toISOString(),
        payload: { requestId, ...request }
      });
      
      // Timeout after 5 minutes
      setTimeout(() => {
        if (this.pendingApprovals.has(requestId)) {
          this.pendingApprovals.delete(requestId);
          resolve('timeout');
        }
      }, 300000);
    });
  }
  
  // Agent → UI: Ask question
  async askQuestion(agentId: string, question: string, options?: string[]): Promise<string> {
    const questionId = generateId();
    
    return new Promise((resolve) => {
      const handler = (response: any) => {
        if (response.questionId === questionId) {
          this.eventEmitter.off('user_response', handler);
          resolve(response.answer);
        }
      };
      
      this.eventEmitter.on('user_response', handler);
      
      this.emit({
        type: 'question',
        agentId,
        conversationId: generateId(),
        timestamp: new Date().toISOString(),
        payload: { questionId, question, options }
      });
    });
  }
  
  // UI → Agent: User response
  submitApproval(requestId: string, decision: string): void {
    const approval = this.pendingApprovals.get(requestId);
    if (approval) {
      approval.resolve(decision);
      this.pendingApprovals.delete(requestId);
    }
  }
  
  // UI → Agent: User question answer
  submitAnswer(questionId: string, answer: string): void {
    this.eventEmitter.emit('user_response', { questionId, answer });
  }
  
  // UI subscription
  onMessage(handler: (message: A2UIMessage) => void): () => void {
    this.eventEmitter.on('a2ui_message', handler);
    return () => this.eventEmitter.off('a2ui_message', handler);
  }
  
  private emit(message: A2UIMessage): void {
    this.eventEmitter.emit('a2ui_message', message);
  }
}

// VS Code Extension Integration
function integrateA2UIWithVSCode(bridge: A2UIBridge, panel: vscode.WebviewPanel) {
  // Forward agent messages to webview
  bridge.onMessage((message) => {
    panel.webview.postMessage({
      type: 'agent_message',
      message
    });
  });
  
  // Handle webview responses
  panel.webview.onDidReceiveMessage((message) => {
    switch (message.command) {
      case 'approve':
        bridge.submitApproval(message.requestId, message.decision);
        break;
      case 'answer':
        bridge.submitAnswer(message.questionId, message.answer);
        break;
    }
  });
}
```

### 4. Unified Protocol Router

```typescript
// Protocol Router - translates between protocols
class ProtocolRouter {
  constructor(
    private mcpManager: MCPClientManager,
    private a2aHandler: A2AProtocolHandler,
    private a2uiBridge: A2UIBridge
  ) {}
  
  async routeMessage(source: 'mcp' | 'a2a' | 'a2ui', message: any): Promise<any> {
    // MCP tool call → A2A agent request
    if (source === 'mcp' && message.type === 'tool_call') {
      return this.mcpToA2A(message);
    }
    
    // A2A agent response → MCP tool result
    if (source === 'a2a' && message.messageType === 'response') {
      return this.a2aToMCP(message);
    }
    
    // A2A progress → A2UI notification
    if (source === 'a2a' && message.messageType === 'notification') {
      return this.a2aToA2UI(message);
    }
    
    // A2UI user action → A2A agent message
    if (source === 'a2ui' && message.type === 'user_action') {
      return this.a2uiToA2A(message);
    }
    
    throw new Error(`Unknown routing: ${source} → ${message.type}`);
  }
  
  private async mcpToA2A(mcpMessage: any): Promise<A2AMessage> {
    // Find agent capable of handling this tool
    const capability = `mcp:${mcpMessage.tool}`;
    const agents = await this.a2aHandler.findAgentByCapability(capability);
    
    if (agents.length === 0) {
      throw new Error(`No agent can handle MCP tool: ${mcpMessage.tool}`);
    }
    
    // Create A2A request
    const a2aMessage: A2AMessage = {
      id: generateId(),
      timestamp: new Date().toISOString(),
      sender: { id: 'mcp-bridge', role: 'bridge', capabilities: [] },
      recipient: agents[0],
      conversationId: mcpMessage.conversationId || generateId(),
      messageType: 'request',
      priority: 'normal',
      payload: {
        action: mcpMessage.tool,
        data: mcpMessage.arguments
      },
      metadata: {
        requestId: mcpMessage.id,
        requiresAck: true
      }
    };
    
    await this.a2aHandler.sendMessage(a2aMessage);
    return a2aMessage;
  }
  
  private a2aToMCP(a2aMessage: A2AMessage): any {
    return {
      id: a2aMessage.metadata.requestId,
      result: a2aMessage.payload.data,
      error: a2aMessage.payload.error
    };
  }
  
  private a2aToA2UI(a2aMessage: A2AMessage): void {
    this.a2uiBridge.emitProgress(
      a2aMessage.sender.id,
      a2aMessage.payload.data
    );
  }
  
  private async a2uiToA2A(uiMessage: any): Promise<void> {
    const a2aMessage: A2AMessage = {
      id: generateId(),
      timestamp: new Date().toISOString(),
      sender: { id: 'ui-bridge', role: 'bridge', capabilities: [] },
      recipient: { id: uiMessage.targetAgent, role: '', capabilities: [] },
      conversationId: uiMessage.conversationId,
      messageType: 'notification',
      priority: 'normal',
      payload: {
        action: uiMessage.action,
        data: uiMessage.data
      },
      metadata: {}
    };
    
    await this.a2aHandler.sendMessage(a2aMessage);
  }
}
```

### 5. Configuration and Discovery

```typescript
// Protocol Configuration
interface ProtocolConfig {
  mcp: {
    servers: Array<{
      name: string;
      command: string;
      args: string[];
      env?: Record<string, string>;
      autoStart: boolean;
    }>;
  };
  a2a: {
    enabled: boolean;
    discoveryEndpoint?: string;
    registryUrl?: string;
  };
  a2ui: {
    enabled: boolean;
    channels: Array<'vscode' | 'web' | 'cli'>;
  };
}

// Load from config file
const config: ProtocolConfig = {
  mcp: {
    servers: [
      {
        name: 'filesystem',
        command: 'npx',
        args: ['-y', '@modelcontextprotocol/server-filesystem', process.cwd()],
        autoStart: true
      },
      {
        name: 'github',
        command: 'npx',
        args: ['-y', '@modelcontextprotocol/server-github'],
        env: { GITHUB_TOKEN: process.env.GITHUB_TOKEN },
        autoStart: true
      },
      {
        name: 'postgres',
        command: 'npx',
        args: ['-y', '@modelcontextprotocol/server-postgres'],
        env: { DATABASE_URL: process.env.DATABASE_URL },
        autoStart: false
      }
    ]
  },
  a2a: {
    enabled: true,
    discoveryEndpoint: 'http://localhost:3000/agents'
  },
  a2ui: {
    enabled: true,
    channels: ['vscode', 'web']
  }
};

// Initialize protocols
async function initializeProtocols(config: ProtocolConfig) {
  const mcpManager = new MCPClientManager();
  const a2aHandler = new A2AProtocolHandler();
  const a2uiBridge = new A2UIBridge();
  const router = new ProtocolRouter(mcpManager, a2aHandler, a2uiBridge);
  
  // Start MCP servers
  for (const server of config.mcp.servers) {
    if (server.autoStart) {
      await mcpManager.connectToServer(server.name, server);
    }
  }
  
  // Register agents with A2A
  if (config.a2a.enabled) {
    // Register local agents
    const agents = [
      { id: 'planner', role: 'planner', capabilities: ['task-decomposition', 'dependency-analysis'] },
      { id: 'coder', role: 'coder', capabilities: ['code-implementation', 'mcp:write_file'] },
      { id: 'tester', role: 'tester', capabilities: ['test-execution', 'bug-detection'] }
    ];
    
    agents.forEach(agent => a2aHandler.registerAgent(agent));
  }
  
  return { mcpManager, a2aHandler, a2uiBridge, router };
}
```

## Implementation Phases

### Phase 1: MCP Foundation (Weeks 1-2)
- [ ] Install MCP SDK dependencies
- [ ] Implement MCPClientManager
- [ ] Connect to basic servers (filesystem, git)
- [ ] Test tool calling from agents

### Phase 2: A2A Protocol (Weeks 3-4)
- [ ] Implement A2AProtocolHandler
- [ ] Define message schemas
- [ ] Enable agent-to-agent requests
- [ ] Add capability discovery

### Phase 3: A2UI Bridge (Week 5)
- [ ] Build A2UIBridge class
- [ ] Integrate with VS Code extension
- [ ] Implement approval flow
- [ ] Add progress notifications

### Phase 4: Protocol Router (Week 6)
- [ ] Implement unified router
- [ ] Add protocol translation
- [ ] Enable cross-protocol communication
- [ ] Integration testing

## Success Metrics

### Technical
- MCP server connection time: < 2 seconds
- A2A message latency: < 100ms
- Protocol translation overhead: < 50ms
- Support 10+ concurrent MCP servers

### Interoperability
- Connect to 5+ public MCP servers
- Exchange messages with external agents
- UI responsiveness maintained

### Reliability
- 99.9% message delivery rate
- Graceful degradation on server failures
- Automatic reconnection on disconnect

## Testing Strategy

### Unit Tests
```typescript
describe('MCPClientManager', () => {
  it('should connect to server', async () => {
    const manager = new MCPClientManager();
    await manager.connectToServer('test', {
      command: 'node',
      args: ['test-server.js']
    });
    expect(manager.clients.has('test')).toBe(true);
  });
  
  it('should call tools', async () => {
    const result = await manager.callTool('filesystem', 'read_file', {
      path: 'test.txt'
    });
    expect(result).toBeDefined();
  });
});

describe('A2AProtocolHandler', () => {
  it('should route messages', async () => {
    const handler = new A2AProtocolHandler();
    handler.registerAgent({ id: 'agent1', role: 'test', capabilities: [] });
    
    const received = new Promise((resolve) => {
      handler.subscribe('agent1', resolve);
    });
    
    await handler.sendMessage({
      sender: { id: 'agent2', role: 'test', capabilities: [] },
      recipient: { id: 'agent1', role: 'test', capabilities: [] },
      messageType: 'notification',
      payload: { data: 'test' }
    });
    
    const message = await received;
    expect(message.payload.data).toBe('test');
  });
});
```

### Integration Tests
- End-to-end agent collaboration via A2A
- MCP tool calling from agent workflows
- UI approval flow through A2UI
- Protocol router message translation

### Load Tests
- 100 messages/second through A2A
- 20 concurrent MCP tool calls
- 10 simultaneous approval requests

## Documentation
- Protocol integration guide
- MCP server setup instructions
- A2A message schema reference
- A2UI event catalog
- Example integrations with popular MCP servers

## Next Steps
1. Install MCP SDK and dependencies
2. Create protocol configuration file
3. Begin Phase 1 implementation
4. Set up test MCP servers
