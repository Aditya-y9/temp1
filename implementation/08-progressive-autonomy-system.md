# Progressive Autonomy System Implementation Plan

## Overview
Implement trust-based autonomy levels that adapt agent behavior based on user confidence, historical success, and risk assessment. The system learns from user interactions to gradually increase automation while maintaining safety and control.

## Business Value
- Builds user trust through gradual capability expansion
- Reduces approval fatigue with proven agent reliability
- Maintains safety through risk-aware decision gates
- Improves productivity as trust increases (60% approval reduction target)
- Adapts to individual user preferences and risk tolerance
- Prevents over-automation disasters with automatic regression to safer levels

## Architecture

```
Progressive Autonomy System:
┌─────────────────────────────────────────────────┐
│           User Interaction Layer                 │
│  (Approvals, Rejections, Feedback)              │
└────────────────┬────────────────────────────────┘
                 │
        ┌────────▼────────┐
        │ Trust Score     │
        │ Engine          │
        └────────┬────────┘
                 │
     ┌───────────┴───────────┐
     │                       │
┌────▼────┐          ┌──────▼──────┐
│ Success │          │ Risk        │
│ Tracker │          │ Analyzer    │
└────┬────┘          └──────┬──────┘
     │                      │
     │  ┌────────────────┐  │
     └─►│ Autonomy Level │◄─┘
        │ Manager        │
        └────────┬────────┘
                 │
        ┌────────▼────────┐
        │ Agent Behavior  │
        │ Modifier        │
        └────────┬────────┘
                 │
     ┌───────────┴───────────┐
     │                       │
┌────▼────┐          ┌──────▼──────┐
│ Gate    │          │ Action      │
│ Rules   │          │ Executor    │
└─────────┘          └─────────────┘
```

## Technical Specification

### 1. Trust Score Engine

