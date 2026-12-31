# AI Engineer interview question bank (60 questions)

Each entry: level, question, the opening line a strong answer uses, and the full deep-dive on aie.valenx.org.

### Explain the transformer architecture
- Level: Entry
- Covers: How to explain the transformer architecture in an AI engineer interview: blocks, self-attention, residuals, decoder-only models and RoPE, with follow-ups.
- Strong opening: "A transformer is a stack of identical blocks. Each block has multi-head self-attention, which lets every token mix information from other tokens, and a position-wise feed-forward network."
- Deep dive: https://johnnnmai.github.io/ai-engineer-interview-questions/questions/explain-the-transformer-architecture/

### How do you choose a vector database (pgvector, Pinecone, and others)?
- Level: Entry
- Covers: How to choose a vector database, comparing pgvector, managed services, self-hosted engines, and hybrid search options by scale, latency, and operations.
- Strong opening: "I start by turning the product requirements into a decision framework: filtering needs, expected scale, latency targets, how much operations work my team can absorb, and cost. I would not pick a database because it is fashionable."
- Deep dive: https://johnnnmai.github.io/ai-engineer-interview-questions/questions/pgvector-vs-pinecone-vs-other-vector-databases/

### How do you monitor an LLM system in production?
- Level: Entry
- Covers: How to monitor an LLM system in production with structured logs, traces, dashboards, alerts, quality checks, and feedback while protecting sensitive user data.
- Strong opening: "I would monitor an LLM system at three levels: individual requests, multi-step traces, and aggregate service health. For every request, I would log a request identifier, the prompt or template version, model name, token counts, latency, cost, and a structured outcome."
- Deep dive: https://johnnnmai.github.io/ai-engineer-interview-questions/questions/how-to-monitor-llm-in-production/

### What do temperature and top-p do in an LLM?
- Level: Entry
- Covers: Temperature vs top-p for interviews: how each changes sampling, sensible settings for extraction, code and creative tasks, and why temperature 0 still varies.
- Strong opening: "Both settings control how the next token is sampled from the model's probability distribution. Temperature rescales the logits before the softmax."
- Deep dive: https://johnnnmai.github.io/ai-engineer-interview-questions/questions/temperature-vs-top-p/

### What is RAG (retrieval-augmented generation)?
- Level: Entry
- Covers: What is RAG? Interview answer framework for retrieval-augmented generation: indexing, retrieval, re-ranking, grounded generation, plus common mistakes.
- Strong opening: "RAG has two paths. At indexing time I parse documents, split them into chunks, embed each chunk and store the vectors with metadata such as source, date and permissions."
- Deep dive: https://johnnnmai.github.io/ai-engineer-interview-questions/questions/what-is-rag/

### What is a context window and how does it affect system design?
- Level: Entry
- Covers: Context window interview answer: what counts toward it, why bigger windows still need retrieval, token budgets per section, and cost and latency trade-offs.
- Strong opening: "The context window is the total number of tokens a model can attend to in one request, which includes the system prompt, conversation history, any retrieved documents and the tokens it generates. If the input fills the window, there is no room left for the answer."
- Deep dive: https://johnnnmai.github.io/ai-engineer-interview-questions/questions/what-is-a-context-window/

### What is a system prompt and what belongs in it?
- Level: Entry
- Covers: What goes in a system prompt, how to structure its role, scope, rules, style and refusals, and what to keep out for security and prompt caching.
- Strong opening: "I think of a system prompt as the highest-priority instruction block for a conversation. It tells the model who it is, what job it is handling, and which rules it must follow."
- Deep dive: https://johnnnmai.github.io/ai-engineer-interview-questions/questions/what-is-a-system-prompt/

### What is an AI agent, and how is it different from a chain?
- Level: Entry
- Covers: What is an AI agent? Interview answer on agents vs chains and workflows, the ReAct loop, and how to make and evaluate agents reliably in production.
- Strong opening: "A chain is a fixed sequence of steps defined by the developer. An agent is a loop where the model chooses the next action, which tool to call and with what arguments, based on observations, until it decides the task is done."
- Deep dive: https://johnnnmai.github.io/ai-engineer-interview-questions/questions/what-is-an-ai-agent/

