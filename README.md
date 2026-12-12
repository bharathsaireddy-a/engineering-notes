# Engineering Notes

My daily learning journal covering **Backend Engineering**, **Agentic AI**, and **AI & Machine Learning**. Each day I document new concepts, implementation patterns, experiments, and engineering takeaways.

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
| _TBD_ | _Add your first backend note_ | _Short 1-line summary_ | _Link to file_ |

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

1. **Create a new markdown file** inside the relevant folder using `YYYY-MM-DD-topic-slug.md` (for example, `backend-notes/2026-12-12-postgres-btree-indexes.md`).
2. **Copy [`_templates/note-template.md`](./_templates/note-template.md)** as a starting point.
3. **Add a row** to both the folder's `README.md` and the **Master Notes Index** above.
4. **Commit & push**:
   ```bash
   git add .
   git commit -m "notes: add <topic>"
   git push
   ```
