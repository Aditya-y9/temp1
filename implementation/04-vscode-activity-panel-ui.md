# VS Code Activity Panel UI/UX Implementation Plan - Agentic Era

## Overview
Implement rich Activity Panel UI integrated with VS Code extension alongside Copilot chat, providing real-time agent action monitoring, progress tracking, and control capabilities as recommended by CHI 2026 research. This is part of a **layer on top of existing git optimized for the agentic era**, where AI agents (via VS Code Copilot / Claude Code Extension only) can make changes with automated quality guardrails and full git-native audit trails.

**Constraint**: LLM source is VS Code Copilot only or Claude Code Extension — no external API calls allowed. All evaluation, scoring, and gating logic must run locally or through the local LLM integration.

## Business Value
- Transparent agent actions build user trust through real-time visibility
- Real-time UI updates reduce uncertainty during agent execution
- Control buttons enable user override of agent actions
- Better separation of conversation from execution with dedicated UI panel
- Improved developer experience leads to higher adoption of agentic workflows
- Full git-native audit trail of every agent decision and quality evaluation

## Architecture

```
VS Code Window Layout:
┌─────────────────────────────────────────────────┐
│ Explorer │ Code Editor    │ Right Panel         │
│          │                ├──────────────────────│
│          │                │ Copilot Chat         │
│          │                │ (Conversation)       │
│          │                ├──────────────────────│
│          │                │ Agent Activity Panel │
│          │                │ (Webview)            │
└─────────────────────────────────────────────────┘
│ Status Bar: Agent: Testing auth (4/5) ⟳         │
└─────────────────────────────────────────────────┘
```

### Enhanced UI Components (Agentic Era)

#### Progress Section (Real-Time Monitoring)
```css
/* Progress Section - Enhanced for real-time monitoring */
.progress-section {
  margin-bottom: 20px;
}

.progress-label {
  font-size: 12px;
  color: var(--vscode-descriptionForeground);
  margin-bottom: 8px;
  display: flex;
  justify-content: space-between;
}

.progress-bar-container {
  height: 8px;
  background: var(--vscode-progressBar-background);
  border-radius: 4px;
  overflow: hidden;
  position: relative;
}

.progress-bar {
  height: 100%;
  background: var(--vscode-progressBar-foreground);
  border-radius: 4px;
  transition: width 0.3s ease;
  position: relative;
}

.progress-bar.indeterminate {
  width: 30%;
  animation: indeterminate 1.5s ease-in-out infinite;
}

@keyframes indeterminate {
  0% { transform: translateX(-100%); }
  100% { transform: translateX(400%); }
}

.progress-percentage {
  font-size: 11px;
  color: var(--vscode-descriptionForeground);
  margin-top: 2px;
}
```

#### Current Task Section (Enhanced Indicators)
```css
.current-task {
  padding: 12px;
  background: var(--vscode-editor-background);
  border-left: 3px solid var(--vscode-textLink-foreground);
  border-radius: 4px;
  margin-bottom: 16px;
  border-left-width: 4px;
}

.current-task-label {
  font-size: 11px;
  text-transform: uppercase;
  color: var(--vscode-descriptionForeground);
  margin-bottom: 4px;
  letter-spacing: 0.5px;
  display: flex;
  align-items: center;
}

.current-task-indicator {
  width: 12px;
  height: 12px;
  border-radius: 50%;
  margin-right: 6px;
  animation: pulse 2s ease-in-out infinite;
}

.current-task-indicator.success { background: var(--vscode-editor-foreground); }
.current-task-indicator.warning { background: var(--vscode-warning-foreground); }
.current-task-indicator.error { background: var(--vscode-errorForeground); }
```

