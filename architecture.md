![Screen Learning Architecture](./hero-architecture.svg)

# Screen Learning & Autonomous Workflow Execution Platform

## 1. Expanded Concept & Problem Statement
Goal: Enable an AI agent to observe a human completing on-screen tasks (e.g., data entry, report generation, back-office operations), infer a reusable workflow, and later execute that workflow autonomously. The system supports iterative human oversight: users review, correct, and enrich the agent’s attempts; the agent incorporates feedback to refine both the workflow representation and its own skill set.

### Core Idea (Refined)
1. Passive Observation Phase: The agent captures multi-modal screen context (screenshots, window hierarchy, UI element structure, text via OCR, mouse/keyboard events, timing) while a human completes a task once or a few times.
2. Workflow Induction: The system abstracts raw low-level events into higher-level semantic actions ("Open CRM", "Search client", "Copy invoice total", "Update spreadsheet row"). It clusters repetitions, detects conditional branches, loops, variable placeholders (e.g., customer_id), and dependencies.
3. Autonomous Execution: The agent replays the workflow by locating target UI elements robustly (computer vision + accessibility APIs + layout heuristics) and synthesizing actions. It generalizes variable inputs (pulling from structured data sources or previous run state).
4. Human-in-the-Loop Correction: A supervision console highlights each step, confidence scores, alignment diffs (expected vs. observed), and blocked steps. The human can override, edit step definitions, add guardrails, or supply missing variable mappings. Feedback is versioned.
5. Continual Learning: Corrections feed into models: (a) perception (element recognition), (b) action abstraction (mapping raw events to semantic steps), (c) policy/planner (ordering, branching), and (d) reliability heuristics. Rollouts are A/B validated in a sandbox before production execution.

### Caveats & Important Considerations
- Privacy & Compliance: Screen capture may contain PII, credentials, or regulated data. Need on-device redaction (regex + ML classification) before cloud transmission. Configurable exclusion zones / application blocklist.
- Security: Strict separation of observation vs. control permissions; cryptographically signed control sessions; least privilege; audit logs.
- Safety / Mis-execution Risk: Guardrails to prevent destructive actions (file deletion, fund transfers) without explicit approval; dry-run / shadow mode; anomaly detection on deviations.
- Generalization Limits: Not all UI patterns are stable; dynamic/animated elements, canvas-rendered UI, virtual desktops, streaming apps are harder. Expect fallback to human confirmation.
- Performance vs. Cost: Continuous high-resolution capture is expensive. Adaptive sampling (event-triggered frames) and feature hashing to reduce bandwidth.
- Legal / User Consent: Explicit opt-in, session scope, retention policy, explainability record.
- Model Drift: UI updates break selectors; require active monitoring + auto re-learn triggers.
- Cross-Platform Variation: OS-level APIs differ (Windows UIA, macOS AX, Linux AT-SPI). Need abstraction layer.

## 2. High-Level Architecture

### MVP Architecture (Phase 1)
**Monolithic Application Approach**
1. **Screen Capture Module**
   - Screenshot capture with configurable intervals
   - Mouse/keyboard event logging with timestamps
   - Window/application context tracking

2. **Element Detection**
   - OS accessibility API integration
   - Basic element fingerprinting (text, role, position)
   - Simple coordinate-based fallback

3. **Workflow Storage**
   - Local file-based workflow definitions (JSON/YAML)
   - Step sequence with element selectors and actions
   - Basic versioning and metadata

4. **Execution Engine**
   - Step-by-step workflow replay
   - Element location with retry logic
   - Manual intervention triggers

5. **Simple Web Interface**
   - Workflow creation and editing
   - Execution monitoring and control
   - Basic step correction interface

### Production Architecture (Phases 2-3)
**Microservices Approach**
1. **Client Device Layer**
   - Screen Capture & Event Agent
   - UI Element Introspection (accessibility tree, window titles, DOM)
   - Local Redaction & Encryption Module
   - Action Executor (sandboxed automation harness)

2. **Backend Services**
   - Workflow Management Service
   - Execution Orchestration Service
   - Element Recognition Service
   - User Management & Authentication

