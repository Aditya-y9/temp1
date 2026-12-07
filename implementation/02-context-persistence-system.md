# Context Persistence System Implementation Plan

## Overview
Implement Continuous Memory system (inspired by Entire Brain) that stores coding sessions, prompts, and learnings in repositories, enabling 71% reduction in token usage through intelligent context retrieval.

## Business Value
- 71% reduction in token usage (cost savings)
- Agents learn from past mistakes
- Shared team memory vs. individual machine storage
- Faster context loading and reasoning
- Build organizational knowledge base

## Architecture

```
Context Layers:
1. Persistent Memory (PostgreSQL + Vector DB)
   - Project decisions
   - Architecture patterns
   - Resolved issues
   - Coding standards
   - Historical conversations

2. Session Memory (Redis Cache)
   - Current task context
   - Recent file changes
   - Active conversations
   - Temporary decisions

3. Working Memory (LLM Context)
   - Immediate task only
   - Relevant code snippets
   - Current file content
   - Recent chat history
```

## Technical Specification

### 1. Storage Architecture

```typescript
// Memory Storage Schema
interface PersistentMemory {
  id: string;
  type: 'decision' | 'pattern' | 'issue' | 'standard' | 'conversation';
  projectId: string;
  content: string;
  embedding: number[];  // Vector embedding for semantic search
  metadata: {
    createdAt: number;
    createdBy: string;
    tags: string[];
    relevanceScore?: number;
    usageCount: number;
    lastAccessed: number;
  };
  relatedMemories: string[];  // Links to related memories
  context: {
    files?: string[];
    functions?: string[];
    technologies?: string[];
    agents?: string[];
  };
}

interface SessionMemory {
  sessionId: string;
  startedAt: number;
  userId: string;
  projectId: string;
  taskContext: {
    goal: string;
    currentStep: string;
    completedSteps: string[];
    pendingSteps: string[];
  };
  fileChanges: FileChange[];
  conversationHistory: Message[];
  temporaryDecisions: Decision[];
  ttl: number;  // Time to live in seconds
}

interface WorkingMemory {
  taskId: string;
  relevantCode: CodeSnippet[];
  currentFile: string;
  recentContext: string[];
  tokenBudget: {
    total: number;
    used: number;
    reserved: {
      input: number;
      output: number;
      reasoning: number;
    };
  };
}
```

### 2. Vector Database for Semantic Search

```python
from typing import List, Dict
import chromadb
from sentence_transformers import SentenceTransformer

class VectorMemoryStore:
    def __init__(self):
        self.client = chromadb.PersistentClient(path="./memory_db")
        self.collection = self.client.get_or_create_collection(
            name="code_memory",
            metadata={"hnsw:space": "cosine"}
        )
        self.encoder = SentenceTransformer('all-MiniLM-L6-v2')
    
    async def store_memory(self, memory: PersistentMemory) -> None:
        """
        Store memory with vector embedding
        """
        # Generate embedding
        embedding = self.encoder.encode(memory.content).tolist()
        
        # Store in vector DB
        self.collection.add(
            ids=[memory.id],
            embeddings=[embedding],
            documents=[memory.content],
            metadatas=[{
                'type': memory.type,
                'project_id': memory.projectId,
                'created_at': memory.metadata.createdAt,
                'tags': ','.join(memory.metadata.tags)
            }]
        )
    
    async def search_memories(
        self,
        query: str,
        project_id: str,
        top_k: int = 5,
        filters: Dict = None
    ) -> List[PersistentMemory]:
        """
        Semantic search for relevant memories
        """
        # Generate query embedding
        query_embedding = self.encoder.encode(query).tolist()
        
        # Build filter
        where_filter = {'project_id': project_id}
        if filters:
            where_filter.update(filters)
        
        # Search
        results = self.collection.query(
            query_embeddings=[query_embedding],
            n_results=top_k,
            where=where_filter
        )
        
        # Convert to PersistentMemory objects
        memories = []
        for i, doc_id in enumerate(results['ids'][0]):
            memories.append(
                await self.load_full_memory(doc_id)
            )
        
        return memories
    
    async def load_full_memory(self, memory_id: str) -> PersistentMemory:
        """
        Load full memory details from PostgreSQL
        """
        # Implementation depends on your DB setup
        pass
```

