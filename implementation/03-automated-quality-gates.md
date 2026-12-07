# Automated Quality Gates & Evaluation Framework Implementation Plan

## Overview
Implement automated evaluation framework that scores every code change on security, quality, performance, and style - enabling risk-based merge gates and reducing human review burden. This is part of a **layer on top of existing git optimized for the agentic era**, where AI agents (via VS Code Copilot / Claude Code Extension only) can make changes with automated quality guardrails and full git-native audit trails.

**Constraint**: LLM source is VS Code Copilot only or Claude Code Extension — no external API calls allowed. All evaluation, scoring, and gating logic must run locally or through the local LLM integration.

## Business Value
- Automatic merge for low-risk agent-made changes (save reviewer time)
- Catch security vulnerabilities before production
- Maintain consistent code quality across agent and human contributions
- Reduce bugs reaching production by 50%+
- Enable trust-building for autonomous agents through transparent quality gates
- Full git-native audit trail of every agent decision and quality evaluation

## Architecture

```
Agentic Quality Gate Layer (on top of git):
┌─────────────────────────────────────────────────────────────────┐
│                    User Prompt (Copilot / Claude)              │
└──────────────────┬──────────────────────────────────────────────┘
                   │
        ┌────────▼────────┐
        │ Agent Orchestrator│
        │ (LLM-driven)     │
        └────────┬────────┘
                 │ generates code changes
        ┌────────▼────────┐
        │   Git Layer     │
        │ (Working Tree)  │
        └────────┬────────┘
                 │
        ┌────────▼────────┺─────────────────────┐
│ Quality Gate Orchestrator │ Git-Native │
│ (Security, Quality,      │ Audit Trail│
│ Performance, Style, Slop) │ (.agent/)    │
└────────┬──────────────────┘                │
         │ scores every change            │
┌────────▼─────────────────┐                │
│   Risk Scoring &         │                │
│   Merge Decision Engine │                │
└────────┬─────────────────┘                │
         │                                   │
    ┌────┴────┐                        ┌────┴────┐
    ▼         ▼                        ▼         ▼
Auto-Merge   Human Review           Audit Trail   Git Rollback
(if thresholds met)   (flagged)      (.agent/)       (git revert/reset)
```

## Technical Specification

### 1. Git-Optimized Layer for Agentic Era

A thin layer on top of existing git that intercepts agent-driven changes and applies quality gates before commits are finalized.

```
Git Layer Structure (.agent/):
├── quality-gates/
│   ├── last-evaluation.json   # Last quality gate result
│   ├── pending-changes.json   # Changes awaiting gate evaluation
│   └── thresholds.yaml        # Per-repo merge thresholds
├── trails/
│   └── agent-decisions.jsonl  # Append-only audit trail
└── hooks/
    ├── pre-commit.quality     # Runs quality gates before commit
    └── post-commit.trace      # Logs commit to agent trail
```

#### Git Layer Interfaces

