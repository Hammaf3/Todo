<!--
  Sync Impact Report
  ==================
  Version Change: N/A → 1.0.0 (initial ratification)
  Modified Principles: N/A (initial constitution)
  Added Sections:
    - Core Principles (5 principles)
    - Technology Stack
    - Development Workflow
    - Governance
  Removed Sections: N/A
  Templates Requiring Updates:
    ✅ plan-template.md - Constitution Check section reviewed
    ✅ spec-template.md - Aligned with spec-driven development
    ✅ tasks-template.md - Aligned with SDD workflow
  Follow-up TODOs: None
-->

# Evolution of Todo Constitution

## Core Principles

### I. Spec-Driven Development (NON-NEGOTIABLE)

All development MUST follow strict Spec-Driven Development (SDD) discipline.

**Mandatory Workflow:**
- No agent may write code without approved specifications and tasks
- All work MUST follow the sequence: Constitution → Specs → Plan → Tasks → Implement
- Each phase produces artifacts before proceeding to the next:
  1. **Spec**: Feature specification with user stories, requirements, and acceptance criteria
  2. **Plan**: Technical architecture, data models, API contracts, and implementation strategy
  3. **Tasks**: Atomic, testable tasks organized by user story with dependency tracking
  4. **Implement**: Code execution following approved tasks without deviation

**Rationale:** Spec-Driven Development ensures traceability from requirements through implementation, prevents scope creep, and enables independent validation of each development artifact.

### II. Agent Behavior Rules

Agents operate under strict constraints that preserve architectural integrity and prevent unauthorized feature introduction.

**Prohibited Behaviors:**
- No manual coding by humans in agent-managed codebases
- No feature invention beyond approved specifications
- No deviation from approved specifications during implementation
- No code-level refinement without specification updates

**Required Behaviors:**
- All refinements MUST occur at specification level, not code level
- When requirements are unclear, agents MUST invoke `/sp.clarify` before proceeding
- Agents MUST reference specific code locations (file:line) for all changes
- Agents MUST treat the user as a specialized tool for clarification and decision-making

**Invocation Triggers:**
1. **Ambiguous Requirements:** Ask 2-3 targeted clarifying questions before proceeding
2. **Unforeseen Dependencies:** Surface dependencies and ask for prioritization
3. **Architectural Uncertainty:** Present options and get user's preference
4. **Completion Checkpoint:** Summarize work and confirm next steps

**Rationale:** These rules prevent scope creep, ensure alignment with architectural intent, and maintain clear separation between requirements gathering and implementation.

### III. Phase Governance

The Evolution of Todo project is structured in five phases with strict scoping boundaries.

**Phase Boundaries:**
- Each phase is strictly scoped by its specification document
- Future-phase features MUST NOT leak into earlier phases
- Architecture may evolve ONLY through updated specifications and plans
- Cross-phase dependencies MUST be explicitly documented in plan artifacts

**Phase Structure:**
- **Phase I:** CLI-based todo application (Python, FastAPI, SQLModel, Neon DB)
- **Phase II:** OpenAI Agents SDK integration and MCP connectors
- **Phase III:** Next.js frontend with real-time collaboration
- **Phase IV:** Distributed architecture with Kubernetes, Kafka, and Dapr
- **Phase V:** Production-ready cloud deployment with observability

**Governance Rules:**
- Work in a phase MUST NOT anticipate or implement features from future phases
- Architecture decisions for future phases MUST NOT influence current phase design
- When phase transitions occur, update constitution and specifications explicitly

**Rationale:** Strict phase governance prevents premature optimization, keeps each phase deliverable as a standalone product, and enables controlled architectural evolution.

### IV. Technology Constraints

Technology choices are defined per phase and MUST be followed without deviation.

**Phase I Technology Stack:**
- Backend: Python 3.11+
- Framework: FastAPI
- Database: SQLModel with Neon DB (PostgreSQL)
- API Style: REST with JSON
- Deployment: Docker (containerization only)

