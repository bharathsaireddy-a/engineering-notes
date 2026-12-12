# Engineering Notes

My daily learning journal covering **Backend Engineering**, **Agentic AI**, and **AI & Machine Learning**. Each day I document new concepts, implementation patterns, experiments, and engineering takeaways.

**Read as HTML pages:** [bharathsaireddy-a.github.io/engineering-notes](https://bharathsaireddy-a.github.io/engineering-notes/)

## Repository Structure

```text
engineering-notes/
├── README.md                  # Master index of all notes
├── _templates/
│   └── note-template.md       # Reusable daily note template
├── backend-notes/             # APIs, databases, distributed systems, cloud & Docker
├── agentic-ai-notes/          # Google ADK, LangGraph, LangChain, MCP, tool calling & memory
└── ai-ml-notes/               # PyTorch, deep learning, LLM fine-tuning & evaluation
```

---

## Master Notes Index

### 1. [Backend Notes](./backend-notes/README.md)
> Focus: FastAPI, Python async internals, REST API design, SQL & PostgreSQL, caching, Docker, and GCP deployment & maintenance.

| Date | Topic | Summary | Note |
| :--- | :--- | :--- | :--- |
| 2026-12-12 | LSM-Trees & SSTables: Storage and Retrieval Basics | Append-only logs, MemTables, SSTable segments, merge-sort compaction, and Bloom filters | [lsm-trees.md](./backend-notes/lsm-trees.md) |

### 2. [Agentic AI Notes](./agentic-ai-notes/README.md)
> Focus: Google ADK, LangGraph, LangChain, multi-agent orchestration, tool calling, MCP, RAG, memory, and agent evaluation.

| Date | Topic | Summary | Note |
| :--- | :--- | :--- | :--- |
| _TBD_ | _Add your first agentic AI note_ | _Short 1-line summary_ | _Link to file_ |

### 3. [AI & ML Notes](./ai-ml-notes/README.md)
> Focus: PyTorch, deep learning architectures, LLM fine-tuning (LoRA/PEFT), training mechanics, benchmarks, and inference optimization.

| Date | Topic | Summary | Note |
| :--- | :--- | :--- | :--- |
| _TBD_ | _Add your first AI/ML note_ | _Short 1-line summary_ | _Link to file_ |

---

## Daily Note Workflow

1. **Create a new markdown file** inside the relevant folder using an evergreen topic slug like `backend-notes/lsm-trees.md` or `backend-notes/b-trees.md`.
2. **Copy the template** from [`_templates/note-template.md`](https://github.com/bharathsaireddy-a/engineering-notes/blob/main/_templates/note-template.md) as a starting point.
3. **Add a row** to both the folder's `README.md` and the **Master Notes Index** above.
4. **Commit & push** — GitHub Actions automatically rebuilds and publishes the updated HTML pages:
   ```bash
   git add .
   git commit -m "notes: add <topic>"
   git push
   ```