3. **Data Layer**
   - Workflow Graph Store (versioned DAG with metadata)
   - Element Selector Knowledge Base
   - Execution History & Audit Logs
   - Configuration & Policy Storage

4. **ML & Intelligence Layer** (Phase 3)
   - Vision Service (element detection, OCR, segmentation)
   - Semantic Action Mapper
   - Pattern Recognition & Workflow Induction
   - Confidence & Risk Assessment Models

5. **Security & Governance**
   - Authentication & Authorization
   - Policy Engine for action approval
   - Audit & Compliance Logging
   - Data Encryption & Privacy Controls

### Simplified Data Flow (MVP)
1. **Capture Phase**: Record screen + events to local files during human task execution
2. **Analysis Phase**: Parse events and identify UI elements using accessibility APIs
3. **Workflow Creation**: Generate step sequence with element selectors and actions
4. **Manual Review**: Human validates and corrects workflow steps via web interface
5. **Execution Phase**: Replay workflow by locating elements and executing actions
6. **Monitoring**: Track success/failure and trigger human intervention when needed

### Enhanced Data Flow (Production)
1. **Streaming Capture**: Real-time event streaming to backend services
2. **Intelligent Processing**: ML-enhanced element recognition and workflow inference
3. **Distributed Execution**: Multi-machine workflow deployment and coordination
4. **Continuous Learning**: Feedback incorporation and model improvement
5. **Advanced Monitoring**: Drift detection, performance optimization, and scaling

### Workflow Representation (Suggested Schema)
```
WorkflowVersion {
  id, parent_version_id, created_by, created_at,
  steps: [ Step { id, type, inputs, outputs, pre_conditions, post_conditions,
						locator_strategies: [ {strategy_type, params, success_rate} ],
						retries, timeout, annotations } ],
  variables: [ {name, type, source, required, default} ],
  branches: [ {source_step_id, condition_expr, target_step_id} ],
  loops: [ {entry_step_id, condition_expr, max_iterations} ],
  risk_profile, approval_requirements, status (draft|approved|deprecated)
}
```

### Key Models
- Element Embedding Model (screenshot crop + text + accessibility attributes → vector)
- Action Abstraction Model (sequence-to-sequence; raw events → semantic step tokens)
- Locator Ranking Model (ensemble scoring candidate selectors)
- Condition Hypothesis Model (LLM infers predicates from UI deltas + logs)
- Correction Policy Model (predicts if human would modify a suggested step)

### Execution Guardrails
- Pre-run static analysis (dangerous action detection)
- Rate limiting on destructive actions
- Mandatory confirmation thresholds (if confidence < X or novel selector)
- Rollback / Compensating Action Registry

## 3. Uncertainties & Difficulties
Categorized for clarity.

### Technical (Prioritized by Risk)

**Critical (Must Solve for MVP)**
1. **Element Identification Stability**: Dynamic IDs, canvas rendering, virtualization make selectors brittle
   - *Mitigation*: Multi-strategy targeting (accessibility + visual + text + spatial relations)
   - *Validation*: Test on target applications with UI updates
2. **Temporal Variability**: Async UI loads require adaptive waits vs. brittle sleeps
   - *Mitigation*: Element presence polling with exponential backoff
   - *Validation*: Test workflows under varying network/system loads
3. **Workflow Generalization**: Cross-resolution/theme compatibility
   - *Mitigation*: Relative positioning and accessibility-first targeting
   - *Validation*: Test same workflow across 3+ environments

**High Priority (Phase 2)**
4. **Action Safety Modeling**: Preventing destructive actions without proper validation
   - *Mitigation*: Action classification with mandatory confirmation for high-risk operations
5. **Drift Detection**: Distinguishing selector failure from transient issues
   - *Mitigation*: Statistical thresholds and retry patterns
6. **Variable Extraction**: Identifying dynamic vs. static content in workflows
   - *Mitigation*: Pattern analysis across multiple workflow runs