```typescript
// .agent/git-layer.ts

interface GitLayerConfig {
  repoPath: string;
  qualityGateThresholds: QualityThresholds;
  autoCommitEnabled: boolean;
  requireApprovalFor: 'critical' | 'high' | 'medium' | 'all';
}

interface QualityThresholds {
  security: { min: number; weight: number };
  quality: { min: number; weight: number };
  performance: { min: number; weight: number };
  style: { min: number; weight: number };
  slop: { min: number; weight: number };
  overallMin: number;
}

class AgenticGitLayer {
  private gitService: GitService;
  private qualityOrchestrator: QualityGateOrchestrator;
  private trailManager: AgentTrailManager;
  private config: GitLayerConfig;

  /**
   * Intercepts an agent-proposed change and runs quality gates.
   * Returns decision: auto-merge, block, or request-review.
   */
  async evaluateAgentChange(
    change: AgentCodeChange,
    llmContext: LLMContext  // Copilot / Claude extension context
  ): Promise<GateDecision> {
    // 1. Stage changes in working tree (not committed yet)
    await this.gitService.stage(change.files);

    // 2. Run all quality gate evaluators in parallel
    const evaluation = await this.qualityOrchestrator.evaluate(change);

    // 3. Log evaluation to agent trail (git-native audit)
    await this.trailManager.logEvaluation(change, evaluation);

    // 4. Persist pending evaluation result
    await this.savePendingEvaluation(evaluation);

    // 5. Make merge decision
    const decision = this.makeMergeDecision(evaluation);

    return decision;
  }

  /**
   * Commit the change if quality gates passed, or rollback if blocked.
   */
  async commitOrRollback(decision: GateDecision): Promise<void> {
    if (decision.action === 'auto-merge') {
      await this.gitService.commit(decision.message);
      await this.trailManager.logCommit(decision.commitHash);
    } else if (decision.action === 'block') {
      await this.gitService.unstageAll();
      await this.trailManager.logBlock(decision.reason);
    }
  }

  private makeMergeDecision(evaluation: EvaluationResult): GateDecision {
    const allThresholdsMet = Object.entries(evaluation.scores).every(
      ([category, score]) => {
        const threshold = this.config.qualityGateThresholds[category];
        return score.value >= threshold.min;
      }
    );

    const overallPasses = evaluation.overallScore >= this.config.qualityGateThresholds.overallMin;

    if (allThresholdsMet && overallPasses && !evaluation.requiresHumanReview) {
      return { action: 'auto-merge', ... };
    }

    if (evaluation.requiresHumanReview || evaluation.overallScore < 70) {
      return { action: 'request-review', ... };
    }

    return { action: 'block', ... };
  }
}
```

### 2. Evaluation Framework

```typescript
interface EvaluationResult {
  overallScore: number;           // 0-100
  canMerge: boolean;
  requiresHumanReview: boolean;
  scores: {
    security: Score;
    quality: Score;
    performance: Score;
    style: Score;
    slop: Score;
  };
  findings: Finding[];
  recommendations: string[];
  evaluatedAt: string;
  evaluatedBy: 'copilot' | 'claude' | 'local';
}

interface Score {
  value: number;     // 0-100
  weight: number;    // Importance weight
  passed: boolean;
  details: string;
}

interface Finding {
  severity: 'critical' | 'high' | 'medium' | 'low' | 'info';
  category: string;
  message: string;
  file: string;
  line?: number;
  suggestion?: string;
  autoFixable: boolean;
}

interface AgentCodeChange {
  files: Array<{
    path: string;
    content: string;
    operation: 'create' | 'modify' | 'delete';
    diff?: string;
  }>;
  prompt: string;           // Original user prompt to Copilot/Claude
  agentId: string;          // Which LLM agent made the change
  timestamp: string;
}
```

#### QualityGateOrchestrator

