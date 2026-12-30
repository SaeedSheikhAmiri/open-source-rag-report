# The Open-Source RAG Stack: A Practical Map for Startup Data

### Open-source platforms, models, licenses, and a production workflow (data checked December 30, 2026)

**By Saeed SheikhAmiri · December 2026 · Version 1.0**

[نسخهٔ فارسی](index.html) · [Web version](en.html) · [Full model list](models.txt) · [Project data](projects.csv)

---

> This report is a practical map for founders and engineers who want to turn a startup's specialized documents into a searchable, cited, evaluated knowledge base using open-source components. Every GitHub number below was read from the GitHub API on December 30, 2026. Model links and licenses were read from the Hugging Face API on the same day.

## TL;DR

| If you need... | Start with | Why |
|---|---|---|
| A complete self-hosted RAG system this week | **RAGFlow** | Best default for messy PDFs, tables and scans; chunk viewer; citations; Apache-2.0; very active |
| A RAG engine embedded inside your own product | **Haystack 3** or **LlamaIndex** | Explicit, debuggable pipelines; built-in evaluators; swap models and stores freely |
| A private chat app for a small team | **AnythingLLM** | MIT, desktop or Docker, minimal setup |
| Enterprise connectors and document permissions | **Onyx** or **Pipeshub** | 30–50+ sources; permission-aware retrieval; some features are paid |
| A visual builder with agents | **Dify** | Workflows, RAG pipelines, agents; check its license conditions |
| Questions that span many documents or need multi-hop reasoning | **LightRAG** | Graph + vector retrieval, incremental updates, MIT |
| A fully open stack you can run on-prem | Haystack + Qdrant + Docling + Qwen3-Embedding + Qwen3-Reranker + Ragas | All OSI-licensed; no data leaves your network |

**Recommended default for a startup building a product:** `Docling` (or MinerU for hard scans) → `Haystack 3` → `Qwen3-Embedding-4B` → `Qdrant` → `Qwen3-Reranker-4B` → your LLM → `Ragas` + `DeepEval` + `Langfuse`.

## 1. How this research was done

- **GitHub data:** stars, forks, last push, latest release, license and archived status were collected with the GitHub GraphQL API on **30 December 2026**.
- **Model data:** license, popularity and direct links were collected from the Hugging Face API on the same day.
- **Benchmarks and field reports:** where a claim comes from a third-party test it is linked in the text and in the Sources section.
- **Caveat:** stars measure attention, not quality. A project with 150k stars can still be the wrong tool for your data. Test candidates on 20–50 of your own worst documents before deciding.

## 2. Three layers: platform, framework, components

"RAG framework" is an overloaded term. Mixing the layers wastes evaluation time:

1. **Platforms** (RAGFlow, Dify, Onyx, AnythingLLM) ship a running system with UI, API, ingestion and citations. You configure more than you code, and you accept their architecture and upgrade path.
2. **Frameworks** (Haystack, LlamaIndex, LangChain/LangGraph, DSPy) are libraries you import. You own the service, the deployment, the logs and the evaluation.
3. **Components** are the models and infrastructure: parsers, embedding models, rerankers, LLMs, vector databases and evaluation tools.

A platform is the fastest path to a working demo. A framework stack is the fastest path to a product you can control, debug and migrate.

## 3. Ready-to-use RAG platforms

