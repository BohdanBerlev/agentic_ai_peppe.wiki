# Company Roles

| Role | Main Responsibility | current_actor_type | target_actor_type | implementation_status | supporting_agent_name |
|--------|--------|--------|--------|--------|--------|
| Managing Director / Customer Lead | Customer communication, priorities, company decisions | Mehrose Farooq | human | backlog | - |
| Product Owner / Requirements Engineer | Requirements, user stories, acceptance criteria | agent | agent | planned | requirements_agent |
| Project Manager | Planning, task assignment, dependencies, delivery risks | Lars Boos | hybrid | backlog | requirements_agent |
| Software Architect | System architecture, interfaces, ADRs, technical standards | --- | agent | backlog | architect_agent |
| Backend / API Engineer | FastAPI, business logic, API contracts | --- | agent | backlog | - |
| Data & RAG Engineer | PostgreSQL, pgvector, ingestion, retrieval, embeddings | --- | agent | backlog | - |
| Agent Engineer | LangGraph workflows, LangChain, agent state, tools | David Pisarkiewicz | hybrid | backlog | requirements_agent |
| Integration Engineer | Agent-to-agent and agent-to-system interfaces | David Pisarkiewicz | hybrid | backlog | requirements_agent |
| QA & Test Engineer | pytest, regression tests, agent evaluation | agent | agent | backlog | qa_security_agent |
| DevOps Engineer | Docker, GitHub Actions, build, deployment | Lars Boos | hybrid | backlog | - |
| AI Safety & Security Engineer | Tool permissions, guardrails, secrets, agent risks | Maxim Bers | agent | backlog | qa_security_agent |
| Cost & Observability Engineer | Traces, execution times, token usage, cost engineering | Maxim Bers | hybrid | backlog | cost_agent |

## Notes

- All twelve required roles are covered.
- Session 1 requires at least one team-owned operational LangGraph agent.
- Planned future agent roles may remain:
  - `current_actor_type: human`
  - `target_actor_type: agent`
  - `implementation_status: planned`
- A role may only be marked as `operational` when executable team-owned evidence exists.