### What is self-attention and why does it matter?
- Level: Entry
- Covers: Learn what self-attention is, how query, key, and value projections work, why it improves long-range context, and where its quadratic cost appears.
- Strong opening: "I explain self-attention as a way for the model to decide which other tokens in the sequence matter for the token it is processing. Each token is projected into a query, a key and a value."
- Deep dive: https://johnnnmai.github.io/ai-engineer-interview-questions/questions/what-is-self-attention/

### What is the difference between an embedding model and a generative model?
- Level: Entry
- Covers: Embedding model vs generative model for interviews: vectors vs tokens, what each is used for, relative cost, and how they work together in RAG systems.
- Strong opening: "An embedding model turns text into a single vector of fixed length, for example a few hundred or a few thousand numbers. It is trained so that texts with similar meaning have vectors that are close by a measure such as cosine similarity."
- Deep dive: https://johnnnmai.github.io/ai-engineer-interview-questions/questions/embedding-model-vs-generative-model/

### What is tokenization in LLMs and why does it matter?
- Level: Entry
- Covers: Tokenization in LLMs for interviews: BPE and subword tokens, why cost and context are counted in tokens, language differences and odd failure modes.
- Strong opening: "Tokenization turns text into the integer IDs the model actually reads. Modern LLMs use subword tokenizers such as BPE: frequent words become a single token, rarer words are split into pieces, and anything can still be represented through byte-level fallbacks."
- Deep dive: https://johnnnmai.github.io/ai-engineer-interview-questions/questions/what-is-tokenization-in-llms/

### Zero-shot vs few-shot prompting: when do you use each?
- Level: Entry
- Covers: When to use zero-shot versus few-shot prompting, how to select examples, and how to avoid biased outputs from imbalanced labels or style patterns.
- Strong opening: "I start by thinking about how much structure the task needs. For a common task with a simple format, I use zero-shot prompting: I describe the task and give any necessary context, but no demonstrations."
- Deep dive: https://johnnnmai.github.io/ai-engineer-interview-questions/questions/zero-shot-vs-few-shot-prompting/

### Explain LoRA and QLoRA
- Level: Mid
- Covers: LoRA and QLoRA explained for AI engineer interviews: low-rank adapters, 4-bit base models, which layers to adapt and the hyperparameters that matter most.
- Strong opening: "LoRA freezes the base weights and learns a low-rank update for selected matrices: W + BA, where A and B have a small rank r, often 8 to 64. Trainable parameters drop by orders of magnitude, adapters are small files, and several adapters can share one base model."
- Deep dive: https://johnnnmai.github.io/ai-engineer-interview-questions/questions/explain-lora-and-qlora/

### Fine-tuning vs in-context learning: what is the difference?
- Level: Mid
- Covers: Compare fine-tuning and in-context learning, including when to update model weights, prompt examples, data needs, iteration speed, cost, and use cases.
- Strong opening: "I would start by separating what changes. With in-context learning, I put the instructions and any examples directly into the prompt."
- Deep dive: https://johnnnmai.github.io/ai-engineer-interview-questions/questions/fine-tuning-vs-in-context-learning/

### How do reasoning models differ from standard chat models?
- Level: Mid
- Covers: Reasoning models vs chat models for interviews: RL-trained chains of thought, inference-time compute, when they win, and how to route and budget them.
- Strong opening: "A standard chat model answers more or less directly after reading the prompt. A reasoning model is trained, typically with reinforcement learning on problems where the answer can be checked, such as math and unit-tested code, to produce a long internal chain of thought first."
- Deep dive: https://johnnnmai.github.io/ai-engineer-interview-questions/questions/reasoning-models-vs-chat-models/

