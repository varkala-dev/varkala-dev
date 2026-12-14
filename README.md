# Varkala Upendra Simha Charan

**AI Engineer | Reliable agents, retrieval, and LLM evaluation**

At PayPal, I built an LLM and retrieval workflow that helped cut fraud investigation time by **30%**. My portfolio focuses on what happens after the happy path: recovering from failed tool calls, enforcing data boundaries, and catching regressions before release.

## 60-second walkthrough

1. **[AgentOps AI replay](https://varkala-dev.github.io/agentops-enterprise-ai/)**: Choose **Lost write receipt** and replay the recorded approval. The LangGraph workflow resumes, retries a failed tool call, and records exactly one reservation. [Source](https://github.com/varkala-dev/agentops-enterprise-ai) · [24-case benchmark](https://github.com/varkala-dev/agentops-enterprise-ai/blob/main/benchmark.json)
2. **[Governed Text-to-SQL demo](https://varkala-dev.github.io/governed-text-to-sql/)**: Choose **Cross-tenant wording rejected**. A question cannot override the caller’s scope, so the system abstains without running SQL. [Source](https://github.com/varkala-dev/governed-text-to-sql) · [Checks](https://github.com/varkala-dev/governed-text-to-sql/actions/workflows/ci.yml)

**[Agent Trace Lab](https://github.com/varkala-dev/agent-trace-lab)** is an offline companion to AgentOps AI. It flags writes that happen before approval or after an earlier success, and points to the exact line in the synthetic trace. [Flowchart](https://github.com/varkala-dev/agent-trace-lab#how-the-audit-works) · [16 passing tests](https://github.com/varkala-dev/agent-trace-lab/actions/runs/49232848876)

## More projects

- **[Reliable Tool Agent](https://github.com/varkala-dev/reliable-tool-agent)** · [Demo](https://varkala-dev.github.io/reliable-tool-agent/) · [Checks](https://github.com/varkala-dev/reliable-tool-agent/actions/workflows/ci.yml) — A smaller lab for transaction rollback and crash recovery.
- **[LLM Release Eval](https://github.com/varkala-dev/llm-release-eval)** · [Demo](https://varkala-dev.github.io/llm-release-eval/) · [Checks](https://github.com/varkala-dev/llm-release-eval/actions/workflows/ci.yml) — Blocks a candidate answer that looks right but cites fabricated evidence.
- **[Evidence Desk](https://github.com/varkala-dev/evidence-rag-triage)** · [Demo](https://varkala-dev.github.io/evidence-rag-triage/) · [Checks](https://github.com/varkala-dev/evidence-rag-triage/actions/workflows/ci.yml) — Compares retrieval methods and shows when a triage flow should abstain.
- **[Drift-Aware ML](https://github.com/varkala-dev/drift-aware-ml)** · [Demo](https://varkala-dev.github.io/drift-aware-ml/) · [Checks](https://github.com/varkala-dev/drift-aware-ml/actions/workflows/ci.yml) — Serves a versioned model and distinguishes input drift from accuracy loss.
- **[Clinical Document Intelligence](https://github.com/varkala-dev/clinical-document-intelligence)** · [Demo](https://varkala-dev.github.io/clinical-document-intelligence/) · [Checks](https://github.com/varkala-dev/clinical-document-intelligence/actions/workflows/ci.yml) — Grounds extracted fields in exact source spans and withholds conflicting values.
- **[Résumé Review Workbench](https://github.com/varkala-dev/resume-review-llm-bot)** · [Demo](https://varkala-dev.github.io/resume-review-llm-bot/) · [Checks](https://github.com/varkala-dev/resume-review-llm-bot/actions/workflows/ci.yml) — Compares a résumé with a job posting and cites the supporting lines.

The portfolio uses synthetic data, not employer code or data. Each repo includes the setup, tests, and limitations.

## Professional experience

- **PayPal:** Added human review and used OpenTelemetry to trace retrieval and agent decisions.
- **Deloitte:** Built clinical and claims NLP that reduced manual extraction effort by **30%** and document lookup time by **35%**.

M.S. in Computer Science, University of the Pacific · [LinkedIn](https://www.linkedin.com/in/upendravarkala)