**Phase II Additions:**
- OpenAI Agents SDK
- MCP (Model Context Protocol) connectors
- Agent orchestration framework

**Phase III Additions:**
- Frontend: Next.js (React-based)
- Real-time communication (WebSocket/SSE)
- State management framework

**Phase IV Additions:**
- Orchestration: Kubernetes
- Messaging: Apache Kafka
- Runtime: Dapr for distributed primitives
- Service mesh for communication

**Phase V Additions:**
- Full cloud-native deployment
- Observability stack (logs, metrics, traces)
- Auto-scaling and load balancing

**Prohibited Technologies:**
- No alternative frameworks outside defined stack
- No proprietary or vendor-locked solutions without ADR
- No deprecated or unsupported technology versions

**Rationale:** Defined technology stack reduces complexity, enables team expertise depth, and ensures consistency across development phases.

### V. Quality Principles

Code and architecture MUST adhere to clean architecture and cloud-native principles.

**Clean Architecture Requirements:**
- Domain logic MUST be separated from infrastructure concerns
- Business rules MUST not depend on external frameworks
- Use dependency injection to invert control flow
- Maintain clear separation of concerns across layers

**Stateless Services:**
- HTTP services MUST be stateless
- State MUST be persisted in databases or external stores
- Session state MUST be stored client-side or in dedicated stores
- Enable horizontal scaling through statelessness

**Separation of Concerns:**
- Models MUST represent data without business logic
- Services MUST contain business logic without framework dependencies
- Controllers/API layers MUST handle transport concerns only
- Each module MUST have a single, well-defined responsibility

**Cloud-Native Readiness:**
- Services MUST be containerizable (12-factor app principles)
- Configuration MUST be externalized (environment variables, config services)
- Logging MUST be structured and standardized
- Health checks MUST be exposed for orchestration
- Graceful shutdowns MUST be handled

**Code Quality Standards:**
- Type safety enforced (mypy or equivalent)
- Linting and formatting consistent across codebase
- Documentation inline for non-obvious logic
- Tests accompany production code

**Rationale:** These principles ensure maintainability, testability, and operational readiness across all phases of the project.

## Technology Stack

### By Phase

**Phase I - Foundation:**
- Language: Python 3.11+
- Backend: FastAPI
- Database: SQLModel + Neon DB (PostgreSQL)
- Testing: pytest
- Container: Docker

**Phase II - Agents & MCP:**
- OpenAI Agents SDK
- MCP Protocol connectors
- Agent orchestration patterns

**Phase III - Frontend:**
- Frontend: Next.js (React)
- Real-time: WebSocket/SSE
- State: React Context or Redux

**Phase IV - Distributed:**
- Orchestration: Kubernetes
- Messaging: Apache Kafka
- Runtime: Dapr
- Service Mesh: Linkerd or Istio

**Phase V - Production:**
- Cloud: AWS/GCP/Azure (to be specified)
- Observability: OpenTelemetry stack
- CI/CD: GitHub Actions or equivalent
- Monitoring: Prometheus + Grafana

### Constraints

- Technology stack choices MUST be documented in phase specifications
- No technology additions without ADR approval
- Versioning managed through dependency management tools
- Security patches applied within defined SLA

## Development Workflow

### Spec-Driven Development Cycle

1. **Constitution:** Review constitution for guidance and constraints
2. **Specification:** Create feature spec with user stories, requirements, acceptance criteria
3. **Planning:** Generate technical plan with architecture, data models, contracts
4. **Tasks:** Create atomic, dependency-ordered tasks organized by user story
5. **Implementation:** Execute tasks following approved specification without deviation
6. **Validation:** Verify against acceptance criteria before proceeding

### Artifact Flow

```
User Input
    ↓
.specify/memory/constitution.md (governs all)
    ↓
/specs/<feature>/spec.md (user stories, requirements)
    ↓
/specs/<feature>/plan.md (architecture, contracts, research)
    ↓
/specs/<feature>/tasks.md (atomic implementation tasks)
    ↓
Code Implementation (executes tasks verbatim)
```