```typescript
class QualityGateOrchestrator {
  private evaluators: Map<string, Evaluator>;
  private thresholds: QualityThresholds;

  constructor(config: GitLayerConfig) {
    this.evaluators = new Map([
      ['security', new SecurityEvaluator()],
      ['quality', new QualityEvaluator()],
      ['performance', new PerformanceEvaluator()],
      ['style', new StyleEvaluator()],
      ['slop', new SlopEvaluator()]
    ]);

    this.thresholds = config.qualityGateThresholds;
  }

  async evaluate(change: AgentCodeChange): Promise<EvaluationResult> {
    // Run all evaluators in parallel
    const evaluations = await Promise.all(
      Array.from(this.evaluators.entries()).map(async ([name, evaluator]) => {
        const startTime = Date.now();
        try {
          const score = await evaluator.evaluate(change);
          return { name, score, duration: Date.now() - startTime };
        } catch (error) {
          return {
            name,
            score: { value: 0, passed: false, details: error.message },
            duration: Date.now() - startTime
          };
        }
      })
    );

    const scores: Record<string, Score> = {};
    const findings: Finding[] = [];
    let weightedSum = 0;
    let totalWeight = 0;

    for (const { name, score } of evaluations) {
      scores[name] = score;
      findings.push(...(score.findings || []));

      const threshold = this.thresholds[name];
      weightedSum += score.value * threshold.weight;
      totalWeight += threshold.weight;
    }

    const overallScore = totalWeight > 0 ? weightedSum / totalWeight : 0;

    const canMerge = this.canAutoMerge(scores, overallScore);
    const requiresHumanReview = this.requiresHumanReview(scores, findings);

    return {
      overallScore,
      canMerge,
      requiresHumanReview,
      scores,
      findings: this.prioritizeFindings(findings),
      recommendations: this.generateRecommendations(scores, findings),
      evaluatedAt: new Date().toISOString(),
      evaluatedBy: this.detectLLMSource()
    };
  }

  private detectLLMSource(): 'copilot' | 'claude' | 'local' {
    // Detect whether the change came from VS Code Copilot or Claude Code Extension
    // No external API - only local LLM integration
    return 'copilot'; // Default; detected from extension context
  }

  private canAutoMerge(scores: Record<string, Score>, overallScore: number): boolean {
    for (const [category, threshold] of Object.entries(this.thresholds)) {
      if (scores[category].value < threshold.min) return false;
    }
    return overallScore >= this.thresholds.overallMin;
  }

  private requiresHumanReview(scores: Record<string, Score>, findings: Finding[]): boolean {
    if (scores.security.value < 70) return true;
    if (findings.some(f => f.severity === 'critical')) return true;
    if (findings.some(f => f.category === 'breaking_change')) return true;
    if (findings.some(f => f.autoFixable === false && f.severity === 'high')) return true;
    return false;
  }

  private prioritizeFindings(findings: Finding[]): Finding[] {
    const severityOrder = { critical: 0, high: 1, medium: 2, low: 3, info: 4 };
    return findings.sort((a, b) => severityOrder[a.severity] - severityOrder[b.severity]);
  }

  private generateRecommendations(scores: Record<string, Score>, findings: Finding[]): string[] {
    const recommendations: string[] = [];
    if (scores.security.value < 90) recommendations.push('Review security findings before merge');
    if (scores.quality.value < 80) recommendations.push('Address code quality issues');
    if (scores.slop.value < 95) recommendations.push('Remove commented-out code and debug statements');
    return recommendations;
  }
}
```

### 3. Security Evaluator (Local, No External API)

Uses local scanners only — no Snyk, no external CVE lookups. Relies on built-in VS Code security tooling and local pattern scanning.

```python
# quality_gates/security_evaluator.py
from typing import List, Dict
import subprocess
import json
import re
import os

class SecurityEvaluator:
    """
    Local security checks: OWASP patterns, dependency scanning, secrets detection.
    No external API calls - all scanning is local.
    """

    def __init__(self):
        self.scanners = [
            BanditScanner(),      # Python security (local)
            ESLintSecurity(),     # JavaScript/TypeScript security (local)
            SecretScanner(),      # Local secrets detection (API keys, tokens)
            DependencyScanner(),  # Local package.json/requirements.txt audit
            SemgrepScanner()      # Local custom security rules
        ]

    async def evaluate(self, code_change) -> Score:
        findings = []

        # Run all local security scanners
        for scanner in self.scanners:
            scanner_findings = await scanner.scan(code_change)
            findings.extend(scanner_findings)

        # Calculate severity-weighted score (0-100)
        score = self._calculate_security_score(findings)

        return Score(
            value=score,
            weight=0.3,
            passed=score >= 90,
            details=self._format_security_summary(findings),
            findings=findings
        )

    def _calculate_security_score(self, findings: List[Finding]) -> int:
        penalty = {
            'critical': 25,
            'high': 15,
            'medium': 8,
            'low': 3,
            'info': 1
        }
        total_penalty = sum(penalty.get(f.severity, 1) for f in findings)
        return max(0, 100 - total_penalty)

class SecretScanner:
    """Local secrets detection - scans for API keys, tokens, passwords in code."""

    SECRET_PATTERNS = [
        (r'api[_-]?key\s*=\s*["\'][^"\']{8,}', 'API key hardcoded'),
        (r'secret\s*=\s*["\'][^"\']{8,}', 'Secret hardcoded'),
        (r'password\s*=\s*["\'][^"\']{4,}', 'Password hardcoded'),
        (r'token\s*=\s*["\'][^"\']{10,}', 'Token hardcoded'),
        (r'sk-[a-zA-Z0-9]{20,}', 'Possible LLM API key'),
        (r'ghp_[a-zA-Z0-9]{36}', 'GitHub personal access token'),
    ]

    async def scan(self, code_change) -> List[Finding]:
        findings = []
        for file_change in code_change.files:
            content = file_change.content
            for pattern, description in self.SECRET_PATTERNS:
                for match in re.finditer(pattern, content, re.IGNORECASE):
                    findings.append(Finding(
                        severity='critical',
                        category='secret_exposure',
                        message=description,
                        file=file_change.path,
                        line=self._get_line_number(content, match.start()),
                        suggestion='Move secrets to environment variables',
                        autoFixable=False
                    ))
        return findings
```