#### Action Timeline (Agent Actions)
```css
.timeline-header {
  font-weight: 600;
  margin-bottom: 12px;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.timeline-filter {
  display: flex;
  gap: 8px;
  margin-bottom: 12px;
}

.filter-btn {
  padding: 4px 8px;
  font-size: 11px;
  background: var(--vscode-button-secondaryBackground);
  color: var(--vscode-button-secondaryForeground);
  border: none;
  border-radius: 3px;
  cursor: pointer;
}

.filter-btn.active {
  background: var(--vscode-button-background);
  color: var(--vscode-button-foreground);
}

.timeline {
  display: flex;
  flex-direction: column;
  gap: 8px;
  margin-bottom: 20px;
}

.timeline-item {
  display: flex;
  align-items: flex-start;
  gap: 12px;
}

.timeline-dot {
  width: 10px;
  height: 10px;
  border-radius: 50%;
  flex-shrink: 0;
}

.timeline-dot.completed { background: var(--vscode-editor-foreground); }
.timeline-dot.current { background: var(--vscode-textLink-foreground); animation: pulse 1.5s ease-in-out infinite; }
.timeline-dot.failed { background: var(--vscode-errorForeground); }

.timeline-desc { flex: 1; }

.timeline-action { white-space: nowrap; font-size: 11px; }

.timeline-meta { font-size: 10px; color: var(--vscode-descriptionForeground); margin-top: 4px; }

.action-control-btn {
  padding: 4px 8px;
  font-size: 11px;
  background: var(--vscode-button-secondaryBackground);
  color: var(--vscode-button-secondaryForeground);
  border: none;
  border-radius: 3px;
  cursor: pointer;
  margin-left: 4px;
}

.action-control-btn:hover {
  background: var(--vscode-button-secondaryHoverBackground);
}
```

## Technical Specification

### 1. VS Code Extension Structure