**Lower Priority (Phase 3)**
7. **Branch Logic Inference**: Complex conditional workflows from limited examples
8. **Data Efficiency**: Training models without extensive manual annotation
9. **Low-Latency Resolution**: Real-time constraint optimization
10. **Mixed Modal Fusion**: Advanced perception pipeline integration

### Privacy & Security
11. On-Device Redaction Accuracy: False negatives risk leakage; false positives reduce utility.
12. Credential Handling: Avoid capturing password fields while retaining enough context for workflow logic.
13. Multi-Tenancy Isolation: Strong tenancy boundaries for stored frames & embeddings.
14. Regulatory Compliance: Managing retention, right-to-erasure, and data localization.

### Product & UX
15. Human Oversight Load: Ensuring review console is efficient; avoiding alert fatigue.
16. Explainability: Presenting actionable rationales for inferred branches or selector choices.
17. Progressive Trust: Calibrating when to graduate a workflow from shadow → assisted → autonomous.

### Operational
18. Cost Control: High storage & GPU inference costs for continuous perception; need adaptive sampling & caching.
19. Monitoring Quality: Defining KPIs (success@first-attempt, manual intervention rate, false automation rate) and attributing regressions to model vs. UI change.
20. Rollback Latency: Fast revert on broken model or workflow version demanded by business continuity.

### Legal / Ethical
21. User Consent Scope Drift: Ensuring agent doesn’t observe outside declared task context.
22. Misuse Potential: Preventing automation of prohibited or unethical activities.

### Research / Open Problems
23. Few-Shot Workflow Induction: Accurately building complex branching logic from 1-3 demonstrations.
24. Continual Learning without Catastrophic Forgetting: Incorporating rapid corrections while maintaining stability.
25. Confidence Calibration: Reliable probability estimates for step success to drive guardrails.

## 4. Revised Initial Milestones (Simplified Approach)

### Phase 1: Proof of Concept (Months 1-3)
1. **M1: Basic Screen Recorder + Simple Replay** 
   - File-based screen recording with mouse/keyboard events
   - Simple same-machine replay using recorded coordinates
   - Target: Single desktop application, linear workflows only
   - Success metric: 80% replay success on same machine/resolution

2. **M2: Element Identification Validation**
   - Test accessibility API stability across target applications
   - Implement xpath/CSS selector fallbacks for web apps
   - Evaluate element identification success rates
   - Success metric: 90% element location accuracy after UI changes

3. **M3: Workflow Abstraction Prototype**
   - Manual workflow definition interface
   - Basic step sequencing and parameterization
   - Validate core hypothesis with 5-10 real workflows
   - Success metric: 3+ workflows successfully abstracted and replayed

### Phase 2: MVP Development (Months 4-8)
4. **M4: Monolithic Application with Basic UI**
   - Single application handling capture, storage, and replay
   - Simple web interface for workflow management
   - Local file storage (defer distributed systems)
   - Success metric: End-to-end workflow creation and execution

5. **M5: Enhanced Element Targeting**
   - Multi-strategy element location (accessibility + visual + text-based)
   - Graceful degradation when primary selectors fail
   - Element stability monitoring and alerts
   - Success metric: 95% first-attempt element location success

6. **M6: Basic Security & Privacy**
   - Local data encryption and secure storage
   - Configurable application/window exclusion lists
   - Basic audit logging
   - Success metric: Pass security review for pilot deployment

### Phase 3: Production Readiness (Months 9-12)
7. **M7: Human-in-the-Loop Interface**
   - Real-time workflow execution monitoring
   - Step-by-step approval and correction interface
   - Workflow versioning and rollback capabilities
   - Success metric: <5 minutes average time for human intervention

8. **M8: Cross-Environment Support**
   - Support for different screen resolutions and themes
   - Multi-machine workflow deployment
   - Basic drift detection and alerting
   - Success metric: 80% success rate across different environments

9. **M9: Production Deployment & Monitoring**
   - Comprehensive logging and metrics collection
   - Performance optimization and cost analysis
   - Pilot deployment with 3-5 real business workflows
   - Success metric: Positive ROI demonstrated for pilot workflows

## 5. Tech Stack (Phased Approach)