### 4. Quality, Performance, Style, and Slop Evaluators

Each evaluator runs locally using language-native tooling (ESLint, TypeScript compiler, Prettier, etc.) with no external API dependencies.

| Evaluator | Local Tools Used | Checks |
|-----------|-----------------|--------|
| **Security** | Bandit, ESLint security plugin, SecretScanner, Semgrep | OWASP, secrets, hardcoded credentials |
| **Quality** | TypeScript compiler, ESLint, complexity metrics | Type errors, complexity, duplication |
| **Performance** | Local benchmarking, bundle size analysis | Regression detection, bundle bloat |
| **Style** | Prettier, ESLint style rules | Formatting, naming conventions |
| **Slop** | Custom patterns | Commented code, console.log, TODO markers, dead code |

### 5. Integration with Copilot / Claude Code Extension

The quality gate layer integrates with the LLM extension through VS Code's extension host. No external API — the LLM runs locally through the extension.

```
Integration Flow:
1. User prompts Copilot / Claude Code: "Implement feature X"
2. LLM generates code changes in working tree
3. AgenticGitLayer intercepts pre-commit
4. QualityGateOrchestrator runs all local evaluators
5. Result sent to UI (Activity Panel) in real time
6. Decision: auto-merge, block, or request-review
7. All decisions logged to .agent/trails/agent-decisions.jsonl (git-native)
```

### 6. Audit Trail (Git-Native)

All quality gate evaluations and agent decisions are stored in git-native format:

```jsonl
// .agent/trails/agent-decisions.jsonl
{"id": "trail-001", "timestamp": "2026-12-07T10:00:00Z", "agent": "copilot", "action": "code_change", "evaluation": {"overallScore": 88, "canMerge": true}, "filesChanged": 3, "linesAdded": 45}
{"id": "trail-002", "timestamp": "2026-12-07T10:05:00Z", "agent": "copilot", "action": "blocked", "evaluation": {"overallScore": 45, "canMerge": false, "reason": "critical security finding"}, "filesChanged": 1}
```

Rollback is native git: `git revert <commit-hash>` or `git reset --hard HEAD~1`.

## Implementation Steps (for coding agent)

1. **Create `.agent/` directory structure** with `quality-gates/`, `trails/`, `hooks/`
2. **Implement `AgenticGitLayer` class** — intercepts agent changes, runs quality gates, commits or rolls back
3. **Implement `QualityGateOrchestrator`** — coordinates all 5 evaluators
4. **Implement local evaluators** — Security, Quality, Performance, Style, Slop (no external API)
5. **Implement `AgentTrailManager`** — append-only audit trail in `.agent/trails/`
6. **Implement git hooks** — `pre-commit.quality` runs gates before commit
7. **Wire to VS Code extension** — connect to Copilot / Claude Code extension context
8. **Connect to Activity Panel UI** — real-time evaluation results streamed to dashboard

## Dependencies (Local Only)

- TypeScript compiler (`tsc`) — type checking
- ESLint + security plugins — code quality and security
- Prettier — formatting
- Bandit (Python) — Python security
- Semgrep — custom security rules
- VS Code Extension API — Copilot / Claude Code integration
- Native git — version control and audit trail

