# Company Roles

| Role | Main Responsibility | current_actor_type | target_actor_type | implementation_status |
|--------|--------|--------|--------|--------|
| Managing Director / Customer Lead | Customer communication, priorities, company decisions | Mehrose Farooq | human | backlog |
| Product Owner / Requirements Engineer | Requirements, user stories, acceptance criteria | agent | agent | planned |
| Project Manager | Planning, task assignment, dependencies, delivery risks | Mehrose Farooq | hybrid | backlog |
| Software Architect | System architecture, interfaces, ADRs, technical standards | --- | hybrid | backlog |
| Backend / API Engineer | FastAPI, business logic, API contracts | Maxim Bers/Lars Boos | hybrid | backlog |
| Data & RAG Engineer | PostgreSQL, pgvector, ingestion, retrieval, embeddings | Maxim Bers | hybrid | backlog |
| Agent Engineer | LangGraph workflows, LangChain, agent state, tools | David Pisarkiewicz | hybrid | backlog |
| Integration Engineer | Agent-to-agent and agent-to-system interfaces | David Pisarkiewicz | agent | backlog |
| QA & Test Engineer | pytest, regression tests, agent evaluation | Maxim Bers/Lars Boos | agent | backlog |
| DevOps Engineer | Docker, GitHub Actions, build, deployment | ---- | human | backlog |
| AI Safety & Security Engineer | Tool permissions, guardrails, secrets, agent risks | Lars Boos | hybrid | backlog |
| Cost & Observability Engineer | Traces, execution times, token usage, cost engineering | Lars Boos | agent | backlog |

## Notes

- All twelve required roles are covered.
- Session 1 requires at least one team-owned operational LangGraph agent.
- Planned future agent roles may remain:
  - `current_actor_type: human`
  - `target_actor_type: agent`
  - `implementation_status: planned`
- A role may only be marked as `operational` when executable team-owned evidence exists.