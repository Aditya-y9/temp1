# AI SDLC Agent - Planned Implementation Architecture

**Document Version:** 1.0  
**Last Updated:** December 6, 2026  
**Status:** Planning Phase

---

## Table of Contents

1. [Executive Summary](#executive-summary)
2. [Hybrid Architecture Overview](#hybrid-architecture-overview)
3. [Protocol Stack](#protocol-stack)
4. [Component Architecture](#component-architecture)
5. [Implementation Phases](#implementation-phases)
6. [Technical Specifications](#technical-specifications)
7. [Code Examples](#code-examples)
8. [Integration Patterns](#integration-patterns)
9. [State Management](#state-management)
10. [Security & Compliance](#security--compliance)
11. [Testing Strategy](#testing-strategy)
12. [Deployment Plan](#deployment-plan)
13. [Success Metrics](#success-metrics)

---

## 1. Executive Summary

### Project Vision
Build an automated enterprise AI SDLC agent that acts as a team member/junior developer, capable of autonomous software development tasks with human oversight and approval gates.

### Core Architecture Decision
**Hybrid Protocol Stack**: VS Code Copilot Chat + A2UI + AG-UI

This architecture provides:
- ✅ Familiar Copilot chat interface for natural language interaction
- ✅ Standardized A2UI/AG-UI protocols for agent-UI communication
- ✅ Rich Activity Panel for real-time agent monitoring
- ✅ Industry-standard protocols for future compatibility
- ✅ Framework-agnostic backend (works with LangGraph, CrewAI, etc.)

### Key Differentiators
1. **Multi-Protocol Integration**: First VS Code extension combining Copilot Chat with A2UI/AG-UI
2. **Real-time Transparency**: Live activity panel showing every agent action
3. **Human-in-the-Loop**: Built-in approval gates for critical operations
4. **Standardized Protocols**: Future-proof using industry standards
5. **Multi-Agent Orchestration**: 4 specialized agents (Planner, Coder, Tester, Reviewer)

---

## 2. Hybrid Architecture Overview

### Visual Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                     VS Code IDE (User Interface)                 │
├─────────────────────────────────────────────────────────────────┤
│                                                                   │
│  ┌────────────────────────────┐  ┌──────────────────────────┐  │
│  │   Copilot Chat Panel       │  │   Activity Panel         │  │
│  │  (Conversation Interface)  │  │   (A2UI Webview)         │  │
│  │                            │  │                          │  │
│  │  User: "Add login API"     │  │  🔵 Planner Agent        │  │
│  │  Agent: "I'll create..."   │  │   └─ Analyzing...        │  │
│  │                            │  │  🟢 Coder Agent          │  │
│  │  💬 Natural language       │  │   └─ Writing auth.ts     │  │
│  │  💬 Code explanations      │  │  🟡 Tester Agent         │  │
│  │  💬 Status updates         │  │   └─ Running tests...    │  │
│  │  💬 Q&A                    │  │  ⚪ Reviewer (Idle)       │  │
│  │                            │  │                          │  │
│  │                            │  │  📊 Real-time Updates    │  │
│  │                            │  │  🔄 State Inspector      │  │
│  │                            │  │  📝 Action Timeline      │  │
│  └────────────────────────────┘  └──────────────────────────┘  │
│                                                                   │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  Status Bar: 🟢 Agents: Planner ✓ | Coder ⚙️ | Tests: 12/15  │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                   │
└───────────────────────┬───────────────────────────────────────┘
                        │
                        │ AG-UI Protocol (SSE/WebSocket)
                        │ • Real-time event streaming
                        │ • Bidirectional state sync
                        │ • Approval request/response
                        │
                        ↓
┌─────────────────────────────────────────────────────────────────┐
│              VS Code Extension (Python/TypeScript)               │
│                     (Protocol Coordinator)                        │
├─────────────────────────────────────────────────────────────────┤
│                                                                   │
│  • Chat Participant Handler                                      │
│  • AG-UI Connection Manager                                      │
│  • A2UI Message Router                                           │
│  • Event Stream Processor                                        │
│  • Approval Gate Controller                                      │
│  • State Synchronization                                         │
│                                                                   │
└───────────────────────┬───────────────────────────────────────┘
                        │
                        │ HTTP/WebSocket
                        │
                        ↓
┌─────────────────────────────────────────────────────────────────┐
│                   Agent Backend (FastAPI/Python)                 │
│                        (Business Logic)                           │
├─────────────────────────────────────────────────────────────────┤
│                                                                   │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐            │
│  │  Planner    │  │   Coder     │  │   Tester    │            │
│  │   Agent     │  │   Agent     │  │   Agent     │            │
│  │             │  │             │  │             │            │
│  │  • Analyze  │  │  • Generate │  │  • Run      │            │
│  │  • Break    │  │  • Refactor │  │  • Validate │            │
│  │    down     │  │  • Document │  │  • Report   │            │
│  └─────────────┘  └─────────────┘  └─────────────┘            │
│                                                                   │
│  ┌─────────────┐  ┌──────────────────────────────┐            │
│  │  Reviewer   │  │  Shared Services               │            │
│  │   Agent     │  │  • Git integration            │            │
│  │             │  │  • File system ops            │            │
│  │  • Code     │  │  • LLM provider               │            │
│  │    review   │  │  • Vector store               │            │
│  │  • Security │  │  • Event bus                  │            │
│  └─────────────┘  └──────────────────────────────┘            │
│                                                                   │
│  AG-UI Server (SSE/WebSocket endpoint)                          │
│  A2UI Message Generator                                          │
│                                                                   │
└─────────────────────────────────────────────────────────────────┘
```

### Communication Flow

```
┌─────────┐                                 ┌──────────┐
│  User   │                                 │  Agent   │
└────┬────┘                                 └────┬─────┘
     │                                            │
     │ 1. User types: "Add login API"            │
     │────────────────────────────────────────>  │
     │       (Copilot Chat)                      │
     │                                            │
     │                                       2. Agent processes
     │                                            │
     │                                       3. Send AG-UI events
     │  <────────────────────────────────────────│
     │       (SSE stream)                        │
     │                                            │
     │ Events:                                    │
     │ • TEXT_MESSAGE_CONTENT: "I'll create..."  │
     │ • TOOL_CALL_START: "file_create"          │
     │ • STATE_DELTA: { currentFile: "auth.ts" } │
     │                                            │
     │                                       4. Generate A2UI
     │  <────────────────────────────────────────│
     │       (Activity Panel updates)            │
     │                                            │
     │ 5. Approval needed                        │
     │  <────────────────────────────────────────│
     │       APPROVAL_REQUEST                    │
     │                                            │
     │ 6. User approves                          │
     │────────────────────────────────────────>  │
     │       (VS Code modal)                     │
     │                                            │
     │                                       7. Continue execution
     │                                            │
     │ 8. Completion                             │
     │  <────────────────────────────────────────│
     │       TEXT_MESSAGE_CONTENT: "Done!"       │
     │                                            │
```

---

## 3. Protocol Stack

### A2UI Protocol (Agent-to-UI)

**Purpose**: Dynamic UI generation and component streaming  
**Direction**: Agent → Renderer (unidirectional)  
**Transport**: JSON messages over AG-UI stream  
**Version**: v1.0 (2026)

**Key Features**:
- Declarative UI components
- Dynamic form generation
- Interactive visualizations
- Component catalog system
- Renderer function callbacks

**Use Cases in Our Project**:
- Plan visualization in Activity Panel
- Code diff viewers
- Test result dashboards
- Dependency graphs
- Interactive approval forms

**Message Types**:
```typescript
interface A2UIMessage {
  // Component rendering
  renderComponent?: {
    type: 'button' | 'form' | 'list' | 'chart' | 'code-diff';
    props: Record<string, any>;
    catalogId?: string;
  };
  
  // State updates
  updateState?: {
    path: string[];
    value: any;
  };
  
  // Function calls to renderer
  callRendererFunction?: {
    name: string;
    args: Record<string, any>;
    catalogId: string;
  };
}
```

### AG-UI Protocol (Agent-to-User Interaction)

**Purpose**: Real-time event streaming and state synchronization  
**Direction**: Bidirectional  
**Transport**: SSE (Server-Sent Events) or WebSocket  
**Integration**: CopilotKit, Microsoft Agent Framework compatible

**Key Features**:
- Real-time streaming
- State management
- Approval workflows
- Tool execution events
- Thread/session management

**Use Cases in Our Project**:
- Live agent status updates
- Tool execution notifications
- Approval gate requests
- State synchronization
- Error reporting

**Event Types**:
```typescript
type AGUIEventType =
  | 'TEXT_MESSAGE_CONTENT'      // Agent text output
  | 'TOOL_CALL_START'           // Tool execution begins
  | 'TOOL_CALL_END'             // Tool execution completes
  | 'STATE_DELTA'               // Incremental state change
  | 'STATE_SNAPSHOT'            // Full state snapshot
  | 'APPROVAL_REQUEST'          // Requires user approval
  | 'APPROVAL_RESPONSE'         // User's approval decision
  | 'ERROR'                     // Error occurred
  | 'SESSION_START'             // Session initiated
  | 'SESSION_END';              // Session completed

interface AGUIEvent {
  type: AGUIEventType;
  timestamp: string;
  agentId?: string;
  content?: string;
  toolName?: string;
  toolArgs?: Record<string, any>;
  delta?: Record<string, any>;
  snapshot?: Record<string, any>;
  approvalId?: string;
  requiresApproval?: boolean;
  error?: {
    code: string;
    message: string;
    details?: any;
  };
}
```

### VS Code Extension API

**Purpose**: Native IDE integration  
**APIs Used**:
- `vscode.chat.createChatParticipant` - Copilot chat integration
- `vscode.window.createWebviewPanel` - Activity Panel
- `vscode.window.createStatusBarItem` - Status bar
- `vscode.window.showWarningMessage` - Approval modals
- `vscode.workspace.fs` - File system operations
- `vscode.window.showTextDocument` - Open files

---

## 4. Component Architecture

### 4.1 VS Code Extension (Coordinator Layer)

**Technology**: TypeScript  
**Entry Point**: `extension.ts`  
**Responsibilities**:
1. Initialize all components
2. Route messages between Copilot Chat and AG-UI backend
3. Manage Activity Panel webview lifecycle
4. Handle approval workflows
5. Synchronize state across components

**File Structure**:
```
extension/
├── src/
│   ├── extension.ts              # Entry point, activation
│   ├── chat/
│   │   ├── participant.ts        # Copilot chat participant
│   │   └── messageHandler.ts    # Message processing
│   ├── agui/
│   │   ├── connection.ts         # AG-UI SSE/WebSocket client
│   │   ├── eventProcessor.ts    # Event stream handler
│   │   └── stateManager.ts      # State synchronization
│   ├── a2ui/
│   │   ├── renderer.ts           # A2UI message router
│   │   └── componentRegistry.ts # Component catalog
│   ├── panels/
│   │   ├── activityPanel.ts     # Webview panel manager
│   │   └── statusBar.ts         # Status bar controller
│   ├── approval/
│   │   ├── approvalGate.ts      # Approval workflow
│   │   └── approvalUI.ts        # Modal dialogs
│   └── utils/
│       ├── logger.ts             # Logging utility
│       └── config.ts             # Configuration
├── webview/
│   ├── activity-panel.html       # A2UI webview
│   ├── activity-panel.css        # Styles
│   └── activity-panel.js         # Client-side logic
├── package.json                  # Extension manifest
└── tsconfig.json                 # TypeScript config
```

### 4.2 Agent Backend (Business Logic Layer)

**Technology**: Python + FastAPI  
**Framework**: LangGraph (recommended) or CrewAI  
**Responsibilities**:
1. Multi-agent orchestration
2. Tool execution
3. State management
4. AG-UI event generation
5. A2UI message generation

**File Structure**:
```
backend/
├── main.py                       # FastAPI app entry
├── agents/
│   ├── __init__.py
│   ├── base_agent.py             # Base agent class
│   ├── planner_agent.py          # Planning agent
│   ├── coder_agent.py            # Code generation
│   ├── tester_agent.py           # Testing agent
│   └── reviewer_agent.py         # Code review
├── agui/
│   ├── __init__.py
│   ├── server.py                 # AG-UI SSE endpoint
│   ├── events.py                 # Event definitions
│   └── state.py                  # State management
├── a2ui/
│   ├── __init__.py
│   ├── components.py             # UI components
│   └── catalog.py                # Component catalog
├── tools/
│   ├── __init__.py
│   ├── file_operations.py        # File CRUD
│   ├── git_operations.py         # Git commands
│   ├── test_runner.py            # Test execution
│   └── linter.py                 # Code linting
├── orchestration/
│   ├── __init__.py
│   ├── workflow.py               # LangGraph workflow
│   └── coordinator.py            # Agent coordination
├── config/
│   ├── __init__.py
│   ├── settings.py               # App settings
│   └── prompts.py                # LLM prompts
└── requirements.txt              # Python dependencies
```

### 4.3 Activity Panel (Webview Component)

**Technology**: HTML + CSS + JavaScript + A2UI Renderer  
**Responsibilities**:
1. Render A2UI components
2. Display agent timeline
3. Show state inspector
4. Handle user interactions
5. Send events back to extension

**Features**:
```
┌─────────────────────────────────────────┐
│         Activity Panel                   │
├─────────────────────────────────────────┤
│                                          │
│  Agent Status                            │
│  ├─ 🟢 Planner: Completed               │
│  ├─ 🟢 Coder: Active                    │
│  ├─ 🔵 Tester: Queued                   │
│  └─ ⚪ Reviewer: Idle                    │
│                                          │
│  Timeline                                │
│  ├─ 10:30 Plan created                  │
│  ├─ 10:31 File: auth.ts created         │
│  ├─ 10:32 Tests: 3/3 passing            │
│  └─ 10:33 Waiting for approval...       │
│                                          │
│  State Inspector                         │
│  ├─ Current Task: "Add login API"       │
│  ├─ Files Modified: 3                   │
│  ├─ Tests Run: 12                        │
│  └─ Approval Pending: 1                 │
│                                          │
│  Controls                                │
│  ├─ [Pause] [Resume] [Stop]            │
│  └─ [View Logs]                         │
│                                          │
└─────────────────────────────────────────┘
```

---

## 5. Implementation Phases

### Phase 1: Foundation (Weeks 1-2)

**Goal**: Basic integration working end-to-end

**Tasks**:
1. ✅ Set up VS Code extension project
2. ✅ Create Copilot chat participant
3. ✅ Build basic FastAPI backend
4. ✅ Implement simple AG-UI SSE endpoint
5. ✅ Create basic Activity Panel webview
6. ✅ Test message flow: Chat → Backend → Webview

**Deliverables**:
- Extension can receive chat messages
- Backend can respond via AG-UI
- Activity Panel shows basic events
- End-to-end "Hello World" working

**Success Criteria**:
- User types in chat, sees response
- Activity Panel updates in real-time
- No errors in console

### Phase 2: Multi-Agent System (Weeks 3-4)

**Goal**: Implement 4 specialized agents with orchestration

**Tasks**:
1. ✅ Implement Planner Agent
   - Task decomposition
   - File identification
   - Risk assessment
2. ✅ Implement Coder Agent
   - Code generation
   - File editing
   - Documentation
3. ✅ Implement Tester Agent
   - Test generation
   - Test execution
   - Coverage reporting
4. ✅ Implement Reviewer Agent
   - Code review
   - Security scan
   - Best practices check
5. ✅ Build LangGraph workflow
   - Agent sequencing
   - State management
   - Error handling

**Deliverables**:
- 4 working agents
- Coordinated workflow
- State persistence
- Agent communication logs

**Success Criteria**:
- Agents execute in correct order
- State passes between agents
- Each agent produces valid output
- Workflow handles errors gracefully

### Phase 3: A2UI Integration (Weeks 5-6)

**Goal**: Rich UI components in Activity Panel

**Tasks**:
1. ✅ Integrate A2UI renderer library
2. ✅ Create component catalog
3. ✅ Implement dynamic components:
   - Plan viewer (tree structure)
   - Code diff viewer
   - Test results dashboard
   - Dependency graph
   - Timeline visualization
4. ✅ Add interactive elements:
   - Collapsible sections
   - Filterable lists
   - Zoom/pan for graphs
5. ✅ Handle renderer-to-agent events

**Deliverables**:
- A2UI components rendering
- Interactive Activity Panel
- Component catalog operational
- Two-way communication working

**Success Criteria**:
- Activity Panel shows rich UI
- User can interact with components
- Interactions send events to backend
- UI updates dynamically

### Phase 4: Approval Gates (Weeks 7-8)

**Goal**: Human-in-the-loop control points

**Tasks**:
1. ✅ Define approval scenarios:
   - File deletion
   - Git push
   - Database changes
   - External API calls
   - Security-sensitive operations
2. ✅ Implement approval UI:
   - VS Code modal dialogs
   - Approval details panel
   - Approve/Reject buttons
3. ✅ Build approval workflow:
   - Request generation
   - Queue management
   - Response handling
   - Timeout logic
4. ✅ Add approval persistence:
   - Remember user preferences
   - "Don't ask again" option
   - Audit log

**Deliverables**:
- Approval gate system working
- Modal dialogs appear correctly
- Agents wait for approval
- Preferences saved

**Success Criteria**:
- Critical operations require approval
- User can approve/reject
- Agents respond to decisions
- Audit trail exists

### Phase 5: Polish & Testing (Weeks 9-10)

**Goal**: Production-ready quality

**Tasks**:
1. ✅ Comprehensive testing:
   - Unit tests (80% coverage)
   - Integration tests
   - E2E tests
   - Performance tests
2. ✅ Error handling:
   - Graceful degradation
   - Retry logic
   - User-friendly errors
3. ✅ Documentation:
   - API documentation
   - User guide
   - Architecture docs
   - Troubleshooting guide
4. ✅ Performance optimization:
   - Event batching
   - State compression
   - Lazy loading
5. ✅ Security hardening:
   - Input validation
   - Output sanitization
   - Rate limiting
   - Secrets management

**Deliverables**:
- Test suite passing
- Documentation complete
- Performance benchmarks met
- Security audit passed

**Success Criteria**:
- All tests green
- Load time < 2s
- Event latency < 100ms
- Zero critical security issues

### Phase 6: Deployment (Weeks 11-12)

**Goal**: Publish and monitor

**Tasks**:
1. ✅ Package extension
2. ✅ Publish to VS Code Marketplace
3. ✅ Set up monitoring:
   - Error tracking (Sentry)
   - Analytics (Mixpanel)
   - Performance monitoring
4. ✅ Create feedback loop
5. ✅ Plan v2 roadmap

**Deliverables**:
- Extension published
- Monitoring dashboard
- User feedback channel
- v2 features documented

**Success Criteria**:
- Extension installable from marketplace
- Monitoring active
- First users onboarded
- Zero P0 bugs

---

## 6. Technical Specifications

### 6.1 System Requirements

**Client Side (VS Code Extension)**:
- VS Code version: ≥ 1.95.0 (November 2024)
- Node.js: ≥ 18.0.0
- TypeScript: ≥ 5.0.0
- Memory: ~100 MB
- Disk: ~50 MB

**Server Side (Agent Backend)**:
- Python: ≥ 3.11
- FastAPI: ≥ 0.115.0
- LangGraph: ≥ 0.2.0
- Memory: ~2 GB
- CPU: 2+ cores recommended
- Disk: ~1 GB

**Network**:
- Backend accessible from VS Code
- WebSocket/SSE support
- TLS 1.2+ for production

### 6.2 Performance Targets

| Metric | Target | Measurement |
|--------|--------|-------------|
| Extension activation | < 1s | Time from VS Code open to ready |
| Chat response time | < 2s | First token latency |
| Event processing | < 100ms | AG-UI event to UI update |
| State sync latency | < 500ms | Backend to frontend |
| Activity Panel render | < 200ms | A2UI component display |
| Memory usage | < 150 MB | Extension + webview |
| Backend throughput | > 100 req/s | Concurrent requests |

### 6.3 Scalability

**Concurrent Users**:
- Single backend instance: 50 users
- With load balancer: 500+ users

**State Management**:
- In-memory for active sessions
- Redis for persistence
- PostgreSQL for audit logs

**Agent Parallelization**:
- Multiple tasks per user
- Agent pool per workspace
- Task queue system

---

## 7. Code Examples

### 7.1 Extension Activation

```typescript
// extension/src/extension.ts
import * as vscode from 'vscode';
import { ChatParticipant } from './chat/participant';
import { AGUIConnection } from './agui/connection';
import { ActivityPanel } from './panels/activityPanel';
import { StatusBarController } from './panels/statusBar';

export async function activate(context: vscode.ExtensionContext) {
  console.log('AI SDLC Agent extension activating...');

  // Initialize configuration
  const config = vscode.workspace.getConfiguration('ai-sdlc-agent');
  const backendUrl = config.get<string>('backendUrl', 'http://localhost:8080');

  // Create AG-UI connection
  const aguiConnection = new AGUIConnection(backendUrl);
  await aguiConnection.connect();

  // Create Activity Panel
  const activityPanel = new ActivityPanel(context, aguiConnection);

  // Create Status Bar
  const statusBar = new StatusBarController();

  // Register Copilot Chat Participant
  const chatParticipant = new ChatParticipant(
    aguiConnection,
    activityPanel,
    statusBar
  );

  const participant = vscode.chat.createChatParticipant(
    'ai-sdlc-agent',
    chatParticipant.handle.bind(chatParticipant)
  );

  participant.iconPath = vscode.Uri.joinPath(
    context.extensionUri,
    'media',
    'icon.png'
  );

  context.subscriptions.push(
    participant,
    aguiConnection,
    activityPanel,
    statusBar
  );

  console.log('AI SDLC Agent extension activated!');
}

export function deactivate() {
  console.log('AI SDLC Agent extension deactivating...');
}
```

### 7.2 Chat Participant Handler

```typescript
// extension/src/chat/participant.ts
import * as vscode from 'vscode';
import { AGUIConnection, AGUIEvent } from '../agui/connection';
import { ActivityPanel } from '../panels/activityPanel';
import { StatusBarController } from '../panels/statusBar';
import { ApprovalGate } from '../approval/approvalGate';

export class ChatParticipant {
  private approvalGate: ApprovalGate;

  constructor(
    private aguiConnection: AGUIConnection,
    private activityPanel: ActivityPanel,
    private statusBar: StatusBarController
  ) {
    this.approvalGate = new ApprovalGate();
  }

  async handle(
    request: vscode.ChatRequest,
    context: vscode.ChatContext,
    stream: vscode.ChatResponseStream,
    token: vscode.CancellationToken
  ): Promise<void> {
    // Show initial thinking message
    stream.progress('Processing your request...');

    try {
      // Send message to backend via AG-UI
      const sessionId = this.getOrCreateSessionId(context);
      const eventStream = await this.aguiConnection.sendMessage({
        message: request.prompt,
        sessionId: sessionId,
        threadId: context.history.length.toString(),
        workspaceRoot: vscode.workspace.workspaceFolders?.[0]?.uri.fsPath
      });

      // Process AG-UI event stream
      for await (const event of eventStream) {
        // Check for cancellation
        if (token.isCancellationRequested) {
          await this.aguiConnection.cancelSession(sessionId);
          stream.markdown('❌ Request cancelled by user.');
          return;
        }

        // Route event to appropriate handler
        await this.handleAGUIEvent(event, stream);
      }

    } catch (error) {
      stream.markdown(`❌ Error: ${error.message}`);
      console.error('Chat participant error:', error);
    }
  }

  private async handleAGUIEvent(
    event: AGUIEvent,
    stream: vscode.ChatResponseStream
  ): Promise<void> {
    switch (event.type) {
      case 'TEXT_MESSAGE_CONTENT':
        // Show agent response in chat
        stream.markdown(event.content);
        break;

      case 'TOOL_CALL_START':
        // Show tool execution in chat
        stream.progress(`🔧 ${event.toolName}: ${event.toolArgs?.description || 'Executing...'}`);
        
        // Update Activity Panel
        this.activityPanel.addToolExecution({
          name: event.toolName,
          args: event.toolArgs,
          status: 'running',
          timestamp: event.timestamp
        });
        
        // Update status bar
        this.statusBar.setStatus(`⚙️ ${event.toolName}`, 'working');
        break;

      case 'TOOL_CALL_END':
        // Update Activity Panel
        this.activityPanel.updateToolExecution({
          name: event.toolName,
          status: event.error ? 'failed' : 'completed',
          result: event.content,
          error: event.error
        });
        
        // Show result in chat if significant
        if (event.content && event.toolName !== 'internal_state_update') {
          stream.markdown(`✅ ${event.toolName} completed`);
        }
        break;

      case 'STATE_DELTA':
        // Update Activity Panel state
        this.activityPanel.updateState(event.delta);
        
        // Update status bar if relevant
        if (event.delta?.currentAgent) {
          this.statusBar.setStatus(
            `🤖 ${event.delta.currentAgent}`,
            'working'
          );
        }
        break;

      case 'APPROVAL_REQUEST':
        // Show approval modal
        const approved = await this.approvalGate.requestApproval({
          id: event.approvalId!,
          message: event.content!,
          details: event.toolArgs,
          severity: event.error?.code === 'high_risk' ? 'high' : 'medium'
        });

        // Send approval response back to backend
        await this.aguiConnection.sendApprovalResponse({
          approvalId: event.approvalId!,
          approved: approved,
          timestamp: new Date().toISOString()
        });

        // Show result in chat
        stream.markdown(approved ? '✅ Approved' : '❌ Rejected');
        break;

      case 'ERROR':
        // Show error in chat
        stream.markdown(`❌ Error: ${event.error?.message}`);
        
        // Update Activity Panel
        this.activityPanel.addError({
          code: event.error?.code,
          message: event.error?.message,
          details: event.error?.details,
          timestamp: event.timestamp
        });
        
        // Update status bar
        this.statusBar.setStatus('❌ Error', 'error');
        break;

      case 'SESSION_END':
        // Show completion in chat
        stream.markdown('✅ Task completed!');
        
        // Update status bar
        this.statusBar.setStatus('✅ Ready', 'idle');
        break;
    }
  }

  private getOrCreateSessionId(context: vscode.ChatContext): string {
    // Use VS Code's chat session ID or create new one
    return context.history[0]?.id || `session_${Date.now()}`;
  }
}
```

### 7.3 AG-UI Connection

```typescript
// extension/src/agui/connection.ts
import { EventSource } from 'eventsource';

export interface AGUIEvent {
  type: 'TEXT_MESSAGE_CONTENT' | 'TOOL_CALL_START' | 'TOOL_CALL_END' |
        'STATE_DELTA' | 'APPROVAL_REQUEST' | 'ERROR' | 'SESSION_END';
  timestamp: string;
  agentId?: string;
  content?: string;
  toolName?: string;
  toolArgs?: Record<string, any>;
  delta?: Record<string, any>;
  approvalId?: string;
  error?: {
    code: string;
    message: string;
    details?: any;
  };
}

export interface AGUIMessage {
  message: string;
  sessionId: string;
  threadId: string;
  workspaceRoot?: string;
}

export class AGUIConnection {
  private eventSource: EventSource | null = null;
  private baseUrl: string;

  constructor(baseUrl: string) {
    this.baseUrl = baseUrl;
  }

  async connect(): Promise<void> {
    // Test connection to backend
    const response = await fetch(`${this.baseUrl}/health`);
    if (!response.ok) {
      throw new Error('Backend not reachable');
    }
  }

  async sendMessage(message: AGUIMessage): Promise<AsyncIterable<AGUIEvent>> {
    const url = `${this.baseUrl}/agui/invoke`;

    const response = await fetch(url, {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
        'Accept': 'text/event-stream'
      },
      body: JSON.stringify(message)
    });

    if (!response.ok) {
      throw new Error(`Backend error: ${response.statusText}`);
    }

    // Return async iterator for SSE events
    return this.parseSSEStream(response.body!);
  }

  private async *parseSSEStream(
    body: ReadableStream<Uint8Array>
  ): AsyncIterable<AGUIEvent> {
    const reader = body.getReader();
    const decoder = new TextDecoder();
    let buffer = '';

    try {
      while (true) {
        const { done, value } = await reader.read();
        if (done) break;

        buffer += decoder.decode(value, { stream: true });
        const lines = buffer.split('\n');
        buffer = lines.pop() || '';

        for (const line of lines) {
          if (line.startsWith('data: ')) {
            const data = line.slice(6);
            if (data === '[DONE]') {
              return;
            }

            try {
              const event: AGUIEvent = JSON.parse(data);
              yield event;
            } catch (e) {
              console.error('Failed to parse SSE event:', e);
            }
          }
        }
      }
    } finally {
      reader.releaseLock();
    }
  }

  async sendApprovalResponse(response: {
    approvalId: string;
    approved: boolean;
    timestamp: string;
  }): Promise<void> {
    await fetch(`${this.baseUrl}/agui/approval`, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify(response)
    });
  }

  async cancelSession(sessionId: string): Promise<void> {
    await fetch(`${this.baseUrl}/agui/session/${sessionId}/cancel`, {
      method: 'POST'
    });
  }

  dispose(): void {
    if (this.eventSource) {
      this.eventSource.close();
      this.eventSource = null;
    }
  }
}
```

### 7.4 Activity Panel

```typescript
// extension/src/panels/activityPanel.ts
import * as vscode from 'vscode';
import { AGUIConnection } from '../agui/connection';

export class ActivityPanel {
  private panel: vscode.WebviewPanel | undefined;
  private disposables: vscode.Disposable[] = [];

  constructor(
    private context: vscode.ExtensionContext,
    private aguiConnection: AGUIConnection
  ) {
    this.createPanel();
  }

  private createPanel(): void {
    this.panel = vscode.window.createWebviewPanel(
      'ai-sdlc-activity',
      'AI Agent Activity',
      vscode.ViewColumn.Two,
      {
        enableScripts: true,
        retainContextWhenHidden: true,
        localResourceRoots: [
          vscode.Uri.joinPath(this.context.extensionUri, 'webview')
        ]
      }
    );

    this.panel.webview.html = this.getWebviewContent();

    // Handle messages from webview
    this.panel.webview.onDidReceiveMessage(
      message => this.handleWebviewMessage(message),
      null,
      this.disposables
    );

    // Handle panel disposal
    this.panel.onDidDispose(
      () => {
        this.panel = undefined;
        this.disposables.forEach(d => d.dispose());
      },
      null,
      this.disposables
    );
  }

  private getWebviewContent(): string {
    const scriptUri = this.panel!.webview.asWebviewUri(
      vscode.Uri.joinPath(this.context.extensionUri, 'webview', 'activity-panel.js')
    );
    const styleUri = this.panel!.webview.asWebviewUri(
      vscode.Uri.joinPath(this.context.extensionUri, 'webview', 'activity-panel.css')
    );

    return `<!DOCTYPE html>
    <html lang="en">
    <head>
      <meta charset="UTF-8">
      <meta name="viewport" content="width=device-width, initial-scale=1.0">
      <title>AI Agent Activity</title>
      <link rel="stylesheet" href="${styleUri}">
    </head>
    <body>
      <div id="app">
        <div class="header">
          <h2>🤖 AI Agent Activity</h2>
          <div class="controls">
            <button id="pause-btn" class="control-btn">Pause</button>
            <button id="clear-btn" class="control-btn">Clear</button>
          </div>
        </div>

        <div class="agent-status" id="agent-status">
          <h3>Agent Status</h3>
          <div class="agent-list" id="agent-list">
            <!-- Agents will be added here -->
          </div>
        </div>

        <div class="timeline" id="timeline">
          <h3>Timeline</h3>
          <div class="timeline-events" id="timeline-events">
            <!-- Events will be added here -->
          </div>
        </div>

        <div class="state-inspector" id="state-inspector">
          <h3>State Inspector</h3>
          <div class="state-content" id="state-content">
            <!-- State will be displayed here -->
          </div>
        </div>

        <div class="a2ui-container" id="a2ui-container">
          <!-- A2UI components will render here -->
        </div>
      </div>

      <script src="${scriptUri}"></script>
    </body>
    </html>`;
  }

  private handleWebviewMessage(message: any): void {
    switch (message.command) {
      case 'pause':
        // Handle pause request
        break;
      case 'clear':
        this.panel?.webview.postMessage({ command: 'clear' });
        break;
      case 'renderer_to_agent':
        // Forward A2UI renderer events to backend
        this.aguiConnection.sendApprovalResponse(message.data);
        break;
    }
  }

  public addToolExecution(tool: {
    name: string;
    args?: Record<string, any>;
    status: 'running' | 'completed' | 'failed';
    timestamp: string;
  }): void {
    this.panel?.webview.postMessage({
      command: 'add_tool',
      data: tool
    });
  }

  public updateToolExecution(tool: {
    name: string;
    status: 'completed' | 'failed';
    result?: string;
    error?: any;
  }): void {
    this.panel?.webview.postMessage({
      command: 'update_tool',
      data: tool
    });
  }

  public updateState(delta: Record<string, any>): void {
    this.panel?.webview.postMessage({
      command: 'state_delta',
      data: delta
    });
  }

  public addError(error: {
    code?: string;
    message?: string;
    details?: any;
    timestamp: string;
  }): void {
    this.panel?.webview.postMessage({
      command: 'add_error',
      data: error
    });
  }

  public show(): void {
    if (this.panel) {
      this.panel.reveal(vscode.ViewColumn.Two);
    } else {
      this.createPanel();
    }
  }

  dispose(): void {
    this.panel?.dispose();
    this.disposables.forEach(d => d.dispose());
  }
}
```

### 7.5 Agent Backend - FastAPI Server

```python
# backend/main.py
from fastapi import FastAPI, Request
from fastapi.responses import StreamingResponse
from contextlib import asynccontextmanager
import asyncio
import json
from typing import AsyncIterator

from agents.planner_agent import PlannerAgent
from agents.coder_agent import CoderAgent
from agents.tester_agent import TesterAgent
from agents.reviewer_agent import ReviewerAgent
from orchestration.workflow import SDLCWorkflow
from agui.events import AGUIEvent, EventType
from agui.state import StateManager

# Lifespan context manager
@asynccontextmanager
async def lifespan(app: FastAPI):
    # Startup
    print("🚀 AI SDLC Agent backend starting...")
    yield
    # Shutdown
    print("👋 AI SDLC Agent backend shutting down...")

app = FastAPI(
    title="AI SDLC Agent",
    version="1.0.0",
    lifespan=lifespan
)

# Initialize agents
planner = PlannerAgent()
coder = CoderAgent()
tester = TesterAgent()
reviewer = ReviewerAgent()

# Initialize workflow
workflow = SDLCWorkflow(
    planner=planner,
    coder=coder,
    tester=tester,
    reviewer=reviewer
)

# State manager
state_manager = StateManager()

@app.get("/health")
async def health_check():
    """Health check endpoint"""
    return {
        "status": "healthy",
        "version": "1.0.0",
        "agents": {
            "planner": "ready",
            "coder": "ready",
            "tester": "ready",
            "reviewer": "ready"
        }
    }

@app.post("/agui/invoke")
async def invoke_agent(request: Request) -> StreamingResponse:
    """
    AG-UI compliant endpoint for agent invocation.
    Returns Server-Sent Events (SSE) stream.
    """
    # Parse request body
    body = await request.json()
    message = body.get("message")
    session_id = body.get("sessionId")
    thread_id = body.get("threadId")
    workspace_root = body.get("workspaceRoot")

    # Create event stream
    async def event_stream() -> AsyncIterator[str]:
        try:
            # Send session start event
            yield format_sse(AGUIEvent(
                type=EventType.SESSION_START,
                content=f"Starting session {session_id}",
                agentId="system"
            ))

            # Initialize state
            state = state_manager.create_session(
                session_id=session_id,
                workspace_root=workspace_root
            )

            # Execute workflow
            async for event in workflow.execute(
                message=message,
                state=state
            ):
                # Convert workflow event to AG-UI event
                agui_event = convert_to_agui_event(event)
                yield format_sse(agui_event)

            # Send session end event
            yield format_sse(AGUIEvent(
                type=EventType.SESSION_END,
                content="Session completed successfully",
                agentId="system"
            ))

            # Send done marker
            yield "data: [DONE]\n\n"

        except Exception as e:
            # Send error event
            yield format_sse(AGUIEvent(
                type=EventType.ERROR,
                error={
                    "code": "execution_error",
                    "message": str(e)
                },
                agentId="system"
            ))

    return StreamingResponse(
        event_stream(),
        media_type="text/event-stream",
        headers={
            "Cache-Control": "no-cache",
            "Connection": "keep-alive",
            "X-Accel-Buffering": "no"  # Disable nginx buffering
        }
    )

@app.post("/agui/approval")
async def handle_approval(request: Request):
    """Handle approval response from user"""
    body = await request.json()
    approval_id = body.get("approvalId")
    approved = body.get("approved")
    
    # Store approval decision
    state_manager.store_approval(approval_id, approved)
    
    return {"status": "ok"}

@app.post("/agui/session/{session_id}/cancel")
async def cancel_session(session_id: str):
    """Cancel an active session"""
    state_manager.cancel_session(session_id)
    return {"status": "cancelled"}

def format_sse(event: AGUIEvent) -> str:
    """Format event as Server-Sent Event"""
    data = event.model_dump(exclude_none=True)
    return f"data: {json.dumps(data)}\n\n"

def convert_to_agui_event(workflow_event: dict) -> AGUIEvent:
    """Convert workflow event to AG-UI event"""
    # Map workflow event types to AG-UI event types
    event_type_map = {
        "agent_start": EventType.TEXT_MESSAGE_CONTENT,
        "agent_complete": EventType.TEXT_MESSAGE_CONTENT,
        "tool_start": EventType.TOOL_CALL_START,
        "tool_complete": EventType.TOOL_CALL_END,
        "state_update": EventType.STATE_DELTA,
        "approval_needed": EventType.APPROVAL_REQUEST,
        "error": EventType.ERROR
    }
    
    return AGUIEvent(
        type=event_type_map.get(workflow_event["type"], EventType.TEXT_MESSAGE_CONTENT),
        timestamp=workflow_event.get("timestamp"),
        agentId=workflow_event.get("agent_id"),
        content=workflow_event.get("content"),
        toolName=workflow_event.get("tool_name"),
        toolArgs=workflow_event.get("tool_args"),
        delta=workflow_event.get("delta"),
        approvalId=workflow_event.get("approval_id"),
        error=workflow_event.get("error")
    )

if __name__ == "__main__":
    import uvicorn
    uvicorn.run(
        "main:app",
        host="0.0.0.0",
        port=8080,
        reload=True,
        log_level="info"
    )
```

### 7.6 LangGraph Workflow

```python
# backend/orchestration/workflow.py
from typing import AsyncIterator, Dict, Any
from langgraph.graph import StateGraph, END
from datetime import datetime
import uuid

from agents.planner_agent import PlannerAgent
from agents.coder_agent import CoderAgent
from agents.tester_agent import TesterAgent
from agents.reviewer_agent import ReviewerAgent

class WorkflowState:
    """Shared state across all agents"""
    def __init__(self):
        self.user_message: str = ""
        self.plan: Dict[str, Any] = {}
        self.code_changes: list = []
        self.test_results: Dict[str, Any] = {}
        self.review_feedback: Dict[str, Any] = {}
        self.approval_pending: Dict[str, bool] = {}
        self.errors: list = []

class SDLCWorkflow:
    """Multi-agent SDLC workflow using LangGraph"""
    
    def __init__(
        self,
        planner: PlannerAgent,
        coder: CoderAgent,
        tester: TesterAgent,
        reviewer: ReviewerAgent
    ):
        self.planner = planner
        self.coder = coder
        self.tester = tester
        self.reviewer = reviewer
        self.graph = self._build_graph()
    
    def _build_graph(self) -> StateGraph:
        """Build LangGraph workflow"""
        workflow = StateGraph(WorkflowState)
        
        # Add nodes
        workflow.add_node("plan", self.planner.execute)
        workflow.add_node("code", self.coder.execute)
        workflow.add_node("test", self.tester.execute)
        workflow.add_node("review", self.reviewer.execute)
        
        # Define edges
        workflow.set_entry_point("plan")
        workflow.add_edge("plan", "code")
        workflow.add_edge("code", "test")
        workflow.add_conditional_edges(
            "test",
            self._should_review,
            {
                "review": "review",
                "end": END
            }
        )
        workflow.add_edge("review", END)
        
        return workflow.compile()
    
    def _should_review(self, state: WorkflowState) -> str:
        """Decide whether to run review based on test results"""
        if state.test_results.get("all_passed"):
            return "review"
        else:
            return "end"
    
    async def execute(
        self,
        message: str,
        state: WorkflowState
    ) -> AsyncIterator[Dict[str, Any]]:
        """
        Execute workflow and yield events.
        
        Yields workflow events that will be converted to AG-UI events.
        """
        state.user_message = message
        
        try:
            # Emit start event
            yield {
                "type": "agent_start",
                "agent_id": "workflow",
                "content": f"Starting SDLC workflow for: {message}",
                "timestamp": datetime.utcnow().isoformat()
            }
            
            # Execute graph
            async for event in self.graph.astream(state):
                # Yield events from each agent
                for agent_id, agent_state in event.items():
                    if agent_id == "plan":
                        yield {
                            "type": "agent_start",
                            "agent_id": "planner",
                            "content": "🎯 Planning task...",
                            "timestamp": datetime.utcnow().isoformat()
                        }
                        
                        # Emit plan details
                        yield {
                            "type": "state_update",
                            "agent_id": "planner",
                            "delta": {
                                "plan": agent_state.plan,
                                "files_to_modify": agent_state.plan.get("files", [])
                            },
                            "timestamp": datetime.utcnow().isoformat()
                        }
                        
                        yield {
                            "type": "agent_complete",
                            "agent_id": "planner",
                            "content": f"✅ Plan created with {len(agent_state.plan.get('steps', []))} steps",
                            "timestamp": datetime.utcnow().isoformat()
                        }
                    
                    elif agent_id == "code":
                        yield {
                            "type": "agent_start",
                            "agent_id": "coder",
                            "content": "💻 Writing code...",
                            "timestamp": datetime.utcnow().isoformat()
                        }
                        
                        # Emit each file change
                        for change in agent_state.code_changes:
                            # Check if approval needed
                            if change.get("requires_approval"):
                                approval_id = str(uuid.uuid4())
                                state.approval_pending[approval_id] = False
                                
                                yield {
                                    "type": "approval_needed",
                                    "agent_id": "coder",
                                    "content": f"Approval needed to modify {change['file']}",
                                    "approval_id": approval_id,
                                    "tool_name": "file_edit",
                                    "tool_args": change,
                                    "timestamp": datetime.utcnow().isoformat()
                                }
                                
                                # Wait for approval (mock - real implementation would wait)
                                # In practice, this would await a signal from state_manager
                                await asyncio.sleep(0.1)
                            
                            # Emit tool execution
                            yield {
                                "type": "tool_start",
                                "agent_id": "coder",
                                "tool_name": "file_edit",
                                "tool_args": {
                                    "file": change["file"],
                                    "description": change.get("description")
                                },
                                "timestamp": datetime.utcnow().isoformat()
                            }
                            
                            yield {
                                "type": "tool_complete",
                                "agent_id": "coder",
                                "tool_name": "file_edit",
                                "content": f"Modified {change['file']}",
                                "timestamp": datetime.utcnow().isoformat()
                            }
                        
                        yield {
                            "type": "agent_complete",
                            "agent_id": "coder",
                            "content": f"✅ Modified {len(agent_state.code_changes)} files",
                            "timestamp": datetime.utcnow().isoformat()
                        }
                    
                    elif agent_id == "test":
                        yield {
                            "type": "agent_start",
                            "agent_id": "tester",
                            "content": "🧪 Running tests...",
                            "timestamp": datetime.utcnow().isoformat()
                        }
                        
                        # Emit test execution
                        yield {
                            "type": "tool_start",
                            "agent_id": "tester",
                            "tool_name": "run_tests",
                            "tool_args": {
                                "test_suite": "all"
                            },
                            "timestamp": datetime.utcnow().isoformat()
                        }
                        
                        yield {
                            "type": "tool_complete",
                            "agent_id": "tester",
                            "tool_name": "run_tests",
                            "content": f"Tests: {agent_state.test_results.get('passed', 0)}/{agent_state.test_results.get('total', 0)} passed",
                            "timestamp": datetime.utcnow().isoformat()
                        }
                        
                        # Emit state delta
                        yield {
                            "type": "state_update",
                            "agent_id": "tester",
                            "delta": {
                                "tests_passed": agent_state.test_results.get("passed"),
                                "tests_total": agent_state.test_results.get("total"),
                                "coverage": agent_state.test_results.get("coverage")
                            },
                            "timestamp": datetime.utcnow().isoformat()
                        }
                        
                        yield {
                            "type": "agent_complete",
                            "agent_id": "tester",
                            "content": "✅ Testing complete",
                            "timestamp": datetime.utcnow().isoformat()
                        }
                    
                    elif agent_id == "review":
                        yield {
                            "type": "agent_start",
                            "agent_id": "reviewer",
                            "content": "👀 Reviewing code...",
                            "timestamp": datetime.utcnow().isoformat()
                        }
                        
                        # Emit review results
                        for issue in agent_state.review_feedback.get("issues", []):
                            yield {
                                "type": "state_update",
                                "agent_id": "reviewer",
                                "delta": {
                                    "review_issue": issue
                                },
                                "timestamp": datetime.utcnow().isoformat()
                            }
                        
                        yield {
                            "type": "agent_complete",
                            "agent_id": "reviewer",
                            "content": f"✅ Review complete: {len(agent_state.review_feedback.get('issues', []))} issues found",
                            "timestamp": datetime.utcnow().isoformat()
                        }
            
            # Emit completion
            yield {
                "type": "agent_complete",
                "agent_id": "workflow",
                "content": "🎉 Workflow completed successfully!",
                "timestamp": datetime.utcnow().isoformat()
            }
            
        except Exception as e:
            yield {
                "type": "error",
                "agent_id": "workflow",
                "error": {
                    "code": "workflow_error",
                    "message": str(e)
                },
                "timestamp": datetime.utcnow().isoformat()
            }
```

---

## 8. Integration Patterns

### 8.1 Message Flow Diagram

```
User Input (Copilot Chat)
         ↓
    Chat Participant
         ↓
    AGUIConnection.sendMessage()
         ↓
    HTTP POST /agui/invoke
         ↓
    Backend: SDLCWorkflow.execute()
         ↓
    ┌─────────────────┐
    │  Agent Pipeline │
    ├─────────────────┤
    │ 1. Planner      │ → Plan events
    │ 2. Coder        │ → Tool events + Approval requests
    │ 3. Tester       │ → Tool events + State deltas
    │ 4. Reviewer     │ → State deltas
    └─────────────────┘
         ↓
    Convert to AG-UI events
         ↓
    SSE Stream (format_sse)
         ↓
    AGUIConnection.parseSSEStream()
         ↓
    ChatParticipant.handleAGUIEvent()
         ↓
    ┌──────────────────────┐
    │  Route to outputs:   │
    ├──────────────────────┤
    │ • Chat stream        │ → User sees text
    │ • Activity Panel     │ → Visual updates
    │ • Status Bar         │ → Quick status
    │ • Approval Modal     │ → User decision
    └──────────────────────┘
```

### 8.2 State Synchronization Pattern

```typescript
// Frontend state (Extension)
interface FrontendState {
  sessionId: string;
  currentAgent: string;
  filesModified: string[];
  testsRun: number;
  testsPassed: number;
  approvalsPending: number;
}

// Backend state (Python)
class WorkflowState:
    session_id: str
    current_agent: str
    files_modified: List[str]
    tests_run: int
    tests_passed: int
    approvals_pending: int

// Synchronization via STATE_DELTA events
{
  "type": "STATE_DELTA",
  "delta": {
    "currentAgent": "coder",
    "filesModified": ["auth.ts", "user.model.ts"],
    "testsRun": 12
  }
}

// Frontend applies delta
function applyStateDelta(currentState, delta) {
  return { ...currentState, ...delta };
}
```

### 8.3 Error Handling Pattern

```python
# Backend: Structured error events
try:
    result = await agent.execute(task)
except ValidationError as e:
    yield {
        "type": "error",
        "error": {
            "code": "validation_error",
            "message": str(e),
            "details": {"field": e.field, "value": e.value},
            "recoverable": True
        }
    }
except ToolExecutionError as e:
    yield {
        "type": "error",
        "error": {
            "code": "tool_error",
            "message": f"Tool {e.tool_name} failed",
            "details": {"tool": e.tool_name, "args": e.args},
            "recoverable": True
        }
    }
except Exception as e:
    yield {
        "type": "error",
        "error": {
            "code": "unknown_error",
            "message": str(e),
            "recoverable": False
        }
    }
```

```typescript
// Frontend: Error recovery
private async handleError(event: AGUIEvent): Promise<void> {
  const error = event.error!;
  
  // Show in chat
  this.stream.markdown(`❌ ${error.message}`);
  
  // Show in Activity Panel
  this.activityPanel.addError(error);
  
  // If recoverable, offer retry
  if (error.code === 'validation_error' || error.code === 'tool_error') {
    const retry = await vscode.window.showErrorMessage(
      `Error: ${error.message}`,
      'Retry',
      'Cancel'
    );
    
    if (retry === 'Retry') {
      // Retry logic
      await this.retryLastOperation();
    }
  } else {
    // Fatal error, stop execution
    this.statusBar.setStatus('❌ Error', 'error');
  }
}
```

### 8.4 Approval Gate Pattern

```python
# Backend: Request approval
async def execute_dangerous_operation(operation):
    # Request approval
    approval_id = str(uuid.uuid4())
    
    yield {
        "type": "approval_needed",
        "approval_id": approval_id,
        "content": f"About to {operation['action']}. This cannot be undone.",
        "tool_name": operation["tool"],
        "tool_args": operation["args"]
    }
    
    # Wait for approval (using state manager)
    approved = await state_manager.wait_for_approval(approval_id, timeout=60)
    
    if approved:
        # Execute operation
        result = await execute_tool(operation)
        yield {
            "type": "tool_complete",
            "content": f"Completed {operation['action']}"
        }
    else:
        yield {
            "type": "tool_complete",
            "content": f"Cancelled {operation['action']}"
        }
```

```typescript
// Frontend: Show approval modal
private async handleApprovalRequest(event: AGUIEvent): Promise<void> {
  const details = `
Tool: ${event.toolName}
${JSON.stringify(event.toolArgs, null, 2)}
  `;
  
  const result = await vscode.window.showWarningMessage(
    event.content!,
    {
      modal: true,
      detail: details
    },
    'Approve',
    'Reject',
    'View Details'
  );
  
  if (result === 'View Details') {
    // Open detail panel
    await this.showApprovalDetails(event);
    // Re-ask
    return this.handleApprovalRequest(event);
  }
  
  // Send approval response
  await this.aguiConnection.sendApprovalResponse({
    approvalId: event.approvalId!,
    approved: result === 'Approve',
    timestamp: new Date().toISOString()
  });
}
```

---

## 9. State Management

### 9.1 State Structure

```typescript
interface GlobalState {
  // Session info
  sessionId: string;
  threadId: string;
  workspaceRoot: string;
  
  // Agent status
  agents: {
    planner: AgentStatus;
    coder: AgentStatus;
    tester: AgentStatus;
    reviewer: AgentStatus;
  };
  
  // Current work
  currentTask: string;
  currentAgent: string;
  currentFile: string;
  
  // Work completed
  plan: Plan | null;
  filesModified: FileChange[];
  testsRun: TestResult[];
  reviewIssues: ReviewIssue[];
  
  // Approvals
  approvalsPending: Approval[];
  approvalsCompleted: Approval[];
  
  // Errors
  errors: ErrorEvent[];
}

interface AgentStatus {
  state: 'idle' | 'running' | 'completed' | 'error';
  progress?: number;
  currentAction?: string;
}
```

### 9.2 State Persistence

```python
# Backend: State persistence using Redis
from redis import Redis
import json

class StateManager:
    def __init__(self):
        self.redis = Redis(host='localhost', port=6379, decode_responses=True)
    
    def save_state(self, session_id: str, state: WorkflowState):
        """Persist state to Redis"""
        key = f"session:{session_id}:state"
        data = {
            "user_message": state.user_message,
            "plan": state.plan,
            "code_changes": state.code_changes,
            "test_results": state.test_results,
            "review_feedback": state.review_feedback
        }
        self.redis.setex(key, 3600, json.dumps(data))  # 1 hour TTL
    
    def load_state(self, session_id: str) -> WorkflowState:
        """Load state from Redis"""
        key = f"session:{session_id}:state"
        data = self.redis.get(key)
        if data:
            state = WorkflowState()
            parsed = json.loads(data)
            state.user_message = parsed["user_message"]
            state.plan = parsed["plan"]
            state.code_changes = parsed["code_changes"]
            state.test_results = parsed["test_results"]
            state.review_feedback = parsed["review_feedback"]
            return state
        return WorkflowState()
    
    async def wait_for_approval(self, approval_id: str, timeout: int = 60) -> bool:
        """Wait for approval decision"""
        key = f"approval:{approval_id}"
        
        # Poll for approval (in production, use pub/sub)
        for _ in range(timeout * 10):  # Check every 100ms
            result = self.redis.get(key)
            if result is not None:
                self.redis.delete(key)
                return result == "true"
            await asyncio.sleep(0.1)
        
        # Timeout: default to reject
        return False
    
    def store_approval(self, approval_id: str, approved: bool):
        """Store approval decision"""
        key = f"approval:{approval_id}"
        self.redis.setex(key, 300, "true" if approved else "false")  # 5 min TTL
```

### 9.3 State Snapshots

```typescript
// Frontend: Periodic state snapshots
class StateSnapshotManager {
  private state: GlobalState;
  private snapshotInterval: NodeJS.Timeout;
  
  constructor(private aguiConnection: AGUIConnection) {
    // Take snapshot every 30 seconds
    this.snapshotInterval = setInterval(() => {
      this.takeSnapshot();
    }, 30000);
  }
  
  private async takeSnapshot(): Promise<void> {
    const snapshot = {
      timestamp: new Date().toISOString(),
      state: this.state
    };
    
    // Send to backend
    await this.aguiConnection.sendStateSnapshot(snapshot);
    
    // Save locally
    await vscode.workspace.fs.writeFile(
      vscode.Uri.file('.vscode/agent-state.json'),
      Buffer.from(JSON.stringify(snapshot, null, 2))
    );
  }
  
  async restoreFromSnapshot(snapshotId: string): Promise<void> {
    // Load from backend or local file
    const snapshot = await this.loadSnapshot(snapshotId);
    this.state = snapshot.state;
    
    // Update all UI components
    this.activityPanel.restoreState(this.state);
    this.statusBar.restoreState(this.state);
  }
  
  dispose(): void {
    clearInterval(this.snapshotInterval);
  }
}
```

---

## 10. Security & Compliance

### 10.1 Security Requirements

**Authentication & Authorization**:
- Backend requires API key or OAuth token
- Extension stores credentials securely via VS Code secret storage
- Per-user sessions isolated
- Role-based access control (admin, developer, viewer)

**Data Protection**:
- TLS 1.3 for all network communication
- Secrets never logged or sent to Activity Panel
- Workspace data stays local unless explicitly shared
- Code never sent to external LLM without user consent

**Input Validation**:
- All user inputs sanitized
- File paths validated (no directory traversal)
- LLM outputs validated before execution
- SQL/command injection prevention

**Rate Limiting**:
- Backend: 100 requests/min per user
- LLM calls: Configurable per-workspace quota
- Approval timeouts: 5 minutes default

### 10.2 Compliance

**SOC 2 Type II**:
- Audit logs for all agent actions
- Access controls documented
- Data retention policies
- Incident response procedures

**GDPR**:
- User data deletable on request
- Data minimization (only collect necessary data)
- Privacy policy in extension manifest
- Cookie consent for telemetry

**Enterprise Requirements**:
- Self-hosted deployment option
- SSO integration (SAML, OAuth)
- Offline mode support
- Air-gapped environment support

### 10.3 Security Implementation

```typescript
// Secure credential storage
import * as vscode from 'vscode';

class SecureCredentialManager {
  private secretStorage: vscode.SecretStorage;
  
  constructor(context: vscode.ExtensionContext) {
    this.secretStorage = context.secrets;
  }
  
  async storeApiKey(apiKey: string): Promise<void> {
    await this.secretStorage.store('ai-sdlc-agent.apiKey', apiKey);
  }
  
  async getApiKey(): Promise<string | undefined> {
    return await this.secretStorage.get('ai-sdlc-agent.apiKey');
  }
  
  async deleteApiKey(): Promise<void> {
    await this.secretStorage.delete('ai-sdlc-agent.apiKey');
  }
}

// Input sanitization
function sanitizeFilePath(path: string, workspaceRoot: string): string {
  const resolved = vscode.Uri.file(path).fsPath;
  
  // Ensure path is within workspace
  if (!resolved.startsWith(workspaceRoot)) {
    throw new Error('Path outside workspace not allowed');
  }
  
  // Prevent directory traversal
  if (path.includes('..')) {
    throw new Error('Directory traversal not allowed');
  }
  
  return resolved;
}

// Rate limiting
class RateLimiter {
  private requests: Map<string, number[]> = new Map();
  
  isAllowed(userId: string, maxRequests: number = 100, windowMs: number = 60000): boolean {
    const now = Date.now();
    const userRequests = this.requests.get(userId) || [];
    
    // Remove old requests outside window
    const recentRequests = userRequests.filter(time => now - time < windowMs);
    
    if (recentRequests.length >= maxRequests) {
      return false;
    }
    
    recentRequests.push(now);
    this.requests.set(userId, recentRequests);
    return true;
  }
}
```

---

## 11. Testing Strategy

### 11.1 Test Coverage Goals

| Component | Unit Tests | Integration Tests | E2E Tests |
|-----------|------------|-------------------|-----------|
| Extension | 80% | 60% | 40% |
| Backend | 85% | 70% | 50% |
| Agents | 90% | 75% | 60% |
| Overall | 85% | 68% | 50% |

### 11.2 Test Types

**Unit Tests**:
- Individual agent logic
- State management functions
- Event parsers
- Utility functions

**Integration Tests**:
- AG-UI connection
- Activity Panel updates
- Approval workflows
- Multi-agent coordination

**End-to-End Tests**:
- Full SDLC workflow
- User interactions
- Error scenarios
- Performance tests

### 11.3 Test Implementation

```typescript
// Unit test example (Jest)
import { ChatParticipant } from '../src/chat/participant';
import { AGUIConnection } from '../src/agui/connection';

describe('ChatParticipant', () => {
  let participant: ChatParticipant;
  let mockConnection: jest.Mocked<AGUIConnection>;
  
  beforeEach(() => {
    mockConnection = {
      sendMessage: jest.fn(),
      sendApprovalResponse: jest.fn()
    } as any;
    
    participant = new ChatParticipant(mockConnection, null, null);
  });
  
  test('should send message to backend', async () => {
    const request = { prompt: 'Add login API' } as any;
    const stream = { markdown: jest.fn() } as any;
    
    mockConnection.sendMessage.mockResolvedValue({
      [Symbol.asyncIterator]: async function* () {
        yield {
          type: 'TEXT_MESSAGE_CONTENT',
          content: 'Creating login API...'
        };
      }
    });
    
    await participant.handle(request, {}, stream, {} as any);
    
    expect(mockConnection.sendMessage).toHaveBeenCalledWith(
      expect.objectContaining({ message: 'Add login API' })
    );
    expect(stream.markdown).toHaveBeenCalledWith('Creating login API...');
  });
});
```

```python
# Backend test example (pytest)
import pytest
from main import app
from fastapi.testclient import TestClient

client = TestClient(app)

def test_health_check():
    response = client.get("/health")
    assert response.status_code == 200
    assert response.json()["status"] == "healthy"

@pytest.mark.asyncio
async def test_agui_invoke():
    response = client.post(
        "/agui/invoke",
        json={
            "message": "Add login API",
            "sessionId": "test-session",
            "threadId": "1"
        },
        headers={"Accept": "text/event-stream"}
    )
    
    assert response.status_code == 200
    assert "text/event-stream" in response.headers["content-type"]
    
    # Parse SSE events
    events = list(parse_sse(response.text))
    assert len(events) > 0
    assert events[0]["type"] == "SESSION_START"

def parse_sse(text):
    for line in text.split('\n'):
        if line.startswith('data: '):
            data = line[6:]
            if data != '[DONE]':
                yield json.loads(data)
```

---

## 12. Deployment Plan

### 12.1 Development Environment

```bash
# Backend setup
cd backend
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate
pip install -r requirements.txt
python main.py  # Runs on http://localhost:8080

# Extension setup
cd extension
npm install
npm run compile
# Press F5 in VS Code to debug
```

### 12.2 Production Deployment

**Backend Deployment** (Docker + Kubernetes):

```dockerfile
# Dockerfile
FROM python:3.11-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

EXPOSE 8080

CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8080"]
```

```yaml
# kubernetes-deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: ai-sdlc-agent
spec:
  replicas: 3
  selector:
    matchLabels:
      app: ai-sdlc-agent
  template:
    metadata:
      labels:
        app: ai-sdlc-agent
    spec:
      containers:
      - name: backend
        image: ai-sdlc-agent:latest
        ports:
        - containerPort: 8080
        env:
        - name: OPENAI_API_KEY
          valueFrom:
            secretKeyRef:
              name: ai-sdlc-secrets
              key: openai-api-key
        resources:
          requests:
            memory: "2Gi"
            cpu: "1000m"
          limits:
            memory: "4Gi"
            cpu: "2000m"
---
apiVersion: v1
kind: Service
metadata:
  name: ai-sdlc-service
spec:
  selector:
    app: ai-sdlc-agent
  ports:
  - port: 80
    targetPort: 8080
  type: LoadBalancer
```

**Extension Publishing**:

```bash
# Install vsce
npm install -g @vscode/vsce

# Package extension
cd extension
vsce package

# Publish to marketplace
vsce publish
```

### 12.3 Monitoring & Observability

**Telemetry Setup**:

```typescript
// Extension telemetry
import TelemetryReporter from '@vscode/extension-telemetry';

const reporter = new TelemetryReporter(
  extensionId,
  extensionVersion,
  telemetryKey
);

// Track events
reporter.sendTelemetryEvent('agent.taskCompleted', {
  agent: 'coder',
  filesModified: '3',
  duration: '45s'
});

// Track errors
reporter.sendTelemetryErrorEvent('agent.error', {
  errorCode: 'tool_execution_failed',
  agent: 'tester'
});
```

**Backend Monitoring** (Prometheus + Grafana):

```python
# Add Prometheus metrics
from prometheus_client import Counter, Histogram, generate_latest

# Metrics
requests_total = Counter('agui_requests_total', 'Total AG-UI requests')
request_duration = Histogram('agui_request_duration_seconds', 'Request duration')

@app.get("/metrics")
async def metrics():
    return Response(generate_latest(), media_type="text/plain")

# Instrument endpoints
@app.post("/agui/invoke")
@request_duration.time()
async def invoke_agent(request: Request):
    requests_total.inc()
    # ... rest of implementation
```

---

## 13. Success Metrics

### 13.1 Key Performance Indicators (KPIs)

**Adoption Metrics**:
- Monthly Active Users (MAU)
- Daily Active Users (DAU)
- DAU/MAU ratio > 40%
- Extension installs growth rate
- User retention (30-day, 90-day)

**Usage Metrics**:
- Tasks completed per user per day
- Average task completion time
- Agent invocations per session
- Approval acceptance rate
- Feature adoption rates

**Quality Metrics**:
- Code generated: Tests passing rate > 90%
- Code generated: Review approval rate > 85%
- User satisfaction (NPS) > 40
- Bug reports per 1000 users < 5
- Critical bugs per release = 0

**Performance Metrics**:
- Extension activation time < 1s
- Chat first response time < 2s
- Event processing latency < 100ms
- Backend uptime > 99.9%
- P95 response time < 5s

### 13.2 Success Criteria (6 Months Post-Launch)

| Metric | Target | Stretch Goal |
|--------|--------|--------------|
| Total Users | 10,000 | 25,000 |
| DAU | 2,000 | 5,000 |
| Tasks Completed | 50,000 | 150,000 |
| NPS Score | 40+ | 60+ |
| Code Quality (Tests Pass) | 90% | 95% |
| User Retention (30d) | 50% | 70% |
| Marketplace Rating | 4.0+ | 4.5+ |

### 13.3 Measurement Dashboard

```python
# Analytics event tracking
class AnalyticsTracker:
    def track_task_start(self, user_id: str, task: str):
        self.mixpanel.track(user_id, 'Task Started', {
            'task_type': task,
            'timestamp': datetime.utcnow().isoformat()
        })
    
    def track_task_complete(self, user_id: str, task: str, duration: int, success: bool):
        self.mixpanel.track(user_id, 'Task Completed', {
            'task_type': task,
            'duration_seconds': duration,
            'success': success,
            'timestamp': datetime.utcnow().isoformat()
        })
    
    def track_approval_decision(self, user_id: str, approved: bool, operation: str):
        self.mixpanel.track(user_id, 'Approval Decision', {
            'approved': approved,
            'operation': operation,
            'timestamp': datetime.utcnow().isoformat()
        })
```

---

## Conclusion

This planned implementation provides a comprehensive roadmap for building an AI SDLC agent using the hybrid architecture combining VS Code Copilot Chat, A2UI, and AG-UI protocols.

**Key Takeaways**:

1. ✅ **Hybrid Protocol Stack**: Best of all worlds - familiar chat + standardized protocols + rich UI
2. ✅ **Multi-Agent System**: 4 specialized agents (Planner, Coder, Tester, Reviewer) working in concert
3. ✅ **Real-time Transparency**: Activity Panel shows every agent action with A2UI components
4. ✅ **Human-in-the-Loop**: Built-in approval gates for critical operations
5. ✅ **Future-Proof**: Industry-standard protocols ensure compatibility with future tools
6. ✅ **Production-Ready**: Complete implementation with testing, security, and deployment plans

**Next Steps**:

1. Start Phase 1: Foundation (Weeks 1-2)
2. Set up development environment
3. Create basic prototype
4. Gather early feedback
5. Iterate based on user needs

**Timeline**: 12 weeks from start to marketplace launch

---

**Document Status**: ✅ Ready for Implementation

**Last Updated**: December 6, 2026  
**Version**: 1.0  
**Author**: AI SDLC Agent Team