```typescript
// Extension Entry Point
export function activate(context: vscode.ExtensionContext) {
  // Register chat participant
  const chatParticipant = registerChatParticipant(context);
  
  // Create Activity Panel webview
  const activityPanel = createActivityPanel(context);
  
  // Create status bar item
  const statusBar = createStatusBar(context);
  
  // Set up event emitter for agent actions
  const eventBus = new AgentEventBus();
  
  // Wire everything together
  wireComponents(chatParticipant, activityPanel, statusBar, eventBus);
  
  // Register commands
  registerCommands(context, activityPanel);
}

function registerChatParticipant(context: vscode.Extension.Context) {
  const participant = vscode.chat.createChatParticipant(
    'sdlc-agent',
    async (request, context, response, token) => {
      // Handle user input
      response.markdown(`I'll implement ${request.prompt}. Watch the Activity Panel for real-time progress.`);
      
      // Show activity panel with real-time updates
      vscode.commands.executeCommand('agentActivity.show');
      
      // Execute task via orchestrator with streaming progress
      const task = await orchestrator.executeTask({
        prompt: request.prompt,
        context: await buildContext(context),
        onProgress: (progress) => {
          // Stream progress updates to Activity Panel in real-time
          eventBus.emit('agent_action', { ...progress, command: 'update-progress' });
        }
      });
      
      // Send completion message with summary
      response.markdown(`✓ Task completed. Modified ${task.filesChanged} files. ${task.summary}`);
    }
  );
  
  context.subscriptions.push(participant);
  return participant;
}
```

### 2. Activity Panel Webview - Real-Time Agent Monitoring

```typescript
function createActivityPanel(context: vscode.ExtensionContext): vscode.WebviewPanel {
  const panel = vscode.window.createWebviewPanel(
    'agentActivity',
    'Agent Activity',
    { viewColumn: vscode.ViewColumn.Two, preserveFocus: true },
    {
      enableScripts: true,
      retainContextWhenHidden: true,
      localResourceRoots: [
        vscode.Uri.joinPath(context.extensionUri, 'webview', 'dist')
      ]
    }
  );
  
  // Load webview content with real-time updates
  panel.webview.html = getWebviewContent(context, panel.webview);
  
  // Handle messages from webview
  panel.webview.onDidReceiveMessage(
    async (message) => {
      switch (message.command) {
        case 'pause':
          await orchestrator.pauseAgent(message.agentId);
          break;
        case 'stop':
          await orchestrator.stopAgent(message.agentId);
          break;
        case 'rollback':
          await orchestrator.rollbackAction(message.actionId);
          break;
        case 'skip':
          await orchestrator.skipAction(message.actionId);
          break;
        case 'approve':
          await orchestrator.approveAction(message.actionId);
          break;
        case 'reject':
          await orchestrator.rejectAction(message.actionId);
          break;
        case 'stream-progress':
          // Handle real-time progress updates from orchestrator
          await panel.webview.postMessage({
            command: 'update-progress',
            progress: message.progress
          });
          break;
      }
    },
    undefined,
    context.subscriptions
  );
  
  // Real-time progress streaming from orchestrator
  orchestrator.onProgressUpdate = (progress) => {
    panel.webview.postMessage({
      command: 'update-progress',
      progress: progress
    });
  };
  
  return panel;
}
```

### 3. Webview HTML/CSS/JS - Agentic Era UI Enhancements

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta http-equiv="Content-Security-Policy" 
        content="default-src 'none'; style-src ${cspSource} 'unsafe-inline'; script-src ${cspSource};">
  <title>Agent Activity</title>
  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }
    
    body {
      font-family: var(--vscode-font-family);
      font-size: var(--vscode-font-size);
      color: var(--vscode-foreground);
      background-color: var(--vscode-editor-background);
      padding: 16px;
    }
    
    /* Agent Status Section - Enhanced for agentic era */
    .agent-status {
      display: flex;
      align-items: center;
      gap: 8px;
      padding: 12px;
      background: var(--vscode-sideBar-background);
      border-radius: 6px;
      margin-bottom: 16px;
      border: 1px solid var(--vscode-panel-border);
      animation: pulse 2s ease-in-out infinite;
    }
    
    .status-icon {
      font-size: 18px;
      animation: pulse 2s ease-in-out infinite;
    }
    
    .status-icon.idle {
      animation: none;
    }
    
    @keyframes pulse {
      0%, 100% { opacity: 1; }
      50% { opacity: 0.5; }
    }
    
    .agent-info {
      flex: 1;
    }
    
    .agent-name {
      font-weight: 600;
      color: var(--vscode-textLink-foreground);
    }
    
    .agent-state {
      font-size: 12px;
      color: var(--vscode-descriptionForeground);
      margin-top: 2px;
    }
    
    /* Progress Section */
    .progress-section {
      margin-bottom: 20px;
    }
    
    .progress-label {
      font-size: 12px;
      color: var(--vscode-descriptionForeground);
      margin-bottom: 8px;
      display: flex;
      justify-content: space-between;
    }
    
    .progress-bar-container {
      height: 8px;
      background: var(--vscode-progressBar-background);
      border-radius: 4px;
      overflow: hidden;
      position: relative;
    }
    
    .progress-bar {
      height: 100%;
      background: var(--vscode-progressBar-foreground);
      border-radius: 4px;
      transition: width 0.3s ease;
      position: relative;
    }
    
    .progress-bar.indeterminate {
      width: 30%;
      animation: indeterminate 1.5s ease-in-out infinite;
    }
    
    @keyframes indeterminate {
      0% { transform: translateX(-100%); }
      100% { transform: translateX(400%); }
    }
    
    .progress-percentage {
      font-size: 11px;
      color: var(--vscode-descriptionForeground);
      margin-top: 2px;
    }
    
    /* Current Task Section */
    .current-task {
      padding: 12px;
      background: var(--vscode-editor-background);
      border-left: 3px solid var(--vscode-textLink-foreground);
      border-radius: 4px;
      margin-bottom: 16px;
      border-left-width: 4px;
    }
    
    .current-task-label {
      font-size: 11px;
      text-transform: uppercase;
      color: var(--vscode-descriptionForeground);
      margin-bottom: 4px;
      letter-spacing: 0.5px;
      display: flex;
      align-items: center;
    }
    
    .current-task-indicator {
      width: 12px;
      height: 12px;
      border-radius: 50%;
      margin-right: 6px;
      animation: pulse 2s ease-in-out infinite;
    }
    
    .current-task-indicator.success { background: var(--vscode-editor-foreground); }
    .current-task-indicator.warning { background: var(--vscode-warning-foreground); }
    .current-task-indicator.error { background: var(--vscode-errorForeground); }
    
    .current-task-description {
      font-size: 14px;
      color: var(--vscode-foreground);
    }
    
    /* Action Timeline */
    .timeline-header {
      font-weight: 600;
      margin-bottom: 12px;
      display: flex;
      justify-content: space-between;
      align-items: center;
    }
    
    .timeline-filter {
      display: flex;
      gap: 8px;
      margin-bottom: 12px;
    }
    
    .filter-btn {
      padding: 4px 8px;
      font-size: 11px;
      background: var(--vscode-button-secondaryBackground);
      color: var(--vscode-button-secondaryForeground);
      border: none;
      border-radius: 3px;
      cursor: pointer;
    }
    
    .filter-btn.active {
      background: var(--vscode-button-background);
      color: var(--vscode-button-foreground);
    }
    
    .timeline {
      display: flex;
      flex-direction: column;
      gap: 8px;
      margin-bottom: 20px;
    }
    
    .timeline-item {
      display: flex;
      align-items: flex-start;
      gap: 12px;
    }
    
    .timeline-dot {
      width: 10px;
      height: 10px;
      border-radius: 50%;
      flex-shrink: 0;
    }
    
    .timeline-dot.completed { background: var(--vscode-editor-foreground); }
    .timeline-dot.current { background: var(--vscode-textLink-foreground); animation: pulse 1.5s ease-in-out infinite; }
    .timeline-dot.failed { background: var(--vscode-errorForeground); }
    
    .timeline-desc { flex: 1; }
    
    .timeline-action { white-space: nowrap; font-size: 11px; }
    
    .timeline-meta { font-size: 10px; color: var(--vscode-descriptionForeground); margin-top: 4px; }
    
    .action-control-btn {
      padding: 4px 8px;
      font-size: 11px;
      background: var(--vscode-button-secondaryBackground);
      color: var(--vscode-button-secondaryForeground);
      border: none;
      border-radius: 3px;
      cursor: pointer;
      margin-left: 4px;
    }
    
    .action-control-btn:hover {
      background: var(--vscode-button-secondaryHoverBackground);
    }
    
    @keyframes pulse {
      0%, 100% { opacity: 1; }
      50% { opacity: 0.5; }
    }
  </style>
  <script>
    // Handle messages from VS Code extension
    window.addEventListener('message', (event) => {
      const { command, progress } = event.data;
      
      switch (command) {
        case 'update-progress':
          // Update progress bar and status badge
          updateProgressBar(progress);
          updateStatusBadge(progress);
          break;
        case 'update-task':
          // Update current task information
          updateCurrentTask(progress);
          break;
        case 'update-timeline':
          // Update action timeline
          updateTimeline(progress);
          break;
      }
    });
    
    function updateProgressBar(progress) {
      const bar = document.querySelector('.progress-bar');
      const percentage = progress.percentage || 0;
      
      bar.style.width = `${percentage}%`;
      
      if (progress.indeterminate) {
        bar.classList.add('indeterminate');
        bar.classList.remove('success', 'warning', 'error');
      } else {
        bar.classList.remove('indeterminate');
        bar.classList.add(progress.status);
      }
      
      const percentageEl = document.querySelector('.progress-percentage');
      if (percentageEl) {
        percentageEl.textContent = `${Math.round(percentage)}%`;
      }
    }
    
    function updateStatusBadge(progress) {
      const statusEl = document.querySelector('.agent-state');
      if (statusEl) {
        statusEl.textContent = progress.status;
        
        const statusBadge = document.querySelector('.agent-status');
        if (statusBadge) {
          statusBadge.classList.remove('success', 'warning', 'error');
          statusBadge.classList.add(progress.status);
        }
      }
    }
    
    function updateCurrentTask(taskInfo) {
      const taskEl = document.querySelector('.current-task');
      if (taskEl) {
        taskEl.querySelector('.current-task-label').textContent = taskInfo.label;
        taskEl.querySelector('.current-task-description').textContent = taskInfo.description;
        
        const indicator = taskEl.querySelector('.current-task-indicator');
        if (indicator) {
          indicator.className = `current-task-indicator ${taskInfo.status}`;
        }
      }
    }
    
    function updateTimeline(actions) {
      const timelineEl = document.querySelector('.timeline');
      if (timelineEl) {
        const items = timelineEl.querySelectorAll('.timeline-item');
        items.forEach(item => {
          if (!item.classList.contains('current')) {
            item.remove();
          }
        });
        
        actions.forEach(action => {
          const item = document.createElement('div');
          item.className = 'timeline-item';
          
          item.innerHTML = `
            <div class="timeline-dot ${action.status}">
              <div class="timeline-desc">
                <div>${action.description}</div>
                <div class="timeline-meta">${action.timestamp}</div>
              </div>
              <div class="timeline-action">${action.command}</div>
            `;
            
          timelineEl.appendChild(item);
        });
      }
    }
    
    // Pulse animation for status indicators
    const style = document.createElement('style');
    style.textContent = `
      @keyframes pulse {
        0%, 100% { opacity: 1; }
        50% { opacity: 0.5; }
      }
    `;
    document.head.appendChild(style);
  </script>
</head>
<body>
  <div class="agent-status success">
    <div class="status-icon idle">🔄</div>
    <div class="agent-info">
      <div class="agent-name">SDLC Agent</div>
      <div class="agent-state" id="agent-state">Testing auth (4/5) ⟳</div>
    </div>
  </div>
  
  <div class="progress-section">
    <div class="progress-label">
      <span>Progress</span>
      <span class="progress-percentage">0%</span>
    </div>
    <div class="progress-bar-container">
      <div class="progress-bar indeterminate"></div>
    </div>
  </div>
  
  <div class="current-task">
    <div class="current-task-label">
      <span>SDLC Task</span>
      <span class="current-task-indicator error">●</span>
    </div>
    <div class="current-task-description">Testing authentication flow</div>
  </div>
  
  <div class="timeline-header">
    <div>Actions</div>
    <div class="timeline-filter">
      <button class="filter-btn active">All</button>
      <button class="filter-btn">Completed</button>
      <button class="filter-btn">Failed</button>
      <button class="filter-btn">Pending</button>
    </div>
  </div>
  
  <div class="timeline">
    <!-- Timeline items will be populated by JavaScript -->
  </div>
</body>
</html>
```