**No external APIs, no cloud services, no paid LLM tokens.** Everything runs through VS Code Copilot or Claude Code Extension locally.

### 2. Security Evaluator

```python
from typing import List, Dict
import subprocess
import json

class SecurityEvaluator:
    """
    OWASP Top 10 checks, dependency scanning, secrets detection
    """
    
    def __init__(self):
        self.scanners = [
            BanditScanner(),      # Python security
            ESLintSecurity(),     # JavaScript security
            SnykScanner(),        # Dependency vulnerabilities
            TruffleHog(),         # Secrets detection
            SemgrepScanner()      # Custom security rules
        ]
    
    async def evaluate(self, code_change: CodeChange) -> Score:
        findings = []
        
        # Run all security scanners
        for scanner in self.scanners:
            scanner_findings = await scanner.scan(code_change)
            findings.extend(scanner_findings)
        
        # Calculate severity-weighted score
        score = self.calculate_security_score(findings)
        
        return Score(
            value=score,
            weight=0.3,
            passed=score >= 90,
            details=self.format_security_summary(findings),
            findings=findings
        )
    
    def calculate_security_score(self, findings: List[Finding]) -> int:
        """
        Security score based on finding severity:
        - Critical: -20 points each
        - High: -10 points each
        - Medium: -5 points each
        - Low: -2 points each
        """
        base_score = 100
        
        severity_penalties = {
            'critical': 20,
            'high': 10,
            'medium': 5,
            'low': 2
        }
        
        for finding in findings:
            penalty = severity_penalties.get(finding.severity, 0)
            base_score -= penalty
        
        return max(0, base_score)
    
    def format_security_summary(self, findings: List[Finding]) -> str:
        counts = {
            'critical': len([f for f in findings if f.severity == 'critical']),
            'high': len([f for f in findings if f.severity == 'high']),
            'medium': len([f for f in findings if f.severity == 'medium']),
            'low': len([f for f in findings if f.severity == 'low'])
        }
        
        return f"Security scan: {counts['critical']} critical, {counts['high']} high, " \
               f"{counts['medium']} medium, {counts['low']} low severity issues"

class SnykScanner:
    """
    Dependency vulnerability scanning with Snyk
    """
    
    async def scan(self, code_change: CodeChange) -> List[Finding]:
        findings = []
        
        # Run Snyk test on package files
        for file in code_change.files:
            if file.path in ['package.json', 'requirements.txt', 'Gemfile', 'pom.xml']:
                result = subprocess.run(
                    ['snyk', 'test', '--json', file.path],
                    capture_output=True,
                    text=True
                )
                
                if result.returncode != 0:
                    vulns = json.loads(result.stdout)
                    
                    for vuln in vulns.get('vulnerabilities', []):
                        findings.append(Finding(
                            severity=self.map_severity(vuln['severity']),
                            category='dependency_vulnerability',
                            message=f"{vuln['packageName']}: {vuln['title']}",
                            file=file.path,
                            suggestion=f"Upgrade to {vuln['fixedIn']}" if vuln.get('fixedIn') else None,
                            autoFixable=bool(vuln.get('fixedIn'))
                        ))
        
        return findings

class TruffleHog:
    """
    Secrets detection in code
    """
    
    async def scan(self, code_change: CodeChange) -> List[Finding]:
        findings = []
        
        # Scan for secrets using truffleHog
        result = subprocess.run(
            ['trufflehog', 'git', 'file://.' , '--json'],
            capture_output=True,
            text=True
        )
        
        for line in result.stdout.splitlines():
            if line.strip():
                secret = json.loads(line)
                
                # Check if secret is in changed files
                if secret['file'] in [f.path for f in code_change.files]:
                    findings.append(Finding(
                        severity='critical',
                        category='secret_detected',
                        message=f"Potential secret detected: {secret['reason']}",
                        file=secret['file'],
                        line=secret.get('line'),
                        suggestion="Remove secret and use environment variables",
                        autoFixable=False
                    ))
        
        return findings
```