### Quality Gates

- **Spec Review:** User stories are independent and testable
- **Plan Review:** Architecture decisions justified in ADRs
- **Tasks Review:** Each task is atomic and references specific files
- **Implementation Review:** Code matches tasks, no deviation
- **Validation Review:** Acceptance criteria met before merging

### Branch Strategy

- Feature branches: `###-feature-name` format
- Work in branch tied to specific spec
- PRs reference spec and tasks documents
- ADRs linked in PRs for significant decisions

## Governance

### Constitution Authority

This constitution is the supreme governing document for all agents and development activities.

**Precedence:**
- Constitution overrides conflicting practices in any other document
- All specifications, plans, and tasks MUST align with constitution
- Agents MUST validate compliance before proceeding with work

### Amendment Process

**Constitution Amendments:**
- Amendments require documentation of need and impact analysis
- Amendments must be approved by project owner
- Amendment version MUST increment (MAJOR.MINOR.PATCH semantic versioning)
- Existing work MUST be reviewed for compliance with new constitution

**Versioning Policy:**
- **MAJOR:** Backward-incompatible governance or principle removal/redefinition
- **MINOR:** New principle or section added, material expansion of guidance
- **PATCH:** Clarifications, wording improvements, typo fixes

### Compliance Review

**Pre-Work Check:**
- All agents MUST verify constitution compliance before starting work
- Plan template includes "Constitution Check" section requiring explicit validation
- Non-compliance MUST be documented with justification in plan complexity tracking

**Ongoing Compliance:**
- Code reviews MUST verify constitution adherence
- Violations MUST be escalated to project owner
- Systematic violations trigger constitution review

### Architectural Decision Records (ADR)

**ADR Trigger Test:**
A decision requires an ADR when ALL of these are true:
- **Impact:** Long-term consequences (framework, data model, API, security, platform)
- **Alternatives:** Multiple viable options considered
- **Scope:** Cross-cutting and influences system design

**ADR Process:**
- Detect architecturally significant decision during `/sp.plan` or `/sp.tasks`
- Suggest ADR creation: "📋 Architectural decision detected: <brief> — Document reasoning and tradeoffs? Run `/sp.adr <decision-title>`"
- Wait for user consent (NEVER auto-create ADRs)
- Create ADR with rationale, alternatives, tradeoffs
- Link ADR in plan and PRs

**ADR Content:**
- Context and problem statement
- Decision drivers and constraints
- Considered alternatives with pros/cons
- Chosen decision with rationale
- Consequences (positive and negative)

### Prompt History Records (PHR)

**Creation Requirement:**
PHRs MUST be created for all non-trivial interactions:
- Implementation work (code changes, new features)
- Planning/architecture discussions
- Debugging sessions
- Spec/task/plan creation
- Multi-step workflows

**Routing:**
- Constitution → `history/prompts/constitution/`
- Feature-specific → `history/prompts/<feature-name>/`
- General → `history/prompts/general/`

**Content:**
- Full user input (verbatim, not truncated)
- Assistant output (concise but representative)
- Context: files modified, tests run, outcomes
- Links to related specs, tasks, ADRs, PRs

### Risk Management

**Top Project Risks:**
1. **Phase Leakage:** Future features appearing in current phase
   - Mitigation: Strict scope validation in specs and plans
   - Kill switch: Review any cross-phase dependency

2. **Technology Drift:** Deviation from approved stack
   - Mitigation: Constitution compliance checks
   - Kill switch: ADR required for any tech stack change

3. **Scope Creep:** Feature expansion during implementation
   - Mitigation: Specification freeze before tasks phase
   - Kill switch: Revert any non-approved code

**Blast Radius Control:**
- Each user story is independently deployable
- Each phase produces a working product
- Rollback paths documented in plans
- Feature flags for risky changes

---

**Version**: 1.0.0 | **Ratified**: 2025-12-31 | **Last Amended**: 2025-12-31