### 4. Status Bar Integration

```typescript
function createStatusBar(context: vscode.ExtensionContext): vscode.StatusBarItem {
  const statusBar = vscode.window.createStatusBarItem(
    vscode.StatusBarAlignment.Left,
    100
  );
  
  statusBar.text = "$(robot) Agent: Idle";
  statusBar.tooltip = "Click to show Agent Activity Panel";
  statusBar.command = 'agentActivity.show';
  statusBar.show();
  
  context.subscriptions.push(statusBar);
  return statusBar;
}

function updateStatusBar(statusBar: vscode.StatusBarItem, event: AgentEvent) {
  const icon = getStatusBarIcon(event.status);
  const truncatedDesc = event.description.substring(0, 30);
  
  statusBar.text = `$(${icon}) Agent: ${truncatedDesc}${event.description.length > 30 ? '...' : ''}`;
  
  if (event.metadata?.progress) {
    statusBar.text += ` (${event.metadata.progress.current}/${event.metadata.progress.total})`;
  }
}

function getStatusBarIcon(status: string): string {
  switch (status) {
    case 'in-progress': return 'sync~spin';
    case 'completed': return 'check';
    case 'failed': return 'error';
    default: return 'robot';
  }
}
```

### 5. Event Bus Implementation

```typescript
class AgentEventBus extends EventEmitter {
  emit(event: string, data: any): boolean {
    // Log to telemetry
    this.logEvent(event, data);
    
    // Forward to all subscribers
    return super.emit(event, data);
  }
  
  private logEvent(event: string, data: any) {
    console.log(`[AgentEvent] ${event}:`, data);
    // Send to telemetry service if configured
  }
}

function wireComponents(
  chatParticipant: any,
  activityPanel: vscode.WebviewPanel,
  statusBar: vscode.StatusBarItem,
  eventBus: AgentEventBus
) {
  // Forward agent events to all UI components
  eventBus.on('agent_action', (event: AgentEvent) => {
    // Update activity panel
    activityPanel.webview.postMessage({
      type: 'action_update',
      event
    });
    
    // Update status bar
    updateStatusBar(statusBar, event);
  });
  
  eventBus.on('progress_update', (progress: ProgressUpdate) => {
    activityPanel.webview.postMessage({
      type: 'progress_update',
      current: progress.current,
      total: progress.total
    });
  });
  
  eventBus.on('status_change', (status: string) => {
    activityPanel.webview.postMessage({
      type: 'status_update',
      status
    });
  });
}
```