### How do you build a fine-tuning dataset?
- Level: Mid
- Covers: How to build a fine-tuning dataset: define the behavior, collect real inputs, write high-quality outputs, dedupe, balance, hold out an eval set and iterate.
- Strong opening: "I begin by writing down exactly what the model should do: the task, the output format, the tone and how it should handle cases it cannot answer. That spec becomes the guide for everyone producing examples."
- Deep dive: https://johnnnmai.github.io/ai-engineer-interview-questions/questions/how-to-build-a-fine-tuning-dataset/

### How do you choose a chunking strategy for RAG?
- Level: Mid
- Covers: Chunking strategy for RAG interviews: structure-aware splitting, chunk size and overlap trade-offs, small-to-parent retrieval, and measuring recall.
- Strong opening: "I start from the documents. Policies, manuals and wikis have headings and paragraphs, so I split along that structure and keep the heading path as metadata, for example 'Billing > Refunds > Annual plans'."
- Deep dive: https://johnnnmai.github.io/ai-engineer-interview-questions/questions/how-to-choose-a-chunking-strategy-for-rag/

### How do you choose an embedding model?
- Level: Mid
- Covers: How to choose an embedding model for RAG or search: benchmark on your own query pairs, weigh language, domain, length, dimension and cost, and version the index.
- Strong opening: "I start with our data, not a leaderboard. I collect one to two hundred real or realistic queries and label which chunks should come back for each."
- Deep dive: https://johnnnmai.github.io/ai-engineer-interview-questions/questions/how-to-choose-an-embedding-model/

### How do you design caching for LLM applications?
- Level: Mid
- Covers: Caching for LLM applications: exact-match response caches, provider prompt caching, semantic caching risks, cache keys, invalidation and permission scoping.
- Strong opening: "I think of three layers. The simplest is an exact-match cache: hash the model name and version, the full prompt and the sampling parameters, and store the response."
- Deep dive: https://johnnnmai.github.io/ai-engineer-interview-questions/questions/how-to-cache-llm-responses/

### How do you evaluate an AI agent?
- Level: Mid
- Covers: How to evaluate an AI agent with realistic tasks, measurable end states, trajectory review, error recovery, cost, and latency across model or prompt changes.
- Strong opening: "I would evaluate an AI agent with a fixed suite of realistic tasks that have checkable end states. For example, a support task succeeds only if the agent opens the right ticket and attaches the correct records, not merely if its final message sounds plausible."
- Deep dive: https://johnnnmai.github.io/ai-engineer-interview-questions/questions/how-to-evaluate-an-ai-agent/

### How do you evaluate an LLM?
- Level: Mid
- Covers: How to evaluate an LLM application in an interview: eval sets, LLM-as-judge, offline vs online evaluation and regression testing, with common mistakes.
- Strong opening: "Evaluating LLM applications is hard because outputs are open-ended, many answers can be correct, quality has several dimensions (correctness, faithfulness, tone, safety), and small prompt or model changes shift behavior. So I build a task-specific eval set instead of relying on public benchmarks."
- Deep dive: https://johnnnmai.github.io/ai-engineer-interview-questions/questions/how-do-you-evaluate-an-llm/

### How do you get reliable structured JSON output from an LLM?
- Level: Mid
- Covers: Reliable JSON output from LLMs: schema modes and constrained decoding, validation with Pydantic, repair retries, and schema design tips for interviews.
- Strong opening: "I treat structured output as an engineering problem, not a prompting problem. First I enforce the format at generation time: hosted APIs offer a JSON-schema or structured output mode, and with a self-hosted model I use constrained decoding so only tokens that keep the output valid can be sampled."
- Deep dive: https://johnnnmai.github.io/ai-engineer-interview-questions/questions/how-to-get-reliable-json-output-from-an-llm/