### Phase 1 (MVP)
- **Client Agent**: Python with pyautogui/pynput for screen capture and automation
- **Storage**: Local SQLite database and file system
- **UI**: Simple web interface (Flask/FastAPI + basic HTML/CSS)
- **Element Location**: OS accessibility APIs (Windows UIA, macOS AX, Linux AT-SPI)
- **Workflow Storage**: JSON/YAML files with versioning

### Phase 2 (Enhanced)
- **Client Agent**: Migrate to Rust for performance with Python bindings
- **Backend**: Node.js/TypeScript or Go microservices
- **Database**: PostgreSQL for metadata, Redis for caching
- **UI**: React frontend with real-time updates
- **Streaming**: WebRTC or WebSocket for remote execution

### Phase 3 (Production Scale)
- **Infrastructure**: Kubernetes with service mesh (Istio)
- **Message Broker**: Kafka for event streaming
- **Object Storage**: S3/GCS for frame archives and data lake
- **Vector Database**: pgvector or dedicated solution for embeddings
- **ML Platform**: PyTorch with Triton Server for inference
- **Security**: OIDC authentication, Vault for secrets, OPA for policies
- **Observability**: Prometheus/Grafana, OpenTelemetry tracing

## 6. Success Metrics & KPIs

### Phase 1 Targets
- **Element Location Accuracy**: >90% after UI changes
- **Replay Success Rate**: >80% on same machine/resolution
- **Workflow Abstraction**: 3+ real workflows successfully captured and replayed

### Phase 2 Targets  
- **First-Attempt Step Success**: >95%
- **Cross-Environment Success**: >80% across different resolutions/themes
- **Human Intervention Rate**: <20% of workflow executions
- **Average Intervention Time**: <5 minutes per workflow

### Production KPIs
- **End-to-End Workflow Success**: >95%
- **Mean Time to Human Intervention** (MTTHI): <10 minutes
- **Workflow Drift Incidents**: <2 per week per workflow
- **Cost per Successful Run**: Track and optimize
- **Privacy Compliance**: 0% redaction false negatives
- **ROI Threshold**: Positive ROI within 6 months for pilot workflows

## 7. Risk Mitigation Strategies
- Sandbox Rehearsal: Run new workflow versions against recorded sessions before live execution.
- Canary Release for Models: <5% of runs initially; rollback if KPI regression > threshold.
- Selector Portfolio: Maintain multiple locator strategies; degrade gracefully.
- Data Minimization: Discard raw frames after feature extraction (except for a small retention window).
- Fallback to Human: Automatic escalation channel (Slack / email) with context snapshot.

## 8. Implementation Recommendations

### Start Simple, Scale Smart
1. **Begin with MVP monolith** - avoid microservices complexity until proven need
2. **Target specific applications first** - master 2-3 apps before generalization
3. **Manual workflow definition** - defer AI-powered workflow inference until proven element targeting
4. **Local-first approach** - establish core functionality before cloud deployment
5. **Validate core hypothesis early** - prove reliable element identification before building complex features

### Critical Success Factors
1. **Element Identification Reliability** - This is the foundational capability that determines project viability
2. **User Experience Simplicity** - Complex supervision interfaces will limit adoption
3. **Security by Design** - Privacy and security cannot be retrofitted
4. **Cost-Effective Scaling** - Understand unit economics before scaling
5. **Measurable Business Value** - Focus on workflows with clear ROI

### Next Steps for Development
1. **Prototype Phase 1 M1-M3** to validate technical feasibility
2. **Choose 3-5 specific business workflows** as initial targets
3. **Build element identification test suite** for target applications
4. **Define minimum viable workflow complexity** (linear, single-app only)
5. **Establish development and testing environment**

## 9. Future Enhancements (Post-MVP)
- Natural Language Task Authoring for workflow creation
- Multi-App Session Reasoning across application boundaries  
- Advanced ML for workflow optimization and adaptation
- Transfer Learning for rapid new application support
- Federated Learning for privacy-sensitive deployments

---
This document sets a foundation for iterative design, de-risking, and milestone-driven delivery of an AI-driven screen workflow automation platform with human-in-the-loop learning.