### 3. Context Compression & Retrieval

```typescript
class ContextManager {
  private vectorStore: VectorMemoryStore;
  private sessionCache: RedisClient;
  private tokenBudget: TokenBudget;
  
  async buildContext(
    task: string,
    projectId: string,
    maxTokens: number = 50000
  ): Promise<WorkingMemory> {
    
    // Allocate token budget
    const budget = this.allocateTokenBudget(maxTokens);
    
    // Step 1: Semantic search for relevant past context
    const relevantMemories = await this.vectorStore.search_memories(
      task,
      projectId,
      top_k: 10
    );
    
    // Step 2: Load session context from cache
    const sessionContext = await this.loadSessionContext();
    
    // Step 3: Extract relevant code snippets
    const codeContext = await this.extractRelevantCode(
      task,
      relevantMemories
    );
    
    // Step 4: Build hierarchical context
    const workingMemory: WorkingMemory = {
      taskId: generateId(),
      relevantCode: codeContext,
      currentFile: sessionContext.currentFile,
      recentContext: this.buildRecentContext(
        relevantMemories,
        sessionContext,
        budget.input
      ),
      tokenBudget: budget
    };
    
    return workingMemory;
  }
  
  private allocateTokenBudget(total: number): TokenBudget {
    return {
      total,
      used: 0,
      reserved: {
        input: Math.floor(total * 0.3),    // 30% for context
        output: Math.floor(total * 0.5),   // 50% for code/output
        reasoning: Math.floor(total * 0.2) // 20% for reasoning
      }
    };
  }
  
  private buildRecentContext(
    memories: PersistentMemory[],
    session: SessionMemory,
    tokenBudget: number
  ): string[] {
    const context: string[] = [];
    let tokensUsed = 0;
    
    // Prioritize recent session context
    for (const msg of session.conversationHistory.slice(-5)) {
      const tokens = this.estimateTokens(msg.content);
      if (tokensUsed + tokens > tokenBudget) break;
      
      context.push(msg.content);
      tokensUsed += tokens;
    }
    
    // Add relevant historical context
    for (const memory of memories) {
      const tokens = this.estimateTokens(memory.content);
      if (tokensUsed + tokens > tokenBudget) break;
      
      context.push(this.formatMemory(memory));
      tokensUsed += tokens;
      
      // Update usage statistics
      this.updateMemoryStats(memory.id);
    }
    
    return context;
  }
  
  private estimateTokens(text: string): number {
    // Rough estimation: 1 token ≈ 4 characters
    return Math.ceil(text.length / 4);
  }
}
```

### 4. Session Management