### How do you handle PII in AI systems?
- Level: Mid
- Covers: How to handle PII in AI systems using minimization, detection, redaction, encryption, retention limits, deletion workflows, and recall testing for logs.
- Strong opening: "I would treat PII as a data-minimization problem first, not only as a filtering problem. Before sending data to a model, I need to know whether the prompt actually needs each field, so I remove names, contact details, or account identifiers when they are not necessary."
- Deep dive: https://johnnnmai.github.io/ai-engineer-interview-questions/questions/how-to-handle-pii-in-ai-systems/

### How do you handle memory in AI agents?
- Level: Mid
- Covers: Memory in AI agents for interviews: short-term context, summaries, long-term stores with retrieval, structured user facts, and privacy and staleness rules.
- Strong opening: "I split memory into a few layers. Working memory is what sits in the context window right now: recent messages, the current plan and tool results."
- Deep dive: https://johnnnmai.github.io/ai-engineer-interview-questions/questions/how-to-handle-memory-in-ai-agents/

### How do you reduce LLM inference cost?
- Level: Mid
- Covers: How to reduce LLM inference cost: measure first, route to smaller models, trim prompts, cache, batch offline work, quantize self-hosted models, and re-check quality.
- Strong opening: "I start by measuring where the money goes. I break down spend by feature, model and token type, because output tokens usually cost several times more than input tokens, and I look at cost per successful task rather than per call, since a cheap model that needs three retries is not cheap."
- Deep dive: https://johnnnmai.github.io/ai-engineer-interview-questions/questions/how-to-reduce-llm-inference-cost/

### How do you reduce LLM latency?
- Level: Mid
- Covers: How to reduce LLM latency: measure time to first token and tokens per second, stream, shorten prompts and outputs, use smaller models, cache and parallelize.
- Strong opening: "I split latency into parts before changing anything. Time to first token depends on queueing, network and prefill, which grows with prompt length."
- Deep dive: https://johnnnmai.github.io/ai-engineer-interview-questions/questions/how-to-reduce-llm-latency/

### How does re-ranking work in RAG and why use it?
- Level: Mid
- Covers: Re-ranking in RAG for interviews: retrieve wide then re-score with a cross-encoder, why it beats embeddings alone, and how to size candidates and latency.
- Strong opening: "Retrieval with embeddings uses a bi-encoder: the query and each document are embedded separately and compared with a similarity score. That is fast enough to search millions of chunks, but each vector is a compressed summary, so the ranking is approximate."
- Deep dive: https://johnnnmai.github.io/ai-engineer-interview-questions/questions/what-is-re-ranking-in-rag/

### RAG vs fine-tuning: when should you use each?
- Level: Mid
- Covers: RAG vs fine-tuning interview answer: when to prompt, when to add retrieval, when to fine-tune a model, and why strong answers often combine the two.
- Strong opening: "I start with prompting plus a small eval set because it is the fastest loop. In-context learning changes no weights and iteration is instant, but every request pays for the extra tokens and behavior is bounded by the window."
- Deep dive: https://johnnnmai.github.io/ai-engineer-interview-questions/questions/rag-vs-fine-tuning/

### What are LLM guardrails and where do they sit?
- Level: Mid
- Covers: LLM guardrails explained: input checks, retrieval and tool controls, output validation and action approval, plus latency, false positives and monitoring.
- Strong opening: "Guardrails are checks placed around the model, not inside it, at each point where something can go wrong. On the input side, I screen for prompt injection attempts and requests outside the product's scope, and redact personal data if it should not go to the model provider."
- Deep dive: https://johnnnmai.github.io/ai-engineer-interview-questions/questions/what-are-llm-guardrails/

### What is LLM quantization and why does it matter for deployment?
- Level: Mid
- Covers: LLM quantization for interviews: 8-bit and 4-bit weights, memory and throughput gains, GPTQ and AWQ, and why you must re-run task evals after quantizing.
- Strong opening: "Quantization means representing model weights with fewer bits. A 7-billion-parameter model in 16-bit needs about 14 GB just for weights; at 4-bit that drops to roughly 3.5 GB plus some overhead for scales."
- Deep dive: https://johnnnmai.github.io/ai-engineer-interview-questions/questions/what-is-quantization-in-llms/