### 3. Code Quality Evaluator

```typescript
class QualityEvaluator {
  async evaluate(codeChange: CodeChange): Promise<Score> {
    const metrics = await Promise.all([
      this.analyzeComplexity(codeChange),
      this.checkDuplication(codeChange),
      this.measureCoverage(codeChange),
      this.checkDocumentation(codeChange)
    ]);
    
    const [complexity, duplication, coverage, documentation] = metrics;
    
    // Weighted average
    const qualityScore = (
      complexity.score * 0.3 +
      duplication.score * 0.2 +
      coverage.score * 0.4 +
      documentation.score * 0.1
    );
    
    const findings = [
      ...complexity.findings,
      ...duplication.findings,
      ...coverage.findings,
      ...documentation.findings
    ];
    
    return {
      value: qualityScore,
      weight: 0.25,
      passed: qualityScore >= 80,
      details: `Quality: complexity=${complexity.score}, duplication=${duplication.score}, coverage=${coverage.score}`,
      findings
    };
  }
  
  private async analyzeComplexity(codeChange: CodeChange): Promise<Metric> {
    // Run complexity analysis (cyclomatic complexity)
    const findings: Finding[] = [];
    let totalComplexity = 0;
    let fileCount = 0;
    
    for (const file of codeChange.files) {
      if (!this.isCodeFile(file.path)) continue;
      
      const result = await this.runComplexityTool(file);
      
      for (const func of result.functions) {
        if (func.complexity > 10) {
          findings.push({
            severity: func.complexity > 20 ? 'high' : 'medium',
            category: 'complexity',
            message: `Function '${func.name}' has high complexity (${func.complexity})`,
            file: file.path,
            line: func.line,
            suggestion: 'Consider refactoring into smaller functions',
            autoFixable: false
          });
        }
        
        totalComplexity += func.complexity;
      }
      
      fileCount++;
    }
    
    const avgComplexity = fileCount > 0 ? totalComplexity / fileCount : 0;
    
    // Score: 100 for avg complexity < 5, linearly decreasing to 0 at complexity 20
    const score = Math.max(0, 100 - (avgComplexity - 5) * 6.67);
    
    return { score, findings };
  }
  
  private async checkDuplication(codeChange: CodeChange): Promise<Metric> {
    // Run duplicate code detection
    const result = await this.runJSCPD(codeChange.files.map(f => f.path));
    
    const findings: Finding[] = result.duplicates.map(dup => ({
      severity: dup.linesCount > 50 ? 'high' : 'medium',
      category: 'duplication',
      message: `${dup.linesCount} duplicate lines found`,
      file: dup.firstFile.name,
      line: dup.firstFile.start,
      suggestion: 'Extract to shared function/module',
      autoFixable: false
    }));
    
    // Score based on duplication percentage
    const duplicationPercent = result.statistics.total.percentage;
    const score = Math.max(0, 100 - duplicationPercent * 5);
    
    return { score, findings };
  }
  
  private async measureCoverage(codeChange: CodeChange): Promise<Metric> {
    // Run test coverage on changed files
    const coverage = await this.runCoverageReport(codeChange);
    
    const findings: Finding[] = [];
    
    for (const file of coverage.files) {
      if (file.coverage < 80) {
        findings.push({
          severity: file.coverage < 50 ? 'high' : 'medium',
          category: 'test_coverage',
          message: `Low test coverage (${file.coverage}%)`,
          file: file.path,
          suggestion: 'Add unit tests for uncovered code paths',
          autoFixable: false
        });
      }
    }
    
    return {
      score: coverage.overall,
      findings
    };
  }
}
```

### 4. Performance Evaluator

