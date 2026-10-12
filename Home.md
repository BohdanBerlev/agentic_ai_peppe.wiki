# Company Roles

| Role | Main Responsibility | current_actor_type | target_actor_type | implementation_status |
|--------|--------|--------|--------|--------|
| Managing Director / Customer Lead | Customer communication, priorities, company decisions | human | human | planned |
| Product Owner / Requirements Engineer | Requirements, user stories, acceptance criteria | human | human | planned |
| Project Manager | Planning, task assignment, dependencies, delivery risks | human | human | planned |
| Software Architect | System architecture, interfaces, ADRs, technical standards | human | human | planned |
| Backend / API Engineer | FastAPI, business logic, API contracts | human | human | planned |
| Data & RAG Engineer | PostgreSQL, pgvector, ingestion, retrieval, embeddings | human | agent | planned |
| Agent Engineer | LangGraph workflows, LangChain, agent state, tools | human | agent | planned |
| Integration Engineer | Agent-to-agent and agent-to-system interfaces | human | agent | planned |
| QA & Test Engineer | pytest, regression tests, agent evaluation | human | agent | planned |
| DevOps Engineer | Docker, GitHub Actions, build, deployment | human | agent | planned |
| AI Safety & Security Engineer | Tool permissions, guardrails, secrets, agent risks | human | agent | planned |
| Cost & Observability Engineer | Traces, execution times, token usage, cost engineering | human | agent | planned |

## Notes

- All twelve required roles are covered.
- Session 1 requires at least one team-owned operational LangGraph agent.
- Planned future agent roles may remain:
  - `current_actor_type: human`
  - `target_actor_type: agent`
  - `implementation_status: planned`
- A role may only be marked as `operational` when executable team-owned evidence exists.