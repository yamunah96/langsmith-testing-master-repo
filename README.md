# 🔍 LangSmith Observability: Tracing LLM Apps from Chains to Agents

Hands-on examples of adding **LangSmith tracing, tags and metadata** to progressively more complex LLM applications, so you can debug latency, cost and quality.

## 📂 What's inside
| File | What it shows |
|---|---|
| `1_simple_llm_call.py` | Tracing a single prompt → model → parser chain |
| `2_sequential_chain.py` | Multi-step chain, with each step visible in the trace |
| `3_rag_v1.py` | Basic PDF RAG (PyPDF → splitter → OpenAI embeddings → FAISS → gpt-4o-mini) |
| `3_rag_v2.py` | `@traceable` on each pipeline step + named runs |
| `3_rag_v3.py` | One parent run for the whole pipeline, tags for setup vs query |
| `3_rag_v4.py` | Cached FAISS index on disk (hash of the PDF), so repeat runs skip re-embedding |
| `4_agent.py` | ReAct agent with DuckDuckGo search + weather tool, traced end to end |
| `5_langgraph.py` | LangGraph essay-evaluation workflow with structured scores |

## 🚀 Run
```bash
pip install -r requirements.txt
cat > .env <<'ENV'
OPENAI_API_KEY=...
LANGCHAIN_API_KEY=...
LANGCHAIN_TRACING_V2=true
LANGCHAIN_PROJECT=langsmith-testing
WEATHERSTACK_API_KEY=...   # only for 4_agent.py
ENV
python 3_rag_v4.py
```
Then open your LangSmith project to inspect the traces.

## 🛠 Tech stack
LangChain · LangGraph · LangSmith · OpenAI · FAISS · DuckDuckGo search

## 👩‍💻 Author
**Yamuna H**: Python & GenAI Educator · [GitHub](https://github.com/yamunah96) · [LinkedIn](https://www.linkedin.com/in/yamunahgowda/)