```python
class PerformanceEvaluator:
    """
    Detect performance regressions through benchmarking
    """
    
    async def evaluate(self, code_change: CodeChange) -> Score:
        findings = []
        
        # Run performance benchmarks
        baseline = await self.get_baseline_metrics(code_change.project_id)
        current = await self.run_benchmarks(code_change)
        
        # Compare metrics
        for metric_name, current_value in current.items():
            if metric_name not in baseline:
                continue
            
            baseline_value = baseline[metric_name]
            regression_pct = ((current_value - baseline_value) / baseline_value) * 100
            
            if regression_pct > 10:
                findings.append(Finding(
                    severity='high' if regression_pct > 20 else 'medium',
                    category='performance_regression',
                    message=f"{metric_name} regressed by {regression_pct:.1f}%",
                    suggestion="Profile and optimize the changed code",
                    autoFixable=False
                ))
            elif regression_pct < -5:
                findings.append(Finding(
                    severity='info',
                    category='performance_improvement',
                    message=f"{metric_name} improved by {abs(regression_pct):.1f}%",
                    autoFixable=False
                ))
        
        # Calculate score
        worst_regression = max([0] + [
            ((current[k] - baseline[k]) / baseline[k]) * 100
            for k in current.keys() if k in baseline
        ])
        
        score = max(0, 100 - worst_regression)
        
        return Score(
            value=score,
            weight=0.2,
            passed=score >= 85,
            details=f"Performance: worst regression = {worst_regression:.1f}%",
            findings=findings
        )
    
    async def run_benchmarks(self, code_change: CodeChange) -> Dict[str, float]:
        """
        Run relevant performance benchmarks
        """
        benchmarks = {
            'response_time_p50': 0,
            'response_time_p95': 0,
            'response_time_p99': 0,
            'throughput': 0,
            'memory_usage': 0,
            'cpu_usage': 0
        }
        
        # Identify performance-critical code paths
        critical_paths = self.identify_critical_paths(code_change)
        
        for path in critical_paths:
            # Run load tests
            results = await self.run_load_test(path)
            
            benchmarks['response_time_p50'] = max(
                benchmarks['response_time_p50'],
                results['p50']
            )
            benchmarks['response_time_p95'] = max(
                benchmarks['response_time_p95'],
                results['p95']
            )
            benchmarks['throughput'] = min(
                benchmarks['throughput'] or float('inf'),
                results['rps']
            )
        
        return benchmarks
```

### 5. "Slop" Detector

```typescript
class SlopEvaluator {
  /**
   * Detect low-quality code artifacts:
   * - Commented-out code
   * - Debug statements (console.log, print, etc.)
   * - TODO comments in production
   * - Inconsistent formatting
   * - Dead code
   */
  
  async evaluate(codeChange: CodeChange): Promise<Score> {
    const findings: Finding[] = [];
    
    for (const file of codeChange.files) {
      const content = file.content;
      const lines = content.split('\n');
      
      lines.forEach((line, idx) => {
        // Commented-out code
        if (this.isCommentedCode(line)) {
          findings.push({
            severity: 'low',
            category: 'slop',
            message: 'Commented-out code detected',
            file: file.path,
            line: idx + 1,
            suggestion: 'Remove commented code (use git history instead)',
            autoFixable: true
          });
        }
        
        // Debug statements
        if (this.isDebugStatement(line)) {
          findings.push({
            severity: 'medium',
            category: 'slop',
            message: 'Debug statement detected',
            file: file.path,
            line: idx + 1,
            suggestion: 'Remove or replace with proper logging',
            autoFixable: true
          });
        }
        
        // TODO in production
        if (line.includes('TODO') && !file.path.includes('test')) {
          findings.push({
            severity: 'low',
            category: 'slop',
            message: 'TODO comment in production code',
            file: file.path,
            line: idx + 1,
            suggestion: 'Create issue and remove TODO, or complete the work',
            autoFixable: false
          });
        }
      });
      
      // Check formatting consistency
      const formatIssues = await this.checkFormatting(file);
      findings.push(...formatIssues);
    }
    
    // Score: penalize each slop finding
    const score = Math.max(0, 100 - findings.length * 2);
    
    return {
      value: score,
      weight: 0.1,
      passed: score >= 95,
      details: `Slop check: ${findings.length} issues found`,
      findings
    };
  }
  
  private isCommentedCode(line: string): boolean {
    const trimmed = line.trim();
    
    // Simple heuristic: line starts with comment and contains code-like syntax
    if (trimmed.startsWith('//') || trimmed.startsWith('#')) {
      const withoutComment = trimmed.replace(/^(\/\/|#)\s*/, '');
      return /[{}();=]/.test(withoutComment);
    }
    
    return false;
  }
  
  private isDebugStatement(line: string): boolean {
    const debugPatterns = [
      /console\.(log|debug|info|warn|error)/,
      /print\s*\(/,
      /debugger;/,
      /System\.out\.println/,
      /fmt\.Println/
    ];
    
    return debugPatterns.some(pattern => pattern.test(line));
  }
}
```