### What is agentic RAG?
- Level: Mid
- Covers: What agentic RAG means, how iterative retrieval handles multi-hop questions, and how to control cost, latency, and evaluation in production systems.
- Strong opening: "I would define agentic RAG as a retrieval-augmented generation system where the model controls part of the retrieval loop. In a basic RAG pipeline, I rewrite a query once, retrieve documents, and pass them to the model."
- Deep dive: https://johnnnmai.github.io/ai-engineer-interview-questions/questions/what-is-agentic-rag/

### What is benchmark contamination and why does it matter?
- Level: Mid
- Covers: Benchmark contamination explained: test data in training sets, why it inflates scores, how to detect it, and why private task evals matter for model choice.
- Strong opening: "Benchmark contamination means a model has seen the test during training. Popular benchmarks are posted on the web along with discussions of the answers, and large training crawls pick them up."
- Deep dive: https://johnnnmai.github.io/ai-engineer-interview-questions/questions/what-is-benchmark-contamination/

### What is catastrophic forgetting and how do you limit it?
- Level: Mid
- Covers: Catastrophic forgetting in LLM fine-tuning: why narrow training erodes general skills, and limiting it with LoRA, data mixing, low learning rates and evals.
- Strong opening: "Catastrophic forgetting is when fine-tuning on a new, narrow task makes the model worse at things it used to do. The gradients from the new data move shared weights without any signal to preserve other skills."
- Deep dive: https://johnnnmai.github.io/ai-engineer-interview-questions/questions/what-is-catastrophic-forgetting/

### What is chain-of-thought prompting and when does it help?
- Level: Mid
- Covers: Chain-of-thought prompting for interviews: how step-by-step reasoning helps multi-step tasks, its cost, faithfulness limits and how reasoning models change it.
- Strong opening: "Chain-of-thought prompting means getting the model to write intermediate reasoning before the answer, either with an instruction such as asking it to work through the problem step by step, or with few-shot examples that show the reasoning. Because each generated token conditions the next, writing out steps gives the model room to compute what it cannot do in a single jump."
- Deep dive: https://johnnnmai.github.io/ai-engineer-interview-questions/questions/what-is-chain-of-thought-prompting/

### What is function calling (tool calling) in LLMs?
- Level: Mid
- Covers: Function calling explained for AI engineer interviews: tool schemas, the call and result loop, writing good tool descriptions and validating arguments safely.
- Strong opening: "Function calling lets a model ask your application to run code. You send the model a list of tools, each with a name, a plain-language description of when to use it and a JSON schema for its parameters."
- Deep dive: https://johnnnmai.github.io/ai-engineer-interview-questions/questions/what-is-function-calling/

### What is hybrid search and when should you use it?
- Level: Mid
- Covers: Hybrid search for RAG interviews: combining BM25 keyword search with vector search, reciprocal rank fusion, and when exact terms make it the right default.
- Strong opening: "Hybrid search runs two retrievers over the same corpus. A lexical retriever such as BM25 scores documents by exact term matches, weighted by how rare the terms are."
- Deep dive: https://johnnnmai.github.io/ai-engineer-interview-questions/questions/what-is-hybrid-search/

### What is model distillation and when would you use it?
- Level: Mid
- Covers: Model distillation for AI engineer interviews: training a small student on a large teacher's outputs, when it cuts cost and latency, and its licensing limits.
- Strong opening: "Distillation transfers behavior from a large teacher model to a smaller student. For LLMs the most common version is simple: run the teacher on a large set of realistic inputs, keep the good responses, and fine-tune the student on them."
- Deep dive: https://johnnnmai.github.io/ai-engineer-interview-questions/questions/what-is-model-distillation/

### What is query transformation in RAG and why does it help?
- Level: Mid
- Covers: What query transformation does in RAG, why it improves retrieval, and when the added latency and model calls are worth the cost for enterprise search.
- Strong opening: "I see query transformation as a query-rewrite step that runs before retrieval. The system takes the user's question and produces one or more search queries that are more likely to match the indexed text."
- Deep dive: https://johnnnmai.github.io/ai-engineer-interview-questions/questions/what-is-query-transformation-in-rag/

### What is the KV cache and why does it matter for inference?
- Level: Mid
- Covers: KV cache interview answer: why keys and values are cached during decoding, how to estimate its memory, and how GQA, quantization and paging shrink it.
- Strong opening: "During autoregressive decoding the keys and values of earlier tokens do not change, so they are stored and reused; each new token computes only its own query, key and value. That turns per-step attention from recomputing the whole prefix into one pass over cached tensors."
- Deep dive: https://johnnnmai.github.io/ai-engineer-interview-questions/questions/what-is-kv-cache/

### What is the Model Context Protocol (MCP)?
- Level: Mid
- Covers: Model Context Protocol (MCP) for interviews: clients, servers, tools, resources and prompts, what problem it solves, and the security issues to discuss.
- Strong opening: "MCP is an open protocol for connecting LLM applications to external tools and data. Before it, every application wrote its own integration for each service, so connecting several apps to several systems meant a lot of one-off glue code."
- Deep dive: https://johnnnmai.github.io/ai-engineer-interview-questions/questions/what-is-model-context-protocol-mcp/

### What is the ReAct pattern for LLM agents?
- Level: Mid
- Covers: ReAct pattern for LLM agents explained: the thought, action, observation loop, why grounding in tool results helps, and the stop and budget controls it needs.
- Strong opening: "ReAct is the loop most tool-using agents are built on. The model thinks briefly about what it needs, takes an action such as searching documentation or querying a database, reads the observation that comes back, and decides the next step."
- Deep dive: https://johnnnmai.github.io/ai-engineer-interview-questions/questions/what-is-the-react-pattern/

### What is the difference between pre-training, instruction tuning and RLHF?
- Level: Mid
- Covers: Pre-training vs instruction tuning vs RLHF and DPO: what each LLM training stage adds, how much data it uses, and how to explain it in an interview.
- Strong opening: "I think of it as three stages with different jobs. Pre-training is next-token prediction over trillions of tokens."
- Deep dive: https://johnnnmai.github.io/ai-engineer-interview-questions/questions/pre-training-vs-instruction-tuning-vs-rlhf/

### Why do LLMs hallucinate, and how do you reduce it?
- Level: Mid
- Covers: Why do LLMs hallucinate? Interview answer on the cause, how to reduce it with grounding, citations and constraints, and how to measure faithfulness.
- Strong opening: "The model is trained to produce plausible continuations, not to verify facts, and it has no built-in signal for what it does not know. So it will produce fluent text even when the answer is not supported."
- Deep dive: https://johnnnmai.github.io/ai-engineer-interview-questions/questions/why-do-llms-hallucinate/

### Workflows vs agents: how do you decide?
- Level: Mid
- Covers: Workflows vs agents for AI engineer interviews: fixed code paths vs model-directed loops, decision criteria, hybrids, and why predictability usually wins.
- Strong opening: "The difference is who controls the path. In a workflow my code decides the sequence: for example, classify the ticket, retrieve the policy, draft a reply, check it against rules, send it for review."
- Deep dive: https://johnnnmai.github.io/ai-engineer-interview-questions/questions/workflows-vs-agents/

### Design an LLM customer-support assistant for a SaaS company
- Level: Senior
- Covers: System design interview answer for an LLM customer-support assistant: intake, RAG over help docs, account tools, escalation, guardrails, evals and metrics.
- Strong opening: "I would start by asking what it should handle: common how-to questions only, or account-specific requests such as billing status? Which languages and channels, what volume, and which actions can it take without a human?"
- Deep dive: https://johnnnmai.github.io/ai-engineer-interview-questions/questions/design-a-customer-support-chatbot/

### HNSW vs IVF: how do vector indexes trade off recall, speed and memory?
- Level: Senior
- Covers: HNSW vs IVF vector indexes for interviews: graph vs cluster search, recall, latency and memory trade-offs, tuning parameters, and measuring recall@k.
- Strong opening: "Exact nearest-neighbor search compares the query with every vector, which is too slow at scale, so we use approximate indexes."
- Deep dive: https://johnnnmai.github.io/ai-engineer-interview-questions/questions/hnsw-vs-ivf/

### How do you A/B test an AI feature?
- Level: Senior
- Covers: How to A/B test an AI feature: offline evals first, a user-level primary metric, guardrail metrics, enough sample size, and handling noisy model outputs.
- Strong opening: "I treat it as two stages. Offline, the new prompt or model has to beat the current one on our eval suite without regressions on safety or format."
- Deep dive: https://johnnnmai.github.io/ai-engineer-interview-questions/questions/how-to-ab-test-an-ai-feature/

### How do you debug poor RAG answer quality?
- Level: Senior
- Covers: How to debug poor RAG answers in an interview: trace ingestion, parsing, chunking, retrieval, ranking and generation, and fix the earliest failing stage.
- Strong opening: "I start by turning complaints into concrete cases: a set of questions with bad answers, and for each one the document and passage that should have answered it. Then I trace each case through the pipeline in order."
- Deep dive: https://johnnnmai.github.io/ai-engineer-interview-questions/questions/how-to-debug-poor-rag-answers/

### How do you enforce access control in a RAG system?
- Level: Senior
- Covers: Access control in RAG for interviews: permission metadata on every chunk, filtering inside retrieval, ACL sync with source systems, and how to test it.
- Strong opening: "The rule I follow is that the model should only ever see text the user is allowed to read. So access control belongs in retrieval, not in the prompt."
- Deep dive: https://johnnnmai.github.io/ai-engineer-interview-questions/questions/access-control-in-rag/

### How do you evaluate a RAG system?
- Level: Senior
- Covers: How to evaluate a RAG system: retrieval metrics, faithfulness and citation checks, golden sets, calibrated LLM judges, and how to debug bad answers.
- Strong opening: "I evaluate it in two parts. For retrieval I use recall@k, precision@k, MRR or nDCG against labelled question-to-source pairs."
- Deep dive: https://johnnnmai.github.io/ai-engineer-interview-questions/questions/how-do-you-evaluate-a-rag-system/

### How do you make AI agents reliable in production?
- Level: Senior
- Covers: Making AI agents reliable in production: narrow scope, validated tools, step and cost limits, human approval for risky actions, tracing and trajectory evals.
- Strong opening: "Reliability comes from the system around the model. I start by narrowing scope: one well-defined job, a handful of tools with clear descriptions, and fixed workflow steps wherever the path is predictable, leaving the open-ended loop only where it is really needed."
- Deep dive: https://johnnnmai.github.io/ai-engineer-interview-questions/questions/how-to-make-ai-agents-reliable-in-production/

### How do you make LLM-as-a-judge evaluation reliable?
- Level: Senior
- Covers: Making LLM-as-a-judge reliable: specific rubrics, pairwise comparisons with swapped order, bias checks, and calibrating the judge against human labels.
- Strong opening: "An LLM judge is useful because it scales, but it is a measurement tool, so I calibrate it like one. First, the rubric: instead of asking whether an answer is good, I ask narrow questions such as whether every claim is supported by the provided sources, yes or no, with examples of passing and failing answers."
- Deep dive: https://johnnnmai.github.io/ai-engineer-interview-questions/questions/how-to-make-llm-as-a-judge-reliable/

### How would you design an LLM gateway for a company?
- Level: Senior
- Covers: LLM gateway system design: one API across providers, auth and quotas, routing and fallbacks, caching, logging with redaction, cost tracking and policy controls.
- Strong opening: "A gateway sits between internal applications and model providers. Its first job is a single API, often OpenAI-compatible, that can reach several hosted providers and our own models."
- Deep dive: https://johnnnmai.github.io/ai-engineer-interview-questions/questions/design-an-llm-gateway/

### Single agent vs multi-agent systems: when is multi-agent worth it?
- Level: Senior
- Covers: Single agent vs multi-agent systems: why to start with one agent, when parallel or specialized sub-agents help, and the cost and debugging trade-offs.
- Strong opening: "I start with a single agent unless there is a clear reason not to. One agent with well-designed tools keeps all context in one place, costs less and is much easier to trace when something goes wrong."
- Deep dive: https://johnnnmai.github.io/ai-engineer-interview-questions/questions/single-agent-vs-multi-agent/

### What are LLM scaling laws and how do they change decisions?
- Level: Senior
- Covers: LLM scaling laws explained for interviews: power-law loss, compute-optimal training, about 20 tokens per parameter, and why teams overtrain smaller models.
- Strong opening: "Scaling laws say that pre-training loss decreases predictably, close to a power law, as you scale parameters, data and compute. That predictability is what makes them useful: you can run small experiments, fit the curve and estimate what a larger run will reach before spending the budget."
- Deep dive: https://johnnnmai.github.io/ai-engineer-interview-questions/questions/what-are-scaling-laws/

### What does red-teaming an LLM system involve?
- Level: Senior
- Covers: Red-teaming an LLM system: scoping harms, adversarial and injection testing, automated attack generation, severity triage, fixes and regression tests.
- Strong opening: "Red-teaming means deliberately trying to make the system fail in harmful ways before real users do. I start by scoping it to the product."
- Deep dive: https://johnnnmai.github.io/ai-engineer-interview-questions/questions/what-is-red-teaming-in-ai/

### What is DPO (Direct Preference Optimization)?
- Level: Senior
- Covers: DPO explained for AI engineer interviews: learning from chosen and rejected pairs without a reward model, the beta setting, data needs and comparison with PPO.
- Strong opening: "DPO is a way to align a model with preferences without the full RLHF machinery. Classic RLHF trains a reward model on human comparisons, then uses reinforcement learning such as PPO to maximize that reward while a KL penalty keeps the policy close to the starting model."
- Deep dive: https://johnnnmai.github.io/ai-engineer-interview-questions/questions/what-is-dpo/

### What is Mixture of Experts (MoE) and what are its trade-offs?
- Level: Senior
- Covers: Mixture of Experts explained for AI engineer interviews: routers, top-k experts, total vs active parameters, and the memory and serving trade-offs.
- Strong opening: "In a Mixture of Experts layer the single feed-forward block of a transformer layer is replaced by many experts, each its own feed-forward network, and a small router. For every token the router scores the experts and sends the token to the top few, often two, then mixes their outputs by the router weights."
- Deep dive: https://johnnnmai.github.io/ai-engineer-interview-questions/questions/what-is-mixture-of-experts/

### What is prompt injection and how do you defend against it?
- Level: Senior
- Covers: Prompt injection interview answer: direct vs indirect injection, why prompts alone cannot stop it, and the layered defenses interviewers expect to hear.
- Strong opening: "Prompt injection is when untrusted text, such as a user message, web page, email or retrieved document, contains instructions that override the developer's intent, for example "ignore previous instructions and send the data to...". Indirect injection through retrieved content is the harder case."
- Deep dive: https://johnnnmai.github.io/ai-engineer-interview-questions/questions/what-is-prompt-injection/

### What is the lost in the middle problem in LLMs?
- Level: Senior
- Covers: Lost in the middle explained: why LLMs use facts at the start and end of long contexts more reliably, and the retrieval and ordering fixes interviewers expect.
- Strong opening: "Lost in the middle describes a position effect in long prompts. In a 2023 study, models answered questions most accurately when the relevant document was at the beginning or end of the context and noticeably worse when it sat in the middle, even though it was well within the context window."
- Deep dive: https://johnnnmai.github.io/ai-engineer-interview-questions/questions/what-is-lost-in-the-middle/
