# Varkala Upendra Simha Charan

**AI Engineer | Retrieval, evaluation, and ML reliability**

I work on AI systems where the source and the decision both need to be inspectable: what evidence supported an answer, which checks it passed, and when a person should decide.

## Selected projects

| Project | Engineering focus | Replay |
| --- | --- | --- |
| [Evidence RAG Triage](https://github.com/varkala-dev/evidence-rag-triage) | Compares BM25 with concept-based rank fusion. Traces each policy citation and abstains when evidence is missing or conflicting. The benchmark includes hard cases the approach misses. | [Open demo](https://varkala-dev.github.io/evidence-rag-triage/) |
| [LLM Release Eval](https://github.com/varkala-dev/llm-release-eval) | Applies the same checks to baseline and candidate outputs. Blocks regressions in schema, citations, abstention, and data handling; reports the exact failed check. | [Open demo](https://varkala-dev.github.io/llm-release-eval/) |
| [Drift-Aware ML](https://github.com/varkala-dev/drift-aware-ml) | Trains, validates, and serves a versioned model through FastAPI. Evaluates a frozen cutoff on 8,000 held-out synthetic events and separates input drift from accuracy loss. | [Open demo](https://varkala-dev.github.io/drift-aware-ml/) |
| [Clinical Document Intelligence](https://github.com/varkala-dev/clinical-document-intelligence) | Classifies fictional documents and links extracted fields to exact source spans. Conflicting or invalid values are withheld for review. | [Open demo](https://varkala-dev.github.io/clinical-document-intelligence/) |

Each repository includes a quickstart, a browser replay, tests, and limits. The projects use synthetic data and are separate from my employer work.

## Professional experience

- **PayPal:** Built an LLM and retrieval workflow that helped reduce fraud investigation time by **30%**. Added human review and traced retrieval and agent decisions with OpenTelemetry.
- **Deloitte:** Worked on clinical and claims NLP. Entity extraction reduced manual extraction effort by **30%**, and document search cut lookup time by **35%**.

M.S. in Computer Science, University of the Pacific · [LinkedIn](https://www.linkedin.com/in/upendravarkala)