### 6. Merge Decision Engine

```typescript
class MergeDecisionEngine {
  decideMergeAction(evaluation: EvaluationResult): MergeDecision {
    // Critical failures: Block merge
    if (evaluation.scores.security.value < 70) {
      return {
        action: 'block',
        reason: 'Security score below minimum threshold',
        requiresApproval: true,
        escalateTo: 'senior_developer'
      };
    }
    
    // High-risk changes: Require approval
    if (evaluation.requiresHumanReview) {
      return {
        action: 'request_approval',
        reason: 'High-risk changes detected',
        requiresApproval: true,
        escalateTo: 'team_lead',
        approvalContext: this.buildApprovalContext(evaluation)
      };
    }
    
    // Low-risk, high-quality: Auto-merge
    if (evaluation.canMerge && evaluation.overallScore >= 90) {
      return {
        action: 'auto_merge',
        reason: 'All quality gates passed',
        requiresApproval: false
      };
    }
    
    // Medium quality: Request review
    return {
      action: 'request_review',
      reason: 'Some quality concerns detected',
      requiresApproval: true,
      escalateTo: 'peer_reviewer',
      approvalContext: this.buildApprovalContext(evaluation)
    };
  }
  
  private buildApprovalContext(evaluation: EvaluationResult): ApprovalContext {
    return {
      overallScore: evaluation.overallScore,
      criticalFindings: evaluation.findings.filter(f => f.severity === 'critical'),
      securityScore: evaluation.scores.security.value,
      testCoverage: this.extractCoverage(evaluation),
      recommendations: evaluation.recommendations,
      estimatedReviewTime: this.estimateReviewTime(evaluation)
    };
  }
}
```

## Implementation Phases

### Phase 1: Security & Quality (Weeks 1-4)
- [ ] Integrate Snyk for dependency scanning
- [ ] Set up Bandit/ESLint security rules
- [ ] Implement TruffleHog secrets detection
- [ ] Build complexity analyzer
- [ ] Add test coverage measurement

### Phase 2: Performance & Style (Weeks 5-6)
- [ ] Implement performance benchmarking
- [ ] Add regression detection
- [ ] Integrate code formatters
- [ ] Build slop detector

### Phase 3: Orchestration (Weeks 7-8)
- [ ] Build QualityGateOrchestrator
- [ ] Implement scoring algorithm
- [ ] Create merge decision engine
- [ ] Add approval workflow

### Phase 4: Integration (Weeks 9-10)
- [ ] Integrate with Git hosting (GitHub/GitLab)
- [ ] Build approval UI
- [ ] Add Slack/Teams notifications
- [ ] Create dashboard for tracking

## Success Metrics

### Quality Metrics
- Security vulnerabilities caught: > 95%
- False positive rate: < 10%
- Test coverage on new code: > 80%
- Auto-merge rate: 60-70%

### Performance Metrics
- Evaluation time: < 2 minutes
- Dashboard load time: < 1 second
- API response time: < 500ms

### Business Metrics
- Review time reduction: > 40%
- Production bugs: -50%
- Security incidents: -80%

## Documentation
- Quality gates configuration guide
- Custom rules authoring guide
- Threshold tuning guide
- Troubleshooting common issues

## Next Steps
1. Select security scanning tools
2. Set up infrastructure for benchmarking
3. Begin Phase 1 implementation
4. Configure baseline thresholds