| Project | Stars | Latest release | License | Verdict |
|---|---:|---|---|---|
| [RAGFlow](https://github.com/infiniflow/ragflow) | 96.9k | v1.1.0, Dec 2026 | Apache-2.0 | Active. Strongest default for PDFs, scans and tables (DeepDoc, template chunking, chunk viewer). No per-document ACL in the open-source edition |
| [Dify](https://github.com/langgenius/dify) | 164.0k | 1.21.1, Dec 2026 | Apache-2.0 + conditions | Active. Visual builder, RAG pipelines and agents. Multi-tenant use or logo removal needs written permission |
| [AnythingLLM](https://github.com/Mintplex-Labs/anything-llm) | 69.8k | v1.21.0, Dec 2026 | MIT | Active. Simplest private document chat for a small team |
| [Onyx](https://github.com/onyx-dot-app/onyx) | 34.0k | v6.0.4, Dec 2026 | MIT core + enterprise folders | Active. 50+ connectors; permission sync and some API features are paid |
| [Open WebUI](https://github.com/open-webui/open-webui) | 162.5k | v0.14.3, Dec 2026 | Custom (BSD-style + branding clause) | Active. Excellent chat UI over models and knowledge; not a full RAG engine |
| [Khoj](https://github.com/khoj-ai/khoj) | 38.6k | 2.0.0, Dec 2026 | AGPL-3.0 | Active. Personal and team assistant with connectors; AGPL matters for SaaS |
| [PrivateGPT](https://github.com/zylon-ai/private-gpt) | 57.7k | v1.0.1, Jun 2026 | Apache-2.0 | Local and offline focus; release cadence has slowed |
| [Kotaemon](https://github.com/Cinnamon/kotaemon) | 26.0k | v0.12.0, May 2026 | Apache-2.0 | Good document-QA UI with hybrid retrieval and citations; no commits since July 2026 |
| [LightRAG](https://github.com/HKUDS/LightRAG) | 41.4k | v1.5.9rc2, Dec 2026 | MIT | Active. Graph + vector retrieval, incremental updates and deletion. Independent accuracy results are mixed, so test it against plain hybrid RAG |
| [GraphRAG](https://github.com/microsoft/graphrag) | 37.6k | v3.3.0, Oct 2026 | MIT | Microsoft has put it in maintenance mode. Global search is expensive (hundreds of thousands of tokens per question) |
| [Pipeshub](https://github.com/pipeshub-ai/pipeshub-ai) | 4.2k | v2.0.0, Dec 2026 | Apache-2.0 + enterprise folders | Newer permission-aware enterprise context layer; smaller community |
| [Cognee](https://github.com/topoteretes/cognee) | 34.3k | v1.6.21, Dec 2026 | Apache-2.0 | Active. Knowledge-graph memory layer for agents; not a document-chat product |
| [FastGPT](https://github.com/labring/FastGPT) | 30.3k | v4.18.4, Dec 2026 | Apache-2.0 + conditions | Visual builder with a large community; check license terms |
| [Quivr](https://github.com/The-Vibe-Company/quivr) | 39.7k | v2.29.1, Dec 2026 | MIT | Repositioned over time; evaluate the current product, not its old reputation |
| [MaxKB](https://github.com/1Panel-dev/MaxKB) | 23.8k | v3.0.0, Dec 2026 | GPL-3.0 | Enterprise builder; GPL matters for redistribution |
| [QAnything](https://github.com/netease-youdao/QAnything) | 14.2k | v2.0.0, 2024 | AGPL-3.0 | Stalled; last push September 2026 |

**Third-party benchmark worth knowing:** a December 2026 field test on a shared 72-question corpus reported Onyx (MIT build) at 97.2% Hit@5 and 77.8% pass rate, RAGFlow at 90.3% Hit@5 and 66.7% pass rate, with the Onyx–RAGFlow gap inside the confidence interval. RAGFlow was roughly 4× faster. Every platform silently dropped a few files, so always count indexed files after ingestion.

## 4. Frameworks

| Project | Stars | Latest release | License | Verdict |
|---|---:|---|---|---|
| [Haystack](https://github.com/deepset-ai/haystack) | 27.3k | v3.6.0, Dec 2026 | Apache-2.0 | Explicit pipelines, nine built-in evaluators, Hayhooks for REST/MCP/OpenAI-compatible serving. Best fit for a product you own |
| [LlamaIndex](https://github.com/run-llama/llama_index) | 53.4k | v0.14.26, Nov 2026 | MIT | Widest integration catalog (300+ packages); the company's commercial focus is now LlamaParse |
| [LangChain](https://github.com/langchain-ai/langchain) + [LangGraph](https://github.com/langchain-ai/langgraph) | 151.3k + 47.0k | active, Dec 2026 | MIT | Best for agentic retrieval, durable execution and human-in-the-loop. Heavier than needed for a simple RAG chain |
| [DSPy](https://github.com/stanfordnlp/dspy) | 39.7k | 3.5.1, Dec 2026 | MIT | Optimizes prompts and RAG programs against a metric; needs a labeled evaluation set |
| [txtai](https://github.com/neuml/txtai) | 13.9k | v9.16.0, Dec 2026 | Apache-2.0 | Lightweight all-in-one embeddings database, search and LLM workflows |
| [Chonkie](https://github.com/feyninc/chonkie) | 4.9k | v1.7.0, Jul 2026 | MIT | Fast, focused chunking library |
| [RAGatouille](https://github.com/AnswerDotAI/RAGatouille) | 4.0k | 0.0.9, Feb 2025 | Apache-2.0 | Late-interaction (ColBERT) retrieval; repository has been inactive since May 2025 |

## 5. Ingestion and document parsing

Parsing quality sets the ceiling for everything downstream. A table flattened into a line of numbers cannot be fixed by a better reranker.

| Project | Stars | Latest release | License | Notes |
|---|---:|---|---|---|
| [Docling](https://github.com/docling-project/docling) | 72.6k | v2.159.2, Dec 2026 | MIT | Default open choice: layout, reading order, tables, structured output, built-in chunkers |
| [MinerU](https://github.com/opendatalab/MinerU) | 89.2k | 4.5.7, Dec 2026 | AGPL-3.0 | Excellent on PDFs, scans and forms; AGPL matters if you expose it as a service |
| [Marker](https://github.com/datalab-to/marker) | 41.4k | v2.2.1, Dec 2026 | Apache-2.0 code; model weights have a $5M revenue condition | High-quality PDF to Markdown on complex layouts |
| [Unstructured](https://github.com/Unstructured-IO/unstructured) | 16.1k | 0.27.40, Dec 2026 | Apache-2.0 | Element-based API with very broad file-type coverage; hosted API uses newer models |
| [PaddleOCR](https://github.com/PaddlePaddle/PaddleOCR) | 95.2k | v3.8.0, Dec 2026 | Apache-2.0 | OCR and document structure for many languages, including Persian/Arabic script |
| [MarkItDown](https://github.com/microsoft/markitdown) | 205.5k | v0.1.10, Dec 2026 | MIT | Fast lightweight conversion; no OCR by default |

Rule of thumb: try Docling first, add MinerU or PaddleOCR-VL for pages that fail, and keep the original page and bounding boxes for citations.

## 6. Models: embeddings, rerankers, LLMs, OCR and speech

All links below point to Hugging Face. The complete copyable list (100 models, one per line, with license and link) lives in [models.txt](models.txt).

### 6.1 Embedding models

| Model | Params | License | Link |
|---|---|---|---|
| Qwen3-Embedding-0.6B | 0.6B | Apache-2.0 | https://huggingface.co/Qwen/Qwen3-Embedding-0.6B |
| Qwen3-Embedding-4B | 4B | Apache-2.0 | https://huggingface.co/Qwen/Qwen3-Embedding-4B |
| Qwen3-Embedding-8B | 8B | Apache-2.0 | https://huggingface.co/Qwen/Qwen3-Embedding-8B |
| BGE-M3 | 568M | MIT | https://huggingface.co/BAAI/bge-m3 |
| multilingual-e5-small / base / large-instruct | 118M–560M | MIT | https://huggingface.co/intfloat/multilingual-e5-base |
| gte-multilingual-base | 305M | Apache-2.0 | https://huggingface.co/Alibaba-NLP/gte-multilingual-base |
| harrier-oss-v1-0.6b / 27b | 0.6B / 27B | MIT | https://huggingface.co/microsoft/harrier-oss-v1-27b |
| granite-embedding-97m / 311m-multilingual-r2 | 97M / 311M | Apache-2.0 | https://huggingface.co/ibm-granite/granite-embedding-97m-multilingual-r2 |
| Qwen3-VL-Embedding-2B / 8B (multimodal) | 2B / 8B | Apache-2.0 | https://huggingface.co/Qwen/Qwen3-VL-Embedding-2B |
| ColPali v1.3, ColQwen2.5 v0.2 (page images) | 3B | MIT | https://huggingface.co/vidore/colpali-v1.3 |

Notes: Qwen3-Embedding-8B is the highest-scoring Apache-2.0 multilingual embedder on MTEB(Multilingual, v2) at 70.58; harrier-oss-v1-27b reports 74.27 under MIT but is much larger. BGE-M3 outputs dense, sparse and multi-vector representations from one model, which makes hybrid retrieval straightforward. Jina embedding models are CC BY-NC 4.0 and were excluded from the open-commercial list.

### 6.2 Rerankers

| Model | Params | License | Link |
|---|---|---|---|
| Qwen3-Reranker-0.6B / 4B / 8B | 0.6B–8B | Apache-2.0 | https://huggingface.co/Qwen/Qwen3-Reranker-4B |
| Qwen3-VL-Reranker-2B / 8B | 2B / 8B | Apache-2.0 | https://huggingface.co/Qwen/Qwen3-VL-Reranker-2B |
| bge-reranker-v2-m3 | 568M | Apache-2.0 | https://huggingface.co/BAAI/bge-reranker-v2-m3 |
| gte-multilingual-reranker-base | 306M | Apache-2.0 | https://huggingface.co/Alibaba-NLP/gte-multilingual-reranker-base |
| mxbai-rerank-large-v2 | 1.5B | Apache-2.0 | https://huggingface.co/mixedbread-ai/mxbai-rerank-large-v2 |
| zerank-2-reranker | - | Apache-2.0 | https://huggingface.co/zeroentropy/zerank-2-reranker |

A reranker reads the query and each candidate together and is usually the single largest quality gain after hybrid retrieval. Retrieve 50–100 candidates, rerank, keep 5–10. In a financial-QA study cited in 2026, reranking over hybrid search raised Recall@5 from 0.695 to 0.816.

### 6.3 Open-weight LLMs for generation

| Model | Size | License | Link |
|---|---|---|---|
| Qwen4-35B-A3B | 35B total, 3B active | Apache-2.0 | https://huggingface.co/Qwen/Qwen4-35B-A3B |
| Qwen3.8-27B | 27B | Apache-2.0 | https://huggingface.co/Qwen/Qwen3.8-27B |
| Qwen3.6-35B-A3B | 35B-A3B | Apache-2.0 | https://huggingface.co/Qwen/Qwen3.6-35B-A3B |
| Qwen3.5-9B / 4B | 9B / 4B | Apache-2.0 | https://huggingface.co/Qwen/Qwen3.5-9B |
| Qwen3-4B-Instruct-2507 | 4B | Apache-2.0 | https://huggingface.co/Qwen/Qwen3-4B-Instruct-2507 |
| DeepSeek-V4.1-Flash | - | MIT | https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash |
| DeepSeek-V4-Pro | - | MIT | https://huggingface.co/deepseek-ai/DeepSeek-V4-Pro |
| DeepSeek-V3.2 | 685B | MIT | https://huggingface.co/deepseek-ai/DeepSeek-V3.2 |
| DeepSeek-R1 | 671B | MIT | https://huggingface.co/deepseek-ai/DeepSeek-R1 |
| GLM-5.3-Flash | - | MIT | https://huggingface.co/zai-org/GLM-5.3-Flash |
| GLM-4.7-Flash / GLM-4.7 | - | MIT | https://huggingface.co/zai-org/GLM-4.7 |
| gpt-oss-120b / 20b | 120B / 20B | Apache-2.0 | https://huggingface.co/openai/gpt-oss-120b |
| gemma-4-31B-it / 26B-A4B-it / 12B-it / E4B-it | 4B–31B | Apache-2.0 | https://huggingface.co/google/gemma-4-31B-it |
| Ministral-3-14B-Instruct-2512 | 14B | Apache-2.0 | https://huggingface.co/mistralai/Ministral-3-14B-Instruct-2512 |
| granite-4.2-3b / 8b / 30b | 3B–30B | Apache-2.0 | https://huggingface.co/ibm-granite/granite-4.2-8b |
| Olmo-3-7B-Instruct / Think | 7B | Apache-2.0 | https://huggingface.co/allenai/Olmo-3-7B-Instruct |
| MiniCPM5-2B / 15B-A2.5B | 2B / 15B-A2.5B | Apache-2.0 | https://huggingface.co/openbmb/MiniCPM5-2B |
| ERNIE-4.5-21B-A3B-Thinking | 21B-A3B | Apache-2.0 | https://huggingface.co/baidu/ERNIE-4.5-21B-A3B-Thinking |
| MiMo-V2.6-Flash-RL / MiMo-V2.5-Pro | - | MIT | https://huggingface.co/XiaomiMiMo/MiMo-V2.6-Flash-RL |
| Step-3.7-Flash | - | Apache-2.0 | https://huggingface.co/stepfun-ai/Step-3.7-Flash |

Open-weight models with custom licenses (free to use, but not OSI-approved; read before building a SaaS on them): Kimi-K3, MiniMax-M3, GLM-5.4, GLM-5.3, NVIDIA Nemotron 3 Super, Mistral-Large-4-1T-A52B, Tencent Hy4-flash, the Llama 3.x/4 family, EmbeddingGemma-300m, Chandra-OCR-2 and Surya-OCR-2.5 (OpenRAIL), and NVIDIA Nemotron-Parse-2.0 (OpenMDW-1.1).

### 6.4 OCR and document-parsing models

| Model | License | Link |
|---|---|---|
| granite-docling-258M / granite-docling-v2-2b | Apache-2.0 | https://huggingface.co/ibm-granite/granite-docling-v2-2b |
| olmOCR-2-7B-1025 | Apache-2.0 | https://huggingface.co/allenai/olmOCR-2-7B-1025 |
| PaddleOCR-VL-1.8 / 1.6 | Apache-2.0 | https://huggingface.co/PaddlePaddle/PaddleOCR-VL-1.8 |
| DeepSeek-OCR | MIT | https://huggingface.co/deepseek-ai/DeepSeek-OCR |
| GLM-OCR | MIT | https://huggingface.co/zai-org/GLM-OCR |
| MiniCPM-OCR-1.0 | Apache-2.0 | https://huggingface.co/openbmb/MiniCPM-OCR-1.0 |
| Unlimited-OCR | MIT | https://huggingface.co/baidu/Unlimited-OCR |
| GOT-OCR-2.0-hf | Apache-2.0 | https://huggingface.co/stepfun-ai/GOT-OCR-2.0-hf |
| docling-layout-heron / docling-models | Apache-2.0 / CDLA-Permissive-2.0 | https://huggingface.co/docling-project/docling-layout-heron |

### 6.5 Speech recognition (for audio and video data)

| Model | License | Link |
|---|---|---|
| whisper-large-v3 / whisper-large-v3-turbo | Apache-2.0 / MIT | https://huggingface.co/openai/whisper-large-v3-turbo |
| Qwen3-ASR-1.7B / 0.6B | Apache-2.0 | https://huggingface.co/Qwen/Qwen3-ASR-1.7B |
| parakeet-tdt-0.6b-v3 | CC-BY-4.0 | https://huggingface.co/nvidia/parakeet-tdt-0.6b-v3 |
| VibeVoice-ASR | MIT | https://huggingface.co/microsoft/VibeVoice-ASR |
| Voxtral-Mini-3B-2507 | Apache-2.0 | https://huggingface.co/mistralai/Voxtral-Mini-3B-2507 |

## 7. Evaluation, observability and vector databases

| Project | Stars | License | Best for |
|---|---:|---|---|
| [Ragas](https://github.com/vibrantlabsai/ragas) | 16.7k | Apache-2.0 | Offline RAG metrics (Context Precision/Recall, Faithfulness, Answer Relevancy) and synthetic test-set generation |
| [DeepEval](https://github.com/confident-ai/deepeval) | 20.5k | Apache-2.0 | Pytest-style tests with thresholds in CI |
| [Langfuse](https://github.com/langfuse/langfuse) | 39.2k | MIT core | Tracing, prompt management and LLM-as-judge on real traffic |
| [Arize Phoenix](https://github.com/Arize-ai/phoenix) | 12.9k | Elastic License 2.0 (source-available) | OpenTelemetry tracing and evaluation on production traces |
| [Opik](https://github.com/comet-ml/opik) | 23.7k | Apache-2.0 | Fully open tracing and evaluation alternative to Langfuse/Phoenix |
| [TruLens](https://github.com/truera/trulens) | 3.7k | MIT | Quick RAG triad dashboard |
| [Promptfoo](https://github.com/promptfoo/promptfoo) | 29.0k | MIT | YAML-driven prompt and model tests in CI |
| [Qdrant](https://github.com/qdrant/qdrant) | 36.2k | Apache-2.0 | Default vector DB: hybrid search, metadata filters, simple operations |
| [pgvector](https://github.com/pgvector/pgvector) | 24.2k | PostgreSQL license | Teams already running Postgres |
| [Milvus](https://github.com/milvus-io/milvus) | 47.0k | Apache-2.0 | Very large scale |
| [Weaviate](https://github.com/weaviate/weaviate) | 17.0k | BSD-3-Clause | Native hybrid search |
| [LanceDB](https://github.com/lancedb/lancedb) | 12.2k | Apache-2.0 | Embedded, columnar vector store |
| [Chroma](https://github.com/chroma-core/chroma) | 30.0k | Apache-2.0 | Prototypes and small collections |

Start with a dozen hand-written test cases in DeepEval and a Ragas run over your golden set. Add Langfuse or Phoenix when real users arrive.

## 8. Archived projects, stalled projects and license traps

**Archived:** [Verba](https://github.com/weaviate/Verba) (archived), [Cognita](https://github.com/truefoundry/cognita) (archived), [airweave](https://github.com/airweave-ai/airweave) (archived), [Flowise](https://github.com/FlowiseAI/Flowise) (archived August 2026). Do not build on them.

**Stalled or in maintenance:** [R2R](https://github.com/ehl-markets/R2R) (no push since November 2025, last release June 2025), [RAGatouille](https://github.com/AnswerDotAI/RAGatouille) (May 2025), [QAnything](https://github.com/netease-youdao/QAnything) (release 2024), [Kotaemon](https://github.com/Cinnamon/kotaemon) (no commits since July 2026), [Microsoft GraphRAG](https://github.com/microsoft/graphrag) (maintenance mode).

**License traps:**

- **Dify** — Apache-2.0 with added conditions: multi-tenant operation or removing the logo needs permission.
- **Onyx** — MIT core, but enterprise folders and permission sync are paid; license checks are on by default in recent versions.
- **FastGPT** — Apache-2.0 with additional conditions.
- **Open WebUI** — custom license with a branding clause, not plain BSD.
- **n8n** — Sustainable Use License (fair-code): free for internal use, not for resale.
- **AGPL-3.0** — MinerU, Khoj, QAnything, MaxKB (GPL): if you offer the software as a network service, you may have to publish your modifications. Use Docling, PaddleOCR or PaddleOCR-VL instead if this is a concern.
- **Marker** — code is Apache-2.0, but its model weights require a commercial license above $5M revenue.
- **Jina models** — jina-embeddings-v3/v4 and jina-reranker-v2/v3 are CC BY-NC 4.0, not free for commercial use. They are not in the open list.
- **Gemma / Llama** — EmbeddingGemma-300m uses Gemma Terms and Llama 3.x/4 use the Llama Community License; Gemma 4 models in this report are Apache-2.0 per their Hugging Face model cards.
- **Telemetry** — several frameworks report usage by default. For private deployments set `HAYSTACK_TELEMETRY_ENABLED=False`, `RAGAS_DO_NOT_TRACK=true`, `DEEPEVAL_TELEMETRY_OPT_OUT=1`, `PHOENIX_TELEMETRY_ENABLED=false`, `PROMPTFOO_DISABLE_TELEMETRY=1`.

## 9. New in 2026 worth watching

| Project | Stars | Note |
|---|---:|---|
| [Serviette](https://github.com/pathwaycom/serviette) | 58.5k | No-code RAG server that keeps answers in sync with documents; works with 8 vector databases; MIT |
| [PageIndex](https://github.com/VectifyAI/PageIndex) | 41.4k | Vectorless, reasoning-based document index (tree of contents); MIT; good for long structured documents |
| [RAG-Anything](https://github.com/HKUDS/RAG-Anything) | 25.9k | All-in-one multimodal RAG; MIT |
| [LEANN](https://github.com/StarTrail-org/LEANN) | 13.9k | MLSys 2026 best paper; claims 97% storage savings for private RAG; MIT |
| [Graphify](https://github.com/Graphify-Labs/graphify) | 166.8k | Turns codebases, docs, schemas and PDFs into a knowledge graph for coding agents; Apache-2.0; created April 2026 |
| [llmware](https://github.com/llmware-ai/llmware) | 14.8k | Enterprise RAG pipelines built around small specialized models; Apache-2.0 |
| [HippoRAG](https://github.com/OSU-NLP-Group/HippoRAG) | 4.2k | Research code for multi-hop retrieval; strong benchmark results but alpha packaging |

## 10. The complete workflow for specialized startup data

```
Ingest -> Parse -> Normalize -> Chunk -> Embed -> Hybrid Index
       -> Retrieve (top 50-100) -> Rerank (top 5-10) -> Generate + Citations
       -> Evaluate / Trace -> Feedback -> Re-index
```

### Step 0 — Build a golden set first

Write 50–100 real questions from your domain, each with the correct answer and the chunk or page that proves it. Add questions the corpus cannot answer. Record a no-retrieval baseline: in one public benchmark, the answer model without retrieval passed only 5.6% of questions. Without this set you cannot compare models, chunking or prompts.

### Step 1 — Ingest and parse

- PDF, Word, Excel, scans: RAGFlow DeepDoc or Docling. Hard scans and forms: MinerU or PaddleOCR-VL.
- Enterprise sources (Drive, Notion, Slack, Confluence, Jira): Onyx, Pipeshub or your own connectors.
- Keep metadata: source, page, section, date, department, ACL, version. Plan deletion and deduplication from day one.
- Count indexed files after every ingest and compare with the source count; every platform in the December 2026 benchmark silently dropped a few files.

### Step 2 — Normalize

For Persian: normalize Arabic yeh/kaf to Persian, half-spaces (ZWNJ), Persian and Arabic digits, diacritics and punctuation. Keep the raw text untouched for citations.

### Step 3 — Chunk

- Structure-aware chunks based on heading paths, not blind fixed windows.
- Keep tables whole; never split a table mid-row.
- 256–512 tokens with 10–20% overlap as a starting point.
- For forms, repeat the record identifier (contract number, claim ID) in every chunk; a heading chunker otherwise separates a vessel name from its claim number.
- Add contextual retrieval (one LLM call per chunk to situate it in the document) only after measuring the cheap baseline of title and heading prefixes; in a 2026 study its gain over a strong hybrid retriever was small.

### Step 4 — Embed and index

Qwen3-Embedding-4B (or BGE-M3 for dense + sparse from one model) into Qdrant or pgvector. Store dense and sparse vectors, metadata and filters. Record the embedding model version with the index; changing it means re-embedding everything.

### Step 5 — Retrieve and rerank

Hybrid search (dense + BM25/sparse) merged with reciprocal rank fusion, top 50–100 candidates, then a cross-encoder reranker (Qwen3-Reranker-4B or bge-reranker-v2-m3) down to 5–10. Reranking adds latency, so measure p50 and p95.

### Step 6 — Generate with citations

Low temperature, mandatory citations, explicit instruction to say "I don't know" when the sources do not contain the answer, and structured JSON output for your product. Keep retrieved chunk IDs alongside the answer so every claim can be traced back to a page.

### Step 7 — Evaluate and observe

- Retrieval: Recall@k, Hit@k, MRR, nDCG.
- Generation: Faithfulness, Answer Relevancy, pass rate.
- Operations: p50/p95 latency, cost per query, retrieval miss rate, "I don't know" rate.
- Tools: Ragas and DeepEval offline and in CI; Langfuse, Phoenix or Opik for live traces; human review of a sample every week.

### Step 8 — Operate

Incremental indexing, content-hash upserts, deletion, caching, a chunk viewer for human review, user feedback capture, and versioned re-indexing when the embedding model or chunker changes.

### Only if the baseline fails

- Whole-corpus and thematic questions: LightRAG, or Microsoft GraphRAG global search on a static corpus.
- Multi-hop questions: HippoRAG 2 (research) or LightRAG.
- Multimodal documents: RAG-Anything, ColPali/ColQwen page-image retrieval, or Qwen3-VL-Embedding.
- Agentic retrieval: LangGraph with human-in-the-loop interrupts.
- Long single documents: RAPTOR-style summaries in a maintained implementation.

## 11. Recommended stacks

**A. Fast path (1–2 weeks).** RAGFlow in Docker with an OpenAI-compatible model endpoint or vLLM. You get a UI, API, chunk review and citations. Add a Persian normalization step before ingestion.

**B. Product stack (recommended).** Docling or MinerU parser + Haystack 3 + Qwen3-Embedding-4B + Qdrant + Qwen3-Reranker-4B + vLLM (Qwen4-35B-A3B, Qwen3.8-27B, DeepSeek-V4.1-Flash or gpt-oss-120b) + Ragas/DeepEval + Opik or Langfuse + FastAPI/Hayhooks. Every layer is open source and replaceable.

**C. Enterprise permission-aware.** Onyx or Pipeshub if you need connectors and per-document permissions; otherwise RAGFlow plus your own ACL filter layer, because the open-source RAGFlow has dataset-level sharing, not per-document ACLs.

**D. Graph or multimodal (after the baseline).** LightRAG for knowledge-graph retrieval, RAG-Anything or ColPali for page images. Run it against the same golden set as plain hybrid RAG and keep it only if it wins beyond noise.

## 12. Persian-specific notes

- The Persian RAG GitHub ecosystem is small. [sadrmanesh/persian-rag](https://github.com/sadrmanesh/persian-rag) (2 stars, MIT, v0.5.0, November 2026) is the most structured toolkit: Persian normalization, PDF and DOCX loaders, reversal repair for visually ordered PDF text, BM25 + dense hybrid retrieval, BGE reranker and citations. Use it as a reference implementation, not a hard dependency.
- Embedding choices to test: Qwen3-Embedding-4B/8B, BGE-M3, multilingual-e5-base/large, harrier-oss-v1. On MIRACL fa dev, multilingual-e5-base reached 0.7657 nDCG@10 versus 0.7461 for e5-small in the persian-rag benchmarks.
- Reranking choices: Qwen3-Reranker-4B, bge-reranker-v2-m3, gte-multilingual-reranker-base.
- Evaluate on MIRACL-fa and PQuAD, then on your own golden set. Public scores do not replace in-domain evaluation.
- Test groups: formal vs colloquial wording, half-spaces, digits and versions, product names in Latin script inside Persian text, negation ("allowed" vs "not allowed"), and multi-part questions.
- Parsing: Persian PDFs are often right-to-left and can come out in reversed visual order; detect and repair, or use PaddleOCR-VL / MinerU which handle layout better.

## 13. Final recommendation

If you need a working system this week, deploy **RAGFlow**. If RAG is going to be a core part of your product, build on **Haystack 3 + Qdrant + Qwen3-Embedding-4B + Qwen3-Reranker-4B + Docling**, with **Ragas, DeepEval and Langfuse/Opik** from day one. Your golden set and evaluation loop will decide more of your final quality than the choice between frameworks.

## Sources

- GitHub API data for all repositories, collected 30 December 2026.
- Hugging Face API model cards and licenses, collected 30 December 2026.
- RAG framework comparison, VDF AI, October 2026: https://vdf.ai/blog/best-rag-frameworks/
- Library vs server comparison, MenuAgentic, September 2026: https://menuagentic.com/blogs/llamaindex-vs-haystack-vs-ragflow-vs-r2r/
- Onyx vs RAGFlow vs Dify vs AnythingLLM field test, prasad.tech, September 2026: https://prasad.tech/blog/knowledge-layer-connecting-ai-to-company-docs/
- Open-source RAG platforms comparison, DeployOpen: https://deployopen.com/comparisons/private-ai/compared/open-source-rag-platforms-compared
- Document parsing comparison (Docling, Marker, MinerU, Unstructured), revisit.tech, November 2026: https://revisit.tech/blog/document-parsing-for-rag-in-2026-revisit-docling-unstructured-and-marker-before-you-feed-another-pdf-to-your-ai-pipeline/
- 14-parser RAG benchmark, Jimmy Nguyen, November 2026: https://jimmytoan.com/technology/pdf-parsers-rag-answers
- Contextual retrieval and late chunking, Balazs Csorba, October 2026: https://balazscsorba.com/blog/contextual-retrieval-late-chunking
- Upgrade the retriever first (arXiv 2603.23533), 2026: https://arxiv.org/html/2603.23533
- LightRAG vs GraphRAG vs HippoRAG, Ivan Bardak, December 2026: https://bardak.ai/posts/lightrag-vs-graphrag
- RAG evaluation tools compared, Metarix, November 2026: https://metarix.io/rag-evaluation-tools
- Best embedding models, The AI Rankings, December 2026: https://theairankings.com/best-embedding-models/
- persian-rag documentation and benchmarks: https://sadrmanesh.github.io/persian-rag/
- Persian RAG community tutorial with BGE-M3 and Qdrant: https://github.com/Hamed-Adham/Tutorial_RAG_project
