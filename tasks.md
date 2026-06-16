Phase 1 — Vertical Slice

目标：先跑通端到端。

 写 schemas/
 写 tools/search.py
 写 tools/scraper.py
 写 agents/research_agent.py
 写 agents/jd_agent.py
 写 agents/report_agent.py
 写 agents/coordinator.py
 用 asyncio.gather() 让 Research Agent + JD Agent 并行
 python main.py 能输出完整 JSON 报告

先做到这个。

Phase 2 — Evaluation
 写 evals/research_eval.py
 写 evals/jd_eval.py
 写 evals/report_eval.py
 每个 eval 返回：
{
  "score": 0.85,
  "passed": True,
  "missing_fields": [],
  "warnings": []
}

这里先 rule-based，不要一开始 LLM-as-judge。

Phase 3 — Data Layer

先 SQLite，后 PostgreSQL。

 db/models.py
 db/session.py
 保存 company
 保存 application
 保存 report
 能查历史报告
Phase 4 — GraphQL API

Python 项目建议：

FastAPI + Strawberry GraphQL
 graphql/schema.py
 graphql/resolvers.py
 Mutation: createApplication
 Mutation: generatePrepReport
 Query: applications
 Query: report
Phase 5 — Tests
 Agent unit tests
 Tool tests
 Evaluator tests
 GraphQL resolver tests
 coverage 60%+
Phase 6 — Production-lite

先别重。

 Dockerfile
 .env.example
 retry logic
 rate limiting
 logging token usage
 deploy to Render 或 Cloud Run

Redis / Celery 可以放后面。

Phase 7 — Frontend
 React + TypeScript
 Dashboard
 Add Application page
 Report Viewer
 Application tracker