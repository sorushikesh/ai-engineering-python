# AI Engineering with Python

![Python 3.13+](https://img.shields.io/badge/python-3.13%2B-3776AB?logo=python&logoColor=white)
![uv](https://img.shields.io/badge/deps-uv-DE5FE9)
![Amazon Bedrock](https://img.shields.io/badge/LLMs-Amazon%20Bedrock-FF9900)
![LangChain](https://img.shields.io/badge/agents-LangChain%20%C2%B7%20LangGraph-1C3C3C)
![Langfuse](https://img.shields.io/badge/observability-Langfuse-0A60FF)
![PyTorch](https://img.shields.io/badge/models-PyTorch-EE4C2C?logo=pytorch&logoColor=white)

**Stack:** Python 3.13+ · uv · Flask · Pydantic · MongoDB · boto3 · LangChain · LangGraph · Langfuse · Strands Agents · MCP · A2A · Playwright · scikit-learn · PyTorch · Hugging Face · Amazon Bedrock · Bedrock AgentCore · SageMaker AI


## Roadmap

### Part 1 · Building with LLMs and agents

| #  | Topic | Project step in payment-flow-python | Status |
|----|-------|-------------------------------------|--------|
| 1  | [LLM Fundamentals](./notes/01-llm-fundamentals.md) | Model scorecard on turning plain text into payment fields, traced in Langfuse | ⬜ |
| 2  | [Calling LLMs and Prompt Engineering](./notes/02-llm-calls-python.md) | LLM client and the `ask` command | ⬜ |
| 3  | [LangChain Essentials](./notes/03-langchain.md) | `ask` rebuilt with LangChain, compared with the plain client | ⬜ |
| 4  | [Multimodal and Document AI](./notes/04-multimodal-documents.md) | Payments from invoice PDFs and screenshots | ⬜ |
| 5  | [Retrieval-Augmented Generation](./notes/05-rag.md) | Explaining status and reason codes, with sources | ⬜ |
| 6  | [Data Agents and Natural-Language Queries](./notes/06-data-agents.md) | Questions about payment history in plain language | ⬜ |
| 7  | [Tool Calling and MCP](./notes/07-tools-mcp.md) | MCP server exposing build, submit, track and show | ⬜ |
| 8  | [AI Agents with LangGraph](./notes/08-agents-langgraph.md) | Follow-up agent in LangGraph, first full demo | ⬜ |
| 9  | [Computer-Use, Browser and Coding Agents](./notes/09-computer-use-agents.md) | Status from a mock bank portal with no API | ⬜ |
| 10 | [Multi-Agent Systems and A2A](./notes/10-multi-agent-a2a.md) | Intake, tracking and explainer agents over A2A | ⬜ |
| 11 | [Evals and Observability with Langfuse](./notes/11-evals-observability-langfuse.md) | Langfuse tracing, prompt management and evals in CI | ⬜ |
| 12 | [Security, Safety and Governance](./notes/12-security-governance.md) | Guardrails and attack suite | ⬜ |
| 13 | [Open-Weight Models and Model Gateways](./notes/13-open-models-gateways.md) | Model gateway with routing and fallbacks | ⬜ |
| 14 | [Production Architecture](./notes/14-production.md) | Event-driven deployment on AWS | ⬜ |
| 15 | [Capstone: GenAI v1.0](./notes/15-genai-capstone.md) | Architecture docs, cost report, demo | ⬜ |

### Part 2 · Building your own models

| #  | Topic | Project step in payment-flow-python | Status |
|----|-------|-------------------------------------|--------|
| 16 | [ML Foundations](./notes/16-ml-foundations.md) | Baseline models on payment data with scikit-learn | ⬜ |
| 17 | [Tabular ML, Fraud and Anomalies](./notes/17-tabular-ml.md) | Payment failure predictor and anomaly detector, explained with SHAP | ⬜ |
| 18 | [Deep Learning with PyTorch](./notes/18-deep-learning-pytorch.md) | PyTorch request classifier and an autoencoder for unusual payments | ⬜ |
| 19 | [Transformers and LLMs from Scratch](./notes/19-transformers-from-scratch.md) | A tiny GPT trained on synthetic payment text | ⬜ |
| 20 | [Fine-Tuning and Aligning LLMs](./notes/20-fine-tuning-llms.md) | A small model fine-tuned to turn plain text into payment JSON, against prompt-only | ⬜ |
| 21 | [MLOps: From Training to Serving](./notes/21-mlops.md) | MLflow tracking, the fine-tuned model served behind the gateway, drift monitoring | ⬜ |
| 22 | [Capstone: Your Own Models v2.0](./notes/22-ml-capstone.md) | Own models next to the LLMs, with a cost and quality report | ⬜ |

⬜ not started · 🟨 in progress · ✅ done (notes written, labs done, and the project's `topic-NN` tag cut)

**Langfuse runs through the whole path.** It's set up in topic 1, and from then on every lab and project step is traced there: cost, latency, prompts and scores. Topic 11 goes deep on evals; topics 20 to 22 use it again to compare your own models with the LLMs. Topics 16 to 19 make no LLM calls, so they track experiments in MLflow and TensorBoard instead.

Part 1 topics 4, 5 and 7 can be done in any order. Electives (6, 9 and 13, dashed) can be picked up any time after their prerequisites. Part 2 follows Part 1, but topics 16 to 18 can also be studied alongside it.

```mermaid
flowchart LR
    subgraph genai["Part 1 · Building with LLMs and agents"]
        M1["1 · Fundamentals"] --> M2["2 · Calling LLMs"]
        M2 --> M3["3 · LangChain"]
        M3 --> M4["4 · Multimodal"]
        M3 --> M5["5 · RAG"]
        M3 --> M6["6 · Data agents"]
        M3 --> M7["7 · Tools and MCP"]
        M2 --> M13["13 · Open models and gateways"]
        M4 --> M8["8 · Agents with LangGraph"]
        M5 --> M8
        M7 --> M8
        M8 --> M9["9 · Computer-use agents"]
        M8 --> M10["10 · Multi-agent and A2A"]
        M8 --> M11["11 · Evals with Langfuse"]
        M11 --> M12["12 · Security"]
        M10 --> M14["14 · Production"]
        M12 --> M14
        M14 --> M15["15 · GenAI capstone"]
    end
    subgraph ml["Part 2 · Building your own models"]
        M16["16 · ML foundations"] --> M17["17 · Tabular ML"]
        M16 --> M18["18 · Deep learning"]
        M18 --> M19["19 · Transformers from scratch"]
        M19 --> M20["20 · Fine-tuning LLMs"]
        M17 --> M21["21 · MLOps"]
        M20 --> M21
        M21 --> M22["22 · ML capstone"]
    end
    M15 --> M22
    M13 -.-> M21
    classDef elective stroke-dasharray: 5 5
    class M6,M9,M13 elective
```

## Part 1 · Building with LLMs and agents

### 1. [LLM Fundamentals](./notes/01-llm-fundamentals.md)
*Goal: understand what an LLM call costs and why it behaves the way it does, before writing any agent code.*

- Tokens and tokenisation; input, output and cached-token pricing; counting tokens before sending a request
- Context window, prompt caching and what invalidates a cache
- Sampling: temperature, top-p, max tokens, stop sequences, and why the same prompt can give different answers
- Reasoning (extended thinking) models, and when the extra tokens pay off
- Embeddings and similarity (cosine, dot product); embedding dimensions versus storage cost
- Hallucination and grounding
- Amazon Bedrock: model families, regions, cross-region inference profiles (geographic and global) and what they mean for data residency, on-demand versus batch inference, service quotas
- Langfuse from day one: running it locally with Docker Compose, the core ideas (traces, observations, sessions, scores), and seeing tokens, cost and latency for every call

**Libraries:** boto3 · Typer · Rich · PyYAML · langfuse

**Labs**
- Langfuse running locally, with a first Bedrock call traced
- Token counting and cost per request across three models, checked against Langfuse's cost view
- The same prompt at different temperatures, 20 runs each
- Embedding similarity on a handful of sentences, with a 2-D plot
- Prompt caching: cost and latency with and without a cache hit


### 2. [Calling LLMs and Prompt Engineering](./notes/02-llm-calls-python.md)
*Goal: call a model reliably from Python and get back data the rest of the code can trust.*

- Raw calls with boto3: the Converse and ConverseStream APIs, system prompts, inference parameters
- Errors and throttling: `ThrottlingException`, botocore retry modes, timeouts
- Streaming, async calls (boto3 is synchronous, so a thread pool or aioboto3) and retries
- Prompt caching with `cachePoint` blocks; batch inference for offline jobs
- The Anthropic SDK on Bedrock (`AnthropicBedrock`) and PydanticAI: what a framework adds and what it hides
- Structured output: Bedrock structured outputs (a JSON schema in `outputConfig.textFormat`, or strict tool use), with Pydantic validation still at the boundary
- Prompt engineering: system prompts, few-shot examples, XML tags for structure, chain-of-thought and when to ask for reasoning, prompt templates
- Prompt versioning and testing prompts against a fixed set of inputs
- Tracing plain SDK code in Langfuse with the `@observe` decorator; keeping prompts in Langfuse prompt management instead of in code

**Libraries:** boto3 · anthropic · pydantic-ai · Pydantic · langfuse

**Labs**
- One task through three clients: raw Converse, the Anthropic SDK, PydanticAI
- Structured output that fails validation on purpose, and how each client reports it
- Retries against a mocked throttling error
- Prompt versions compared on the same 20 inputs as a Langfuse dataset experiment


### 3. [LangChain Essentials](./notes/03-langchain.md)
*Goal: know what LangChain gives you on top of a plain SDK, and use it where it pays off.*

- How LangChain is organised in v1: `langchain` as the high-level API, `langchain-core` for the shared interfaces, provider packages such as `langchain-aws`, and `langchain-classic` for older chains
- LangChain and LangGraph: LangGraph is the low-level runtime, LangChain the high-level API built on it
- Chat models: `init_chat_model`, `ChatBedrockConverse`, messages, and standard content blocks that work across providers
- Prompt templates, output parsers, and `with_structured_output` with Pydantic models
- Runnables and LCEL: composing steps with `|`, `invoke`, `batch` and `stream`, fallbacks and retries
- Tools with `@tool`, and `create_agent`: the standard agent in v1, running on LangGraph
- Middleware for `create_agent`: human-in-the-loop, summarisation, PII handling, and writing your own
- Callbacks, and tracing every chain and agent in Langfuse with its LangChain `CallbackHandler`
- When LangChain helps, and when plain SDK code is simpler

**Libraries:** langchain · langchain-core · langchain-aws · langchain-mongodb · langfuse

**Labs**
- The same task in plain Converse and in LangChain: lines of code, control and readability, and both traces side by side in Langfuse
- A structured-output chain with a fallback model
- A first `create_agent` with two tools and human-in-the-loop middleware


### 4. [Multimodal and Document AI](./notes/04-multimodal-documents.md)
*Goal: get reliable data out of PDFs, screenshots and images, and know when a model is the right tool for it.*

- Images and documents in the Converse API (image and document content blocks); how pages and images turn into tokens and cost
- OCR and layout-aware extraction: Amazon Textract (`AnalyzeDocument` with queries) and Bedrock Data Automation
- Screenshots and phone photos: cropping, glare, skew; cleaning images before extraction
- Vision-language extraction versus OCR followed by an LLM; multi-page documents
- LangChain document loaders for PDFs and images
- When not to use a model: structured messages such as MT103 and ISO 20022 XML are parsed by code
- Field checks and routing low-confidence results to a person
- Images and documents in Langfuse traces, with extraction accuracy recorded as a score

**Libraries:** boto3 · pypdf · pdfplumber · Pillow · OpenCV · schwifty · langchain-community · langfuse

**Labs**
- The same 10 documents extracted three ways (Claude vision, Textract, Bedrock Data Automation), with accuracy and cost per document compared in Langfuse
- Image clean-up before extraction: does it help, and by how much?


### 5. [Retrieval-Augmented Generation (RAG)](./notes/05-rag.md)
*Goal: answer questions from documents with sources, and prove retrieval quality with numbers.*

- RAG pipeline: ingest, parse, chunk, embed, store, retrieve, generate
- Loading and parsing documents (PDF, HTML, Word, spreadsheets), keeping section and rule structure
- Chunking strategies: fixed size, recursive, structure-aware, semantic; chunk size versus recall
- Embeddings on Bedrock: Amazon Titan Text Embeddings V2, Cohere Embed v4, Amazon Nova embeddings
- Vector store: MongoDB Vector Search, run locally with the `mongodb-atlas-local` image and in the cloud on MongoDB Atlas; vector indexes with filter fields; Amazon OpenSearch Serverless and Amazon S3 Vectors as comparison points
- RAG with LangChain (retrievers, `MongoDBAtlasVectorSearch`) and with LlamaIndex, compared with a plain implementation
- Managed option: Bedrock Knowledge Bases, and when building the pipeline yourself is worth it
- Better retrieval: hybrid search (full-text `$search` and `$vectorSearch` combined with `$rankFusion`), pre-filters (source, effective date), query rewriting, contextual retrieval, reranking with Bedrock rerank models
- Agentic RAG: letting an agent decide when and what to retrieve
- Grounded answers: citations, and saying "not in the documents" instead of guessing
- Measuring quality: recall@k and MRR for retrieval; faithfulness and answer relevance for generation
- Tracing retrieval in Langfuse: which chunks came back for each question, and faithfulness scores on each answer; golden questions kept as a Langfuse dataset

**Libraries:** langchain · langchain-mongodb · LlamaIndex · pymongo · Ragas · langfuse

**Labs**
- RAG from scratch in under 150 lines, without a framework
- The same pipeline in LangChain and in LlamaIndex
- Chunking strategies compared on the same golden questions, as Langfuse experiments
- Hybrid search vs vector-only, with and without reranking


### 6. [Data Agents and Natural-Language Queries](./notes/06-data-agents.md) · *elective*
*Goal: answer questions over business data safely, with a query a person can check.*

- Why vector search is the wrong tool for numbers; turning questions into MongoDB aggregation pipelines, and the failure modes (wrong field paths, invented fields, unwinding arrays wrongly, vague business terms)
- Schema context: sample documents, field descriptions, a business glossary
- Safe execution: a read-only database user, an allow-list of pipeline stages (no `$out`, `$merge` or server-side JavaScript), `maxTimeMS`, result limits
- Self-correction: run the pipeline, read the error, fix it; ask a clarifying question when the request is ambiguous
- Evaluation by execution accuracy against a set of reference pipelines
- Answers as tables and charts; heavier analysis in a sandboxed code interpreter
- Comparison: text-to-SQL with LangChain's SQL tools, and when a relational store would make this easier
- Every generated pipeline and its result traced in Langfuse, with execution accuracy as a score

**Libraries:** pymongo · pandas · Plotly · langchain · langfuse

**Labs**
- Question-to-pipeline on a sample dataset, scored by execution accuracy
- The same questions as text-to-SQL on PostgreSQL, for comparison


### 7. [Tool Calling and MCP](./notes/07-tools-mcp.md)
*Goal: give a model safe, well-designed tools, and expose them over the Model Context Protocol.*

- How tool calling works: the request → tool use → tool result loop in the Converse API
- Defining tools from Python functions and Pydantic schemas; strict tool use
- Designing good tools: clear names and descriptions, a few high-level tools instead of thin API wrappers, compact responses, pagination, error messages the model can act on
- Tools for numbers and dates: fees, FX and business-day deadlines as deterministic tools, so the model never does the arithmetic
- MCP concepts: hosts, clients and servers; tools, resources and prompts; client features such as sampling and elicitation
- MCP specification 2026-07-28: the stateless protocol core, Streamable HTTP for remote servers (HTTP+SSE is deprecated), stdio for local ones
- Building MCP servers with the official Python SDK v2 (`MCPServer`, formerly `FastMCP`)
- Using MCP tools from LangChain and LangGraph agents (`langchain-mcp-adapters`)
- Off-the-shelf servers such as MongoDB's official MCP server, and why a narrow, purpose-built server is safer for an agent than general database access
- Authorisation for remote servers (OAuth), and AgentCore Gateway as a managed front door that turns APIs and Lambda functions into MCP tools
- Tool security: least privilege, read-only by default, human confirmation for writes, prompt injection through tool results
- Tool calls as spans in Langfuse: spotting wrong tools, bad arguments and slow tools from the traces

**Libraries:** mcp (Python SDK v2) · langchain-mcp-adapters · boto3 · Strands Agents · langfuse

**Labs**
- A raw tool-calling loop with Converse, no framework
- A two-tool MCP server over stdio and Streamable HTTP, tested in MCP Inspector
- The same MCP server used from a LangChain agent
- Thin API-wrapper tools vs a few high-level tools on the same task


### 8. [AI Agents with LangGraph](./notes/08-agents-langgraph.md)
*Goal: build an agent loop from scratch, then build real agents with LangGraph and know when a framework helps.*

- Workflows vs agents: prompt chaining, routing, parallelisation, orchestrator-workers, evaluator-optimiser
- The agent loop (ReAct), built from scratch first; stop conditions, step and token budgets
- LangGraph's Graph API: state (TypedDict or Pydantic), nodes, edges, conditional edges and reducers
- `create_agent` for the common case, and a custom graph when you need full control over the flow
- Durable execution: checkpointers (MongoDB checkpointer), threads, replaying and resuming from any step
- Human-in-the-loop: interrupts, approvals and editing state before resuming
- Streaming tokens, steps and state updates to a UI
- Memory: short-term (thread state) and long-term (stores); AgentCore Memory as a managed option
- Context engineering: what enters the context window, summarisation, structured notes, just-in-time retrieval, sub-agents for isolation
- Planning, and skills: packaged instructions and scripts an agent loads only when it needs them
- Other frameworks for comparison: Strands Agents, PydanticAI, Google ADK, and when to use none
- Common failure modes: loops, wrong tool or arguments, stopping too early, overconfident answers
- Reading agent runs in Langfuse: every step, tool call and token in one trace, multi-turn threads grouped as sessions, cost per run

**Libraries:** langgraph · langgraph-checkpoint-mongodb · langchain · strands-agents · pydantic-ai · langfuse

**Labs**
- A ReAct loop from scratch in about 100 lines
- The same agent with `create_agent` and as a custom LangGraph graph, compared by their Langfuse traces
- An approval interrupt that survives a restart, using the MongoDB checkpointer
- Finding a failed run in Langfuse, then replaying it from a checkpoint to debug it


### 9. [Computer-Use, Browser and Coding Agents](./notes/09-computer-use-agents.md) · *elective*
*Goal: let agents work where there is no API (web portals, screens and code) inside safe sandboxes.*

- When an agent needs a browser or a screen, and why a real API or MCP tool is still preferred when one exists
- Browser automation for agents: Playwright, accessibility-tree snapshots versus screenshots, AgentCore Browser as a managed, isolated browser
- Computer use: screenshot → action loops, clicking by coordinates, and their cost and latency
- Code execution: letting the model write and run code in a sandbox (AgentCore Code Interpreter)
- Reliability: waiting for page state, retries, noticing when a page has changed
- Safety: isolated sessions, allow-listed domains, no real credentials, hand-off to a person for logins and one-time codes, a recording of every step
- Each browser step traced in Langfuse with its screenshot attached, so a failed run can be followed step by step

**Libraries:** playwright · bedrock-agentcore · langgraph · strands-agents · langfuse

**Labs**
- A scripted Playwright flow vs a browser agent on the same toy site
- A screenshot-driven computer-use loop: cost and success rate


### 10. [Multi-Agent Systems and A2A](./notes/10-multi-agent-a2a.md)
*Goal: split work across agents only where it pays, and connect them with an open protocol.*

- Patterns: supervisor, handoff (swarm), graph, agents as tools, judge
- Building them in LangGraph: subgraphs, a supervisor that routes to specialist agents, handoffs between agents
- When not to use multiple agents: token cost multiplies and coordination errors appear, so a single agent with good tools comes first
- MCP vs A2A: MCP connects an agent to tools, A2A connects agents to each other
- A2A protocol 1.0: agent cards (which can now be signed), tasks and their lifecycle, messages, parts and artifacts, streaming and push notifications; JSON-RPC and gRPC transports; OAuth 2.0 and mTLS
- A2A Python SDK (`a2a-sdk`, protocol 1.0 with a 0.3 compatibility mode)
- Discovery: agent cards and agent registries, such as the one in AgentCore
- One Langfuse trace across agents: following a request through the supervisor and specialists, and across A2A calls by passing the trace context along

**Libraries:** a2a-sdk · langgraph · strands-agents · google-adk · langfuse

**Labs**
- A LangGraph supervisor with two specialist agents
- Two agents built with different frameworks talking over A2A
- Supervisor vs handoff on the same task: accuracy, tokens and latency


### 11. [Evals and Observability with Langfuse](./notes/11-evals-observability-langfuse.md)
*Goal: Langfuse has been tracing everything since topic 1; now use it to measure quality, catch regressions and manage prompts like code.*

- Golden datasets and eval types: single-step checks (tool choice, arguments), trajectory evals, end-to-end outcomes
- Code-based checks first; LLM-as-judge for judgement calls, and checking the judge against your own labels
- Langfuse in depth: traces, observations, sessions and users; filtering and dashboards for cost, latency and errors; OpenTelemetry-based SDKs and the LangChain callback handler
- Prompt management in Langfuse: versions and labels, fetching prompts at runtime, linking each trace to the prompt version that produced it
- Datasets and experiments: turning production traces into dataset items, running a new prompt or model against a dataset
- Evaluators in Langfuse: LLM-as-a-judge, code evaluators, human annotation queues, user feedback scores
- Running evals in CI with pytest and GitHub Actions, with thresholds that fail the build
- OpenTelemetry GenAI semantic conventions, CloudWatch and AgentCore Observability; LangSmith and Arize Phoenix as comparison points
- Online evaluation: scoring a sample of production traces, spotting drift, A/B tests

**Libraries:** langfuse · pytest · DeepEval · Ragas · OpenTelemetry · strands-agents-evals

**Labs**
- Self-hosted Langfuse tracing a LangGraph agent end to end
- Moving prompts into Langfuse prompt management, with a production and a staging label
- An LLM judge in Langfuse measured against 30 hand labels
- A dataset experiment that runs from CI and fails the build below a threshold


### 12. [Security, Safety and Governance](./notes/12-security-governance.md)
*Goal: make an agent hard to misuse, and be able to show an auditor why it is safe to run.*

- Threat modelling agents: tools are the attack surface; the OWASP Top 10 for LLM applications and for agentic applications
- Prompt injection: direct and indirect (instructions hidden in emails, documents, free-text fields and web pages), and the "lethal trifecta" (private data, untrusted content and a way to send data out)
- Payment fraud patterns: recall requests that try to redirect the money, beneficiary changes from look-alike addresses, social engineering
- Defences: least-privilege tools, keeping untrusted content apart from instructions, output checks, human approval for high-risk actions, Bedrock Guardrails, LangChain's PII and human-in-the-loop middleware, AgentCore Policy (Cedar rules on tool calls)
- Identity for agents: acting on behalf of a user, OAuth token exchange, AgentCore Identity
- Data protection: India's Digital Personal Data Protection Act, PII detection and masking (Presidio), retention, secrets kept out of prompts and logs
- Red teaming: automated attack suites (Strands Evals red teaming, promptfoo) and manual testing
- Governance: NIST AI RMF, ISO/IEC 42001, the EU AI Act as a reference model, model cards and AI risk assessments, audit trails
- Langfuse and security: masking PII before traces leave the app, attack-suite runs as Langfuse experiments, traces as part of the audit trail

**Libraries:** Presidio · defusedxml · strands-agents-evals · promptfoo · langfuse

**Labs**
- A prompt-injection playground: direct and indirect attacks against a toy agent
- Bedrock Guardrails and Presidio masking on sample text
- A promptfoo red-team run


### 13. [Open-Weight Models and Model Gateways](./notes/13-open-models-gateways.md) · *elective*
*Goal: choose, host and route between models on cost, quality, latency and data-residency grounds.*

- Open-weight models (Llama, Mistral, Qwen, gpt-oss and others) on Bedrock and self-hosted; licences and what they allow
- Running models locally with Ollama for offline development; quantisation and what it costs in quality
- Serving at scale: vLLM, SageMaker AI endpoints, Bedrock Custom Model Import
- Model gateways: one API over many providers (LiteLLM), with routing, fallbacks, budgets and caching
- Model routing: easy requests to small models, hard ones to large models, decided by measurement
- Comparing models and routes in Langfuse: cost, latency and scores per model, with the gateway sending traces there

**Libraries:** litellm · ollama · langchain-ollama · boto3 · vllm (optional) · langfuse

**Labs**
- The same task on three local models at two quantisation levels, compared in Langfuse
- A LiteLLM proxy with a fallback when the primary model is throttled


### 14. [Production Architecture](./notes/14-production.md)
*Goal: run an agent as a dependable service, with known cost, latency and failure behaviour.*

- Event-driven pipelines on AWS: S3 events, EventBridge, SQS with dead-letter queues, Step Functions; Kafka (Amazon MSK) as the comparison point from the Java path
- At-least-once delivery and idempotency keys (unique indexes in MongoDB); MongoDB change streams and Atlas Triggers to Amazon EventBridge; Powertools for AWS Lambda
- Multi-tenancy concepts: pooled versus siloed tenants, tenant context in every request, cost attribution
- Async Python under load: asyncio, `TaskGroup`, semaphores for concurrency limits, backpressure
- Durable execution and checkpoints (Step Functions, Temporal, LangGraph's MongoDB checkpointer)
- Serving LangGraph agents behind an API: streaming endpoints, thread IDs, long-running runs
- Running MongoDB in production: MongoDB Atlas on AWS with private networking (AWS PrivateLink), backups, scaling, and Amazon DocumentDB as the alternative to compare
- Retries with jitter, timeouts, circuit breakers, model fallback; Bedrock quotas
- Cost control: prompt caching, routing easy cases to smaller models, batch inference, cost per request as a tracked metric
- Security: IAM roles, Secrets Manager, KMS, AgentCore Identity and Policy
- Data residency and audit: region and inference-profile choices, PII kept out of prompts and logs, an audit trail of every agent action
- Packaging and infrastructure: Docker images built with uv, AWS CDK in Python (the AgentCore constructs are stable in `aws-cdk-lib`)
- Hosting: Bedrock AgentCore (Runtime, harness, Memory, Gateway, Identity, Policy, Observability) vs ECS / EKS vs Lambda
- Safe releases: pinned model versions, prompt labels in Langfuse, canary and A/B rollouts gated by evals and the attack suite
- Langfuse in production: self-hosted on AWS (its v3 setup uses ClickHouse, Redis and S3) or Langfuse Cloud, sampling, retention, PII masking, and alerts on cost and error rates

**Libraries:** aws-lambda-powertools · temporalio · tenacity · aws-cdk-lib · bedrock-agentcore · AgentCore CLI · langfuse

**Labs**
- A LangGraph agent deployed on AgentCore Runtime with CDK
- SQS + Lambda with an idempotency key: the same message delivered twice
- A Step Functions workflow that waits for a callback


### 15. [Capstone: GenAI v1.0](./notes/15-genai-capstone.md)
*Goal: finish, document and defend the project the way a solution architect would.*

- Architecture document with C4 diagrams, built from the ADRs written along the way
- Threat model and AI risk assessment, brought up to date
- Eval report from Langfuse, cost report, recorded demo and a public write-up

**Labs**
- A one-page summary of what I would build differently now


## Part 2 · Building your own models

### 16. [ML Foundations](./notes/16-ml-foundations.md)
*Goal: understand classical machine learning well enough to frame a problem, train a model and judge whether it's any good.*

- The maths you actually need: vectors, matrices, dot products, derivatives and the chain rule, gradients, probability, Bayes' rule, distributions
- Data work with NumPy and pandas; plotting with Matplotlib and seaborn
- The ML workflow: framing the problem, train, validation and test splits, cross-validation, data leakage
- Supervised learning: linear and logistic regression, k-nearest neighbours, decision trees, random forests, support vector machines
- Unsupervised learning: k-means, DBSCAN, PCA, and t-SNE or UMAP for visualising data
- Metrics: accuracy, precision, recall, F1, ROC-AUC, PR-AUC, calibration; regression metrics
- Bias and variance, overfitting, L1 and L2 regularisation
- Hyperparameter tuning: grid search, random search, Optuna
- scikit-learn pipelines and `ColumnTransformer`, so preprocessing never leaks into the test set

**Libraries:** NumPy · pandas · Matplotlib · seaborn · scikit-learn · Optuna · Jupyter

**Labs**
- Linear regression with gradient descent from scratch, compared with scikit-learn
- Logistic regression from scratch, with the gradient derived by hand
- A full scikit-learn pipeline with cross-validation on a public dataset
- A data-leakage hunt: a model that looks too good, and why


### 17. [Tabular ML, Fraud and Anomalies](./notes/17-tabular-ml.md)
*Goal: build the kind of models fintech actually runs on: tabular, imbalanced and explainable.*

- Feature engineering: encodings, aggregates over time windows, ratios, and the traps of target encoding
- Gradient boosting: XGBoost, LightGBM and CatBoost, and why they often beat neural networks on tables
- Imbalanced data: class weights, resampling, threshold tuning, cost-sensitive metrics
- Anomaly detection: Isolation Forest, One-Class SVM, and when unsupervised is the only option
- Time-aware evaluation: splitting by time instead of at random, lag features, simple forecasting baselines
- Explainability: feature importance, SHAP values, partial dependence plots
- Fairness checks and model cards for tabular models

**Libraries:** XGBoost · LightGBM · CatBoost · imbalanced-learn · SHAP · scikit-learn

**Labs**
- Gradient boosting vs logistic regression on a public fraud dataset, measured with PR-AUC
- The same model evaluated with a random split and a time split: how different are the numbers?
- SHAP explanations for five individual predictions


### 18. [Deep Learning with PyTorch](./notes/18-deep-learning-pytorch.md)
*Goal: train neural networks in PyTorch and debug them when they don't learn.*

- Tensors, autograd, `nn.Module`, `Dataset` and `DataLoader`
- The training loop: loss functions, optimisers (SGD, Adam, AdamW), learning-rate schedules, early stopping, checkpoints
- Regularisation: dropout, weight decay, batch and layer normalisation, data augmentation
- Architectures: multilayer perceptrons, CNNs, RNNs and LSTMs, embeddings, autoencoders
- Training on a GPU: devices, mixed precision, `torch.compile`, gradient accumulation; GPU time from Colab or SageMaker AI notebooks
- Debugging training: overfit one batch first, read loss curves, exploding and vanishing gradients
- Tracking runs with TensorBoard or MLflow

**Libraries:** PyTorch · torchvision · TensorBoard · Lightning (optional)

**Labs**
- A two-layer network from scratch in NumPy, with backpropagation derived by hand
- The same network in PyTorch
- A CNN on Fashion-MNIST
- An autoencoder that flags unusual records by reconstruction error


### 19. [Transformers and LLMs from Scratch](./notes/19-transformers-from-scratch.md)
*Goal: understand what happens inside an LLM by building a small one.*

- Tokenisers: byte-pair encoding, building one, and why some languages cost more tokens
- Embeddings and positional encodings (sinusoidal, RoPE)
- Self-attention, multi-head attention, causal masking, the transformer block
- Building a GPT from scratch and pretraining it on a small text corpus
- Inference: sampling strategies, the KV cache, and why long contexts are expensive
- What changes at scale: scaling laws, mixture of experts, reasoning models at a high level
- Reading model cards and research papers

**Libraries:** PyTorch · tiktoken · Hugging Face tokenizers · Jupyter

**Labs**
- A BPE tokeniser from scratch
- A character-level tiny GPT, then the same model with BPE tokens
- A KV cache added to the tiny GPT, with the speed-up measured


### 20. [Fine-Tuning and Aligning LLMs](./notes/20-fine-tuning-llms.md)
*Goal: adapt an open model to a task, and know when that beats prompting or RAG.*

- When to fine-tune, when to prompt and when to use RAG; the costs and risks of each
- The Hugging Face ecosystem: the Hub, Transformers, Datasets, chat templates
- Supervised fine-tuning (SFT) with TRL; LoRA and QLoRA with PEFT and bitsandbytes
- Building a training set: synthetic data from a larger model, cleaning, deduplication, train and eval splits
- Preference tuning with DPO, and RLHF at a concept level
- Distillation: teaching a small model to copy a large one on a narrow task
- Evaluating a fine-tuned model: held-out sets, lm-evaluation-harness, LLM-as-judge, checking it hasn't lost general skills
- Managed options: Amazon Bedrock model customisation and SageMaker AI training jobs; Unsloth for fast single-GPU fine-tuning
- Back in Langfuse: the fine-tuned model and the prompt-only LLM run against the same Langfuse dataset, compared on scores, cost and latency

**Libraries:** transformers · datasets · peft · trl · bitsandbytes · accelerate · lm-eval · unsloth (optional) · langfuse

**Labs**
- LoRA fine-tuning of a small model on a classification task
- SFT that teaches a small model to output a fixed JSON format, compared with prompting in a Langfuse experiment
- DPO on a small preference dataset
- Distilling a Bedrock model's answers into a small open model


### 21. [MLOps: From Training to Serving](./notes/21-mlops.md)
*Goal: take your own model from a notebook to a monitored service.*

- Experiment tracking and a model registry with MLflow
- Data and model versioning with DVC; reproducible training with fixed seeds and locked environments
- Packaging models: safetensors, ONNX and ONNX Runtime, GGUF for llama.cpp and Ollama
- Quantisation for inference: 8-bit and 4-bit, and what it costs in quality
- Serving: Flask for classic models, vLLM for LLMs, Ollama locally, SageMaker AI endpoints, Bedrock Custom Model Import
- Monitoring: data drift and prediction drift, latency and cost, feedback loops and retraining
- CI/CD for models: tests for data and models, canary releases, rollback
- MLflow and Langfuse side by side: MLflow tracks training runs and the model registry, Langfuse tracks how the served LLM behaves in production

**Libraries:** MLflow · DVC · ONNX Runtime · vLLM · Evidently · sagemaker · boto3 · langfuse

**Labs**
- MLflow-tracked training runs, with the best model promoted in the registry
- The same model exported to ONNX, with latency compared
- A LoRA model served with vLLM
- A drift report with Evidently on shifted data


### 22. [Capstone: Your Own Models v2.0](./notes/22-ml-capstone.md)
*Goal: run your own models next to the LLMs, and show with numbers where each one wins.*

- Your own models in the project: the failure predictor, the anomaly detector and the fine-tuned parser
- A comparison of LLM-only against your own models on cost, latency and quality, run as Langfuse experiments on the same datasets
- Model cards, an updated risk assessment, a recorded demo and a public write-up

**Labs**
- A one-page summary of when I'd train a model and when I'd call an LLM