```typescript
interface TrustMetrics {
  userId: string;
  domain: string; // 'code', 'tests', 'deployment', 'security', etc.
  metrics: {
    totalActions: number;
    successfulActions: number;
    userApprovals: number;
    userRejections: number;
    userEdits: number;
    automaticSuccesses: number;
    automaticFailures: number;
    rollbacks: number;
  };
  scores: {
    successRate: number; // 0-100
    approvalRate: number; // 0-100
    editRate: number; // 0-100 (lower is better)
    reliability: number; // 0-100
    trustScore: number; // Weighted composite 0-100
  };
  history: Array<{
    timestamp: string;
    action: string;
    outcome: 'approved' | 'rejected' | 'edited' | 'auto-success' | 'auto-fail';
    risk: number;
  }>;
}

class TrustScoreEngine {
  constructor(
    private storage: TrustMetricsStorage
  ) {}
  
  async calculateTrustScore(
    userId: string,
    domain: string
  ): Promise<number> {
    const metrics = await this.storage.getMetrics(userId, domain);
    
    if (metrics.totalActions === 0) {
      return 0; // New user starts at zero trust
    }
    
    // Calculate component scores
    const successRate = (metrics.successfulActions / metrics.totalActions) * 100;
    const approvalRate = (metrics.userApprovals / (metrics.userApprovals + metrics.userRejections)) * 100;
    const editRate = 100 - ((metrics.userEdits / metrics.totalActions) * 100);
    const reliabilityRate = (metrics.automaticSuccesses / (metrics.automaticSuccesses + metrics.automaticFailures)) * 100;
    
    // Weighted composite score
    const trustScore = (
      successRate * 0.35 +      // 35% weight on overall success
      approvalRate * 0.25 +      // 25% weight on approval rate
      editRate * 0.20 +          // 20% weight on edit rate (inverse)
      reliabilityRate * 0.20     // 20% weight on automatic reliability
    );
    
    // Apply penalties
    let penalizedScore = trustScore;
    
    // Rollback penalty: -10 points per rollback in last 20 actions
    const recentRollbacks = this.countRecentEvents(metrics.history, 'rollback', 20);
    penalizedScore -= recentRollbacks * 10;
    
    // Recent failure penalty: -5 points per failure in last 10 actions
    const recentFailures = this.countRecentEvents(metrics.history, 'auto-fail', 10);
    penalizedScore -= recentFailures * 5;
    
    // Minimum experience threshold: need 10+ actions for trust > 50
    if (metrics.totalActions < 10 && penalizedScore > 50) {
      penalizedScore = Math.min(penalizedScore, 50);
    }
    
    // Clamp to 0-100 range
    return Math.max(0, Math.min(100, penalizedScore));
  }
  
  async updateTrustMetrics(
    userId: string,
    domain: string,
    event: TrustEvent
  ): Promise<void> {
    const metrics = await this.storage.getMetrics(userId, domain);
    
    // Update counters
    metrics.totalActions++;
    
    switch (event.outcome) {
      case 'approved':
        metrics.successfulActions++;
        metrics.userApprovals++;
        break;
      case 'rejected':
        metrics.userRejections++;
        break;
      case 'edited':
        metrics.successfulActions++;
        metrics.userEdits++;
        break;
      case 'auto-success':
        metrics.successfulActions++;
        metrics.automaticSuccesses++;
        break;
      case 'auto-fail':
        metrics.automaticFailures++;
        break;
    }
    
    if (event.outcome === 'rollback') {
      metrics.rollbacks++;
    }
    
    // Add to history (keep last 100 events)
    metrics.history.push({
      timestamp: new Date().toISOString(),
      action: event.action,
      outcome: event.outcome,
      risk: event.risk
    });
    
    if (metrics.history.length > 100) {
      metrics.history = metrics.history.slice(-100);
    }
    
    // Recalculate scores
    metrics.scores = {
      successRate: (metrics.successfulActions / metrics.totalActions) * 100,
      approvalRate: (metrics.userApprovals / (metrics.userApprovals + metrics.userRejections)) * 100,
      editRate: (metrics.userEdits / metrics.totalActions) * 100,
      reliability: (metrics.automaticSuccesses / (metrics.automaticSuccesses + metrics.automaticFailures)) * 100,
      trustScore: await this.calculateTrustScore(userId, domain)
    };
    
    await this.storage.saveMetrics(userId, domain, metrics);
  }
  
  private countRecentEvents(
    history: TrustMetrics['history'],
    eventType: string,
    windowSize: number
  ): number {
    const recent = history.slice(-windowSize);
    return recent.filter(e => e.outcome === eventType).length;
  }
  
  async getTrustLevel(userId: string, domain: string): Promise<AutonomyLevel> {
    const trustScore = await this.calculateTrustScore(userId, domain);
    
    // Map trust score to autonomy level
    if (trustScore >= 85) return 'autonomous';
    if (trustScore >= 70) return 'trusted';
    if (trustScore >= 50) return 'supervised';
    if (trustScore >= 30) return 'assisted';
    return 'manual';
  }
}

type AutonomyLevel = 'manual' | 'assisted' | 'supervised' | 'trusted' | 'autonomous';

interface TrustEvent {
  action: string;
  outcome: 'approved' | 'rejected' | 'edited' | 'auto-success' | 'auto-fail' | 'rollback';
  risk: number;
}
```

### 2. Risk Analysis

```typescript
interface RiskAssessment {
  level: 'low' | 'medium' | 'high' | 'critical';
  score: number; // 0-100
  factors: Array<{
    factor: string;
    impact: number;
    description: string;
  }>;
  recommendation: 'auto-approve' | 'auto-with-review' | 'require-approval' | 'block';
}

class RiskAnalyzer {
  async assessAction(action: AgentAction, context: ActionContext): Promise<RiskAssessment> {
    const factors: RiskAssessment['factors'] = [];
    let totalScore = 0;
    
    // Factor 1: Scope of changes (0-30 points)
    const scopeScore = this.assessScope(action);
    factors.push({
      factor: 'scope',
      impact: scopeScore,
      description: `${action.filesAffected} files, ${action.linesChanged} lines`
    });
    totalScore += scopeScore;
    
    // Factor 2: Critical file impact (0-25 points)
    const criticalScore = this.assessCriticalFiles(action);
    factors.push({
      factor: 'critical-files',
      impact: criticalScore,
      description: this.describeCriticalFiles(action)
    });
    totalScore += criticalScore;
    
    // Factor 3: Testing coverage (0-20 points)
    const testScore = this.assessTestCoverage(action);
    factors.push({
      factor: 'test-coverage',
      impact: testScore,
      description: `${action.testCoverage}% coverage, ${action.testsWritten} new tests`
    });
    totalScore += testScore;
    
    // Factor 4: Historical failures (0-15 points)
    const historyScore = await this.assessHistoricalRisk(action, context);
    factors.push({
      factor: 'history',
      impact: historyScore,
      description: `Similar actions: ${historyScore > 10 ? 'frequent failures' : 'stable'}`
    });
    totalScore += historyScore;
    
    // Factor 5: Security implications (0-10 points)
    const securityScore = this.assessSecurityRisk(action);
    factors.push({
      factor: 'security',
      impact: securityScore,
      description: this.describeSecurityRisk(action)
    });
    totalScore += securityScore;
    
    // Determine risk level and recommendation
    let level: RiskAssessment['level'];
    let recommendation: RiskAssessment['recommendation'];
    
    if (totalScore >= 70) {
      level = 'critical';
      recommendation = 'block';
    } else if (totalScore >= 50) {
      level = 'high';
      recommendation = 'require-approval';
    } else if (totalScore >= 30) {
      level = 'medium';
      recommendation = 'auto-with-review';
    } else {
      level = 'low';
      recommendation = 'auto-approve';
    }
    
    return {
      level,
      score: totalScore,
      factors,
      recommendation
    };
  }
  
  private assessScope(action: AgentAction): number {
    // More files = higher risk
    const fileScore = Math.min(action.filesAffected * 2, 15);
    
    // More lines = higher risk
    const lineScore = Math.min(action.linesChanged / 50, 15);
    
    return fileScore + lineScore;
  }
  
  private assessCriticalFiles(action: AgentAction): number {
    const criticalPatterns = [
      /auth/i,
      /security/i,
      /payment/i,
      /database/i,
      /migration/i,
      /config/i,
      /\.env/,
      /package\.json/,
      /tsconfig\.json/,
      /docker/i,
      /kubernetes/i
    ];
    
    let score = 0;
    
    for (const file of action.files) {
      for (const pattern of criticalPatterns) {
        if (pattern.test(file)) {
          score += 5;
          break;
        }
      }
    }
    
    return Math.min(score, 25);
  }
  
  private assessTestCoverage(action: AgentAction): number {
    // No tests written for new code
    if (action.testsWritten === 0 && action.linesChanged > 20) {
      return 15;
    }
    
    // Low test coverage
    if (action.testCoverage < 60) {
      return 10;
    }
    
    // Moderate coverage
    if (action.testCoverage < 80) {
      return 5;
    }
    
    // Good coverage
    return 0;
  }
  
  private async assessHistoricalRisk(
    action: AgentAction,
    context: ActionContext
  ): Promise<number> {
    // Query similar actions from history
    const similarActions = await this.findSimilarActions(action, 20);
    
    if (similarActions.length === 0) {
      return 10; // Unknown territory
    }
    
    const failureRate = similarActions.filter(a => !a.success).length / similarActions.length;
    
    if (failureRate > 0.3) return 15; // High failure rate
    if (failureRate > 0.1) return 8;  // Some failures
    return 0; // Stable pattern
  }
  
  private assessSecurityRisk(action: AgentAction): number {
    let score = 0;
    
    // Check for security-sensitive operations
    const securityKeywords = [
      'password',
      'secret',
      'token',
      'key',
      'credential',
      'auth',
      'permission',
      'role',
      'access'
    ];
    
    for (const keyword of securityKeywords) {
      if (action.description.toLowerCase().includes(keyword)) {
        score += 3;
      }
    }
    
    // Check for external API calls
    if (action.description.match(/api|http|fetch|request/i)) {
      score += 2;
    }
    
    return Math.min(score, 10);
  }
  
  private describeCriticalFiles(action: AgentAction): string {
    const critical = action.files.filter(f =>
      /auth|security|payment|database|migration|config/i.test(f)
    );
    
    if (critical.length === 0) return 'No critical files';
    if (critical.length === 1) return `1 critical file: ${critical[0]}`;
    return `${critical.length} critical files`;
  }
  
  private describeSecurityRisk(action: AgentAction): string {
    if (action.description.match(/password|secret|token/i)) {
      return 'Handles sensitive credentials';
    }
    if (action.description.match(/auth|permission/i)) {
      return 'Affects authorization logic';
    }
    return 'No significant security concerns';
  }
  
  private async findSimilarActions(action: AgentAction, limit: number): Promise<any[]> {
    // Implementation to query historical similar actions
    return [];
  }
}
```

### 3. Autonomy Level Manager

```typescript
interface AutonomyRules {
  level: AutonomyLevel;
  rules: {
    lowRisk: {
      requireApproval: boolean;
      showNotification: boolean;
      allowRollback: boolean;
    };
    mediumRisk: {
      requireApproval: boolean;
      showNotification: boolean;
      allowRollback: boolean;
    };
    highRisk: {
      requireApproval: boolean;
      showNotification: boolean;
      allowRollback: boolean;
    };
    criticalRisk: {
      requireApproval: boolean;
      showNotification: boolean;
      allowRollback: boolean;
    };
  };
  limits: {
    maxFilesPerAction: number;
    maxLinesPerAction: number;
    requireTestsForNewCode: boolean;
    minTestCoverage: number;
  };
}

class AutonomyLevelManager {
  private readonly levelRules: Record<AutonomyLevel, AutonomyRules> = {
    'manual': {
      level: 'manual',
      rules: {
        lowRisk: { requireApproval: true, showNotification: true, allowRollback: true },
        mediumRisk: { requireApproval: true, showNotification: true, allowRollback: true },
        highRisk: { requireApproval: true, showNotification: true, allowRollback: true },
        criticalRisk: { requireApproval: true, showNotification: true, allowRollback: true }
      },
      limits: {
        maxFilesPerAction: 1,
        maxLinesPerAction: 50,
        requireTestsForNewCode: true,
        minTestCoverage: 80
      }
    },
    'assisted': {
      level: 'assisted',
      rules: {
        lowRisk: { requireApproval: true, showNotification: true, allowRollback: true },
        mediumRisk: { requireApproval: true, showNotification: true, allowRollback: true },
        highRisk: { requireApproval: true, showNotification: true, allowRollback: true },
        criticalRisk: { requireApproval: true, showNotification: true, allowRollback: true }
      },
      limits: {
        maxFilesPerAction: 3,
        maxLinesPerAction: 150,
        requireTestsForNewCode: true,
        minTestCoverage: 70
      }
    },
    'supervised': {
      level: 'supervised',
      rules: {
        lowRisk: { requireApproval: false, showNotification: true, allowRollback: true },
        mediumRisk: { requireApproval: true, showNotification: true, allowRollback: true },
        highRisk: { requireApproval: true, showNotification: true, allowRollback: true },
        criticalRisk: { requireApproval: true, showNotification: true, allowRollback: true }
      },
      limits: {
        maxFilesPerAction: 5,
        maxLinesPerAction: 300,
        requireTestsForNewCode: true,
        minTestCoverage: 60
      }
    },
    'trusted': {
      level: 'trusted',
      rules: {
        lowRisk: { requireApproval: false, showNotification: true, allowRollback: true },
        mediumRisk: { requireApproval: false, showNotification: true, allowRollback: true },
        highRisk: { requireApproval: true, showNotification: true, allowRollback: true },
        criticalRisk: { requireApproval: true, showNotification: true, allowRollback: true }
      },
      limits: {
        maxFilesPerAction: 10,
        maxLinesPerAction: 500,
        requireTestsForNewCode: false,
        minTestCoverage: 50
      }
    },
    'autonomous': {
      level: 'autonomous',
      rules: {
        lowRisk: { requireApproval: false, showNotification: false, allowRollback: true },
        mediumRisk: { requireApproval: false, showNotification: true, allowRollback: true },
        highRisk: { requireApproval: true, showNotification: true, allowRollback: true },
        criticalRisk: { requireApproval: true, showNotification: true, allowRollback: true }
      },
      limits: {
        maxFilesPerAction: 20,
        maxLinesPerAction: 1000,
        requireTestsForNewCode: false,
        minTestCoverage: 40
      }
    }
  };
  
  constructor(
    private trustEngine: TrustScoreEngine,
    private riskAnalyzer: RiskAnalyzer
  ) {}
  
  async shouldRequireApproval(
    userId: string,
    action: AgentAction,
    context: ActionContext
  ): Promise<ApprovalDecision> {
    // Get user's autonomy level for this domain
    const level = await this.trustEngine.getTrustLevel(userId, action.domain);
    const rules = this.levelRules[level];
    
    // Assess action risk
    const risk = await this.riskAnalyzer.assessAction(action, context);
    
    // Check limits
    const limitsExceeded = this.checkLimits(action, rules.limits);
    if (limitsExceeded.length > 0) {
      return {
        requireApproval: true,
        reason: 'limits-exceeded',
        details: limitsExceeded,
        level,
        risk
      };
    }
    
    // Apply risk-based rules
    let riskRules: AutonomyRules['rules']['lowRisk'];
    
    switch (risk.level) {
      case 'low':
        riskRules = rules.rules.lowRisk;
        break;
      case 'medium':
        riskRules = rules.rules.mediumRisk;
        break;
      case 'high':
        riskRules = rules.rules.highRisk;
        break;
      case 'critical':
        riskRules = rules.rules.criticalRisk;
        break;
    }
    
    return {
      requireApproval: riskRules.requireApproval,
      showNotification: riskRules.showNotification,
      allowRollback: riskRules.allowRollback,
      reason: riskRules.requireApproval ? 'risk-level' : 'auto-approved',
      level,
      risk
    };
  }
  
  private checkLimits(
    action: AgentAction,
    limits: AutonomyRules['limits']
  ): string[] {
    const violations: string[] = [];
    
    if (action.filesAffected > limits.maxFilesPerAction) {
      violations.push(`Too many files: ${action.filesAffected} > ${limits.maxFilesPerAction}`);
    }
    
    if (action.linesChanged > limits.maxLinesPerAction) {
      violations.push(`Too many lines: ${action.linesChanged} > ${limits.maxLinesPerAction}`);
    }
    
    if (limits.requireTestsForNewCode && action.testsWritten === 0 && action.linesChanged > 20) {
      violations.push('Tests required for new code');
    }
    
    if (action.testCoverage < limits.minTestCoverage) {
      violations.push(`Test coverage too low: ${action.testCoverage}% < ${limits.minTestCoverage}%`);
    }
    
    return violations;
  }
  
  async adjustLevelAfterFailure(userId: string, domain: string): Promise<void> {
    // Automatic regression after failure
    const currentLevel = await this.trustEngine.getTrustLevel(userId, domain);
    
    // Drop one level on failure
    const levels: AutonomyLevel[] = ['manual', 'assisted', 'supervised', 'trusted', 'autonomous'];
    const currentIndex = levels.indexOf(currentLevel);
    
    if (currentIndex > 0) {
      // Force recalculation by updating trust metrics
      await this.trustEngine.updateTrustMetrics(userId, domain, {
        action: 'level-adjustment',
        outcome: 'auto-fail',
        risk: 50
      });
      
      console.log(`⚠️  Autonomy level reduced: ${currentLevel} → ${levels[currentIndex - 1]}`);
    }
  }
}

interface ApprovalDecision {
  requireApproval: boolean;
  showNotification?: boolean;
  allowRollback?: boolean;
  reason: string;
  details?: string[];
  level: AutonomyLevel;
  risk: RiskAssessment;
}

interface AgentAction {
  domain: string;
  description: string;
  filesAffected: number;
  linesChanged: number;
  files: string[];
  testsWritten: number;
  testCoverage: number;
}

interface ActionContext {
  userId: string;
  conversationId: string;
  taskId: string;
}
```