### 6. Approval Gate Integration

```typescript
async function requestApproval(action: AgentAction): Promise<boolean> {
  // Show modal dialog with approval details
  const result = await vscode.window.showWarningMessage(
    `Agent wants to: ${action.description}`,
    {
      modal: true,
      detail: `
Impact: ${action.impact}
Affected files: ${action.files.join(', ')}
Reversible: ${action.reversible ? 'Yes' : 'No'}

Risk level: ${action.riskLevel}
Estimated time: ${action.estimatedTime}

Review the details in the Activity Panel before approving.
      `.trim()
    },
    'Approve',
    'Reject',
    'View Details'
  );
  
  if (result === 'View Details') {
    // Open Activity Panel and highlight this action
    await vscode.commands.executeCommand('agentActivity.showAction', action.id);
    
    // Send message to webview to highlight the action
    activityPanel.webview.postMessage({
      type: 'highlight_action',
      actionId: action.id
    });
    
    // Ask again after user reviews
    return requestApproval(action);
  }
  
  return result === 'Approve';
}
```

## Implementation Phases

### Phase 1: Basic Structure (Week 1)
- [ ] Create VS Code extension scaffold
- [ ] Register chat participant
- [ ] Create basic webview panel
- [ ] Implement event bus

### Phase 2: Activity Panel UI (Weeks 2-3)
- [ ] Build timeline component
- [ ] Add progress indicators
- [ ] Implement control buttons
- [ ] Style with VS Code theme

### Phase 3: Integration (Week 4)
- [ ] Connect chat to activity panel
- [ ] Wire status bar updates
- [ ] Implement approval gates
- [ ] Add file navigation

### Phase 4: Polish (Week 5)
- [ ] Add animations and transitions
- [ ] Implement rollback functionality
- [ ] Add keyboard shortcuts
- [ ] Accessibility improvements

## Success Metrics

### User Experience
- Time to understand agent status: < 2 seconds
- Control response time: < 500ms
- User override rate: Monitor for trust building

### Technical
- Webview load time: < 1 second
- Event propagation latency: < 100ms
- Memory usage: < 50MB

## Documentation
- Activity Panel user guide
- Control actions reference
- Customization options
- Keyboard shortcuts

## Next Steps
1. Create VS Code extension project
2. Design webview mockups
3. Begin Phase 1 implementation
4. Set up user testing plan