```python
class SessionManager:
    def __init__(self):
        self.redis = RedisClient()
        self.db = PostgresClient()
    
    async def create_session(
        self,
        user_id: str,
        project_id: str,
        goal: str
    ) -> SessionMemory:
        """
        Create new session with TTL
        """
        session_id = generate_uuid()
        
        session = SessionMemory(
            sessionId=session_id,
            startedAt=int(time.time()),
            userId=user_id,
            projectId=project_id,
            taskContext={
                'goal': goal,
                'currentStep': 'planning',
                'completedSteps': [],
                'pendingSteps': []
            },
            fileChanges=[],
            conversationHistory=[],
            temporaryDecisions=[],
            ttl=86400  # 24 hours
        )
        
        # Store in Redis with TTL
        await self.redis.setex(
            f"session:{session_id}",
            session.ttl,
            json.dumps(session)
        )
        
        return session
    
    async def update_session(
        self,
        session_id: str,
        updates: Dict
    ) -> None:
        """
        Update session context
        """
        session_key = f"session:{session_id}"
        session_data = await self.redis.get(session_key)
        
        if not session_data:
            raise SessionNotFoundError(session_id)
        
        session = json.loads(session_data)
        session.update(updates)
        
        # Reset TTL on update
        await self.redis.setex(
            session_key,
            86400,
            json.dumps(session)
        )
    
    async def persist_session(self, session_id: str) -> None:
        """
        Convert session to permanent memories
        """
        session = await self.load_session(session_id)
        
        # Extract learnings and decisions
        memories = []
        
        # Store important decisions
        for decision in session.temporaryDecisions:
            if decision.importance >= 7:  # Only important decisions
                memory = PersistentMemory(
                    id=generate_uuid(),
                    type='decision',
                    projectId=session.projectId,
                    content=decision.rationale,
                    metadata={
                        'createdAt': decision.timestamp,
                        'createdBy': session.userId,
                        'tags': decision.tags,
                        'usageCount': 0,
                        'lastAccessed': int(time.time())
                    },
                    context={
                        'files': [fc.path for fc in session.fileChanges],
                        'agents': decision.agentIds
                    }
                )
                memories.append(memory)
        
        # Store successful patterns
        if session.taskContext['goal'] and \
           len(session.taskContext['completedSteps']) > 0:
            pattern_memory = PersistentMemory(
                id=generate_uuid(),
                type='pattern',
                projectId=session.projectId,
                content=f"Successfully completed: {session.taskContext['goal']}",
                metadata={
                    'createdAt': int(time.time()),
                    'createdBy': session.userId,
                    'tags': ['success', 'pattern'],
                    'usageCount': 0,
                    'lastAccessed': int(time.time())
                },
                context={
                    'files': [fc.path for fc in session.fileChanges]
                }
            )
            memories.append(pattern_memory)
        
        # Save all memories
        vector_store = VectorMemoryStore()
        for memory in memories:
            await vector_store.store_memory(memory)
            await self.db.insert('persistent_memory', memory)
```

### 5. Memory Summarization

```typescript
class MemorySummarizer {
  private llm: LLMClient;
  
  async summarizeOldMemories(
    projectId: string,
    olderThanDays: number = 30
  ): Promise<void> {
    // Find old, low-usage memories
    const oldMemories = await this.db.query(`
      SELECT * FROM persistent_memory
      WHERE project_id = $1
        AND created_at < $2
        AND usage_count < 3
      ORDER BY created_at ASC
      LIMIT 100
    `, [projectId, Date.now() - (olderThanDays * 86400000)]);
    
    // Group similar memories
    const groups = this.groupSimilarMemories(oldMemories);
    
    // Summarize each group
    for (const group of groups) {
      const summary = await this.llm.chat({
        messages: [{
          role: 'user',
          content: `Summarize these related code decisions into a concise pattern:
          
${group.map(m => m.content).join('\n---\n')}

Output a single consolidated memory that captures the key learnings.`
        }]
      });
      
      // Create summarized memory
      const summarizedMemory: PersistentMemory = {
        id: generateId(),
        type: 'pattern',
        projectId,
        content: summary.content,
        metadata: {
          createdAt: Date.now(),
          createdBy: 'system',
          tags: ['summarized', ...this.extractCommonTags(group)],
          usageCount: group.reduce((sum, m) => sum + m.metadata.usageCount, 0),
          lastAccessed: Date.now()
        },
        relatedMemories: group.map(m => m.id),
        context: this.mergeContexts(group)
      };
      
      // Store summary and delete originals
      await this.vectorStore.store_memory(summarizedMemory);
      await this.db.transaction(async (tx) => {
        await tx.insert('persistent_memory', summarizedMemory);
        await tx.delete('persistent_memory', {
          id: { $in: group.map(m => m.id) }
        });
      });
    }
  }
  
  private groupSimilarMemories(memories: PersistentMemory[]): PersistentMemory[][] {
    // Use cosine similarity to group similar memories
    const groups: PersistentMemory[][] = [];
    const used = new Set<string>();
    
    for (const memory of memories) {
      if (used.has(memory.id)) continue;
      
      const group = [memory];
      used.add(memory.id);
      
      for (const other of memories) {
        if (used.has(other.id)) continue;
        
        const similarity = this.cosineSimilarity(
          memory.embedding,
          other.embedding
        );
        
        if (similarity > 0.85) {
          group.push(other);
          used.add(other.id);
        }
      }
      
      if (group.length >= 2) {
        groups.push(group);
      }
    }
    
    return groups;
  }
}
```