### 4. UI Integration

```typescript
class AutonomyStatusUI {
  async showAutonomyLevel(userId: string, domain: string): Promise<void> {
    const trustEngine = new TrustScoreEngine(storage);
    const metrics = await trustEngine.calculateTrustScore(userId, domain);
    const level = await trustEngine.getTrustLevel(userId, domain);
    
    const ui = `
╔════════════════════════════════════════════════════════════╗
║           Progressive Autonomy Status                       ║
╠════════════════════════════════════════════════════════════╣
║ Domain: ${domain.padEnd(48)} ║
║ Level:  ${this.getLevelBadge(level).padEnd(48)} ║
║ Trust:  ${this.getTrustBar(metrics).padEnd(48)} ║
╠════════════════════════════════════════════════════════════╣
║ What this means:                                           ║
║ ${this.getLevelDescription(level).padEnd(58)} ║
╠════════════════════════════════════════════════════════════╣
║ To increase autonomy:                                      ║
║ ${this.getImprovementTips(level, metrics).join('\n║ ').padEnd(58)} ║
╚════════════════════════════════════════════════════════════╝
    `;
    
    console.log(ui);
  }
  
  private getLevelBadge(level: AutonomyLevel): string {
    const badges = {
      'manual': '⚪ Manual (Level 1/5)',
      'assisted': '🔵 Assisted (Level 2/5)',
      'supervised': '🟡 Supervised (Level 3/5)',
      'trusted': '🟢 Trusted (Level 4/5)',
      'autonomous': '⭐ Autonomous (Level 5/5)'
    };
    return badges[level];
  }
  
  private getTrustBar(score: number): string {
    const filled = Math.floor(score / 5);
    const empty = 20 - filled;
    return `[${'█'.repeat(filled)}${'░'.repeat(empty)}] ${score.toFixed(0)}%`;
  }
  
  private getLevelDescription(level: AutonomyLevel): string {
    const descriptions = {
      'manual': 'All actions require your approval',
      'assisted': 'Simple actions run automatically, most need approval',
      'supervised': 'Low-risk actions run automatically',
      'trusted': 'Medium-risk actions run automatically',
      'autonomous': 'Only high-risk actions need approval'
    };
    return descriptions[level];
  }
  
  private getImprovementTips(level: AutonomyLevel, score: number): string[] {
    if (score >= 85) {
      return ['✓ You have maximum autonomy!'];
    }
    
    return [
      '• Approve more agent suggestions',
      '• Avoid manual edits to agent code',
      '• Let agents handle routine tasks',
      `• ${10 - Math.floor(score / 10)} more successful actions needed`
    ];
  }
}
```