### 6. Token Budget Monitoring

```typescript
class TokenBudgetMonitor {
  private metrics: MetricsClient;
  
  trackUsage(taskId: string, usage: TokenUsage): void {
    const workingMemory = this.getWorkingMemory(taskId);
    
    workingMemory.tokenBudget.used += usage.total;
    
    // Alert if exceeding budget
    if (workingMemory.tokenBudget.used > workingMemory.tokenBudget.total * 0.9) {
      this.metrics.alert({
        level: 'warning',
        message: `Task ${taskId} approaching token budget limit`,
        current: workingMemory.tokenBudget.used,
        limit: workingMemory.tokenBudget.total
      });
    }
    
    // Trigger context compression if over budget
    if (workingMemory.tokenBudget.used > workingMemory.tokenBudget.total) {
      this.compressContext(taskId);
    }
  }
  
  private async compressContext(taskId: string): Promise<void> {
    const workingMemory = this.getWorkingMemory(taskId);
    
    // Remove least relevant context items
    workingMemory.recentContext = workingMemory.recentContext
      .sort((a, b) => this.calculateRelevance(b) - this.calculateRelevance(a))
      .slice(0, Math.floor(workingMemory.recentContext.length * 0.7));
    
    // Recalculate token usage
    workingMemory.tokenBudget.used = this.estimateTotalTokens(workingMemory);
  }
}
```

## Implementation Phases

### Phase 1: Foundation (Weeks 1-2)
- [ ] Set up PostgreSQL schema for persistent memory
- [ ] Deploy Vector DB (ChromaDB or Pinecone)
- [ ] Configure Redis for session caching
- [ ] Implement basic memory storage/retrieval

### Phase 2: Semantic Search (Weeks 3-4)
- [ ] Integrate embedding model (SentenceTransformers)
- [ ] Build semantic search functionality
- [ ] Implement similarity grouping
- [ ] Test relevance ranking

### Phase 3: Context Management (Weeks 5-6)
- [ ] Build ContextManager class
- [ ] Implement token budget allocation
- [ ] Create hierarchical context loading
- [ ] Add context compression

### Phase 4: Session Management (Weeks 7-8)
- [ ] Implement SessionManager
- [ ] Build session persistence logic
- [ ] Add session summarization
- [ ] Create cleanup jobs for expired sessions

### Phase 5: Optimization (Weeks 9-10)
- [ ] Memory summarization pipeline
- [ ] Performance optimization
- [ ] Token usage monitoring dashboard
- [ ] Usage analytics

## Success Metrics

### Technical Metrics
- Context retrieval time: < 500ms
- Semantic search accuracy: > 85%
- Token reduction: > 60%
- Cache hit rate: > 70%

### Cost Metrics
- Token cost reduction: 71% target
- Storage cost: < $50/month per project
- Compute cost for embeddings: < $10/month

### User Experience Metrics
- Context relevance score: > 4/5
- Agent recall accuracy: > 90%
- Session restoration time: < 2 seconds

## Testing Strategy

```python
# Unit Tests
def test_memory_storage():
    store = VectorMemoryStore()
    memory = PersistentMemory(
        id="test-1",
        type="decision",
        content="Use TypeScript for type safety"
    )
    
    store.store_memory(memory)
    results = store.search_memories("type safety", "project-1")
    
    assert len(results) > 0
    assert results[0].id == "test-1"

# Integration Tests
async def test_context_building():
    manager = ContextManager()
    context = await manager.buildContext(
        task="Add authentication",
        projectId="project-1",
        maxTokens=50000
    )
    
    assert context.tokenBudget.used < context.tokenBudget.total
    assert len(context.relevantCode) > 0
    assert len(context.recentContext) > 0
```

## Documentation
- Context system architecture guide
- API documentation for memory operations
- Best practices for memory tagging
- Token budget optimization guide

## Next Steps
1. Review storage architecture
2. Select vector database provider
3. Begin Phase 1 implementation
4. Set up monitoring infrastructure