## Implementation Phases

### Phase 1: Trust Engine (Week 1)
- [ ] Build TrustScoreEngine class
- [ ] Implement metrics storage
- [ ] Create scoring algorithm
- [ ] Test with synthetic data

### Phase 2: Risk Analysis (Week 2)
- [ ] Implement RiskAnalyzer
- [ ] Define risk factors
- [ ] Build assessment logic
- [ ] Validate with real actions

### Phase 3: Autonomy Rules (Week 3)
- [ ] Create AutonomyLevelManager
- [ ] Define level rules
- [ ] Implement approval gates
- [ ] Add limit checking

### Phase 4: Integration (Week 4)
- [ ] Connect to agent system
- [ ] Add trust metric tracking
- [ ] Build UI components
- [ ] End-to-end testing

### Phase 5: Adaptation (Week 5)
- [ ] Implement auto-regression on failure
- [ ] Add feedback loops
- [ ] Tune scoring weights
- [ ] User acceptance testing

## Success Metrics

### Trust Building
- Users reaching "trusted" level: > 60% within 2 weeks
- Average time to "autonomous": < 4 weeks
- Trust score accuracy: > 85% correlation with user satisfaction

### Efficiency
- Approval reduction at "trusted" level: > 60%
- Approval reduction at "autonomous" level: > 80%
- False positive rate (incorrect auto-approvals): < 5%

### Safety
- Auto-regression triggered per failure: 100%
- Critical action blocking: 100%
- Rollback availability: 100% for all auto-approved actions

## Documentation
- Autonomy level progression guide
- Trust score calculation reference
- Risk assessment criteria
- User calibration tutorial

## Next Steps
1. Define initial trust score weights
2. Collect baseline user approval patterns
3. Begin Phase 1 implementation
4. Create user onboarding flow
