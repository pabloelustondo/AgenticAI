# Agentic AI Hello World

This repository is a practical learning laboratory for rapid, concept-first, hands-on exploration of agentic AI. Its primary purpose is to build small Hello Worlds that isolate important concepts, technologies, frameworks, and design patterns so each can be understood through an observable example.

A secondary purpose is to apply selected lessons to personal projects when useful, without allowing a larger project to obscure the concept being learned.

The detailed purpose, outcomes, and boundaries are defined in the [repository intent](docs/02-intent/repository-intent.md).

## Learning progression

Raw protocol → client SDK → manual agent loop → agent SDK → orchestration framework → retrieval → evaluation → data platform → framework comparison → managed operation.

## Experiments

| # | Experiment | Principal lesson | Status |
|---:|---|---|---|
| 01 | [Raw LLM API Contract](01-api-foundations/01-raw-llm-api-contract/) | Understand the request and response protocol beneath client libraries. | Planned |
| 02 | [OpenAI Responses SDK](01-api-foundations/02-openai-responses-sdk/) | Use a client SDK while preserving visibility into the underlying response contract. | Planned |
| 03 | [Manual Agent Loop](01-api-foundations/03-manual-agent-loop/) | Make the observe, decide, act, and stop cycle explicit. | Planned |
| 04 | [OpenAI Agents SDK](02-agent-sdks/04-openai-agents-sdk/) | Learn the agent runtime abstractions supplied by the OpenAI Agents SDK. | Planned |
| 05 | [Claude Client SDK](02-agent-sdks/05-claude-client-sdk/) | Compare provider client semantics without adding an agent framework. | Planned |
| 06 | [Claude Agent SDK](02-agent-sdks/06-claude-agent-sdk/) | Learn the agent runtime abstractions supplied by the Claude Agent SDK. | Planned |
| 07 | [Codex SDK](02-agent-sdks/07-codex-sdk/) | Understand programmatic task execution and observable agent sessions. | Planned |
| 08 | [LangGraph](03-orchestration/08-langgraph/) | Model agent workflows as explicit stateful graphs. | Planned |
| 09 | [Microsoft Agent Framework](03-orchestration/09-microsoft-agent-framework/) | Explore framework-managed agent and workflow orchestration. | Planned |
| 10 | [Basic Local RAG](04-retrieval/10-basic-local-rag/) | Understand the core stages of a small local retrieval pipeline. | Planned |
| 11 | [Databricks AI Search](04-retrieval/11-databricks-ai-search/) | Connect an agentic task to managed indexing and retrieval. | Planned |
| 12 | [MLflow 3](05-evaluation/12-mlflow-3/) | Make traces, evaluation criteria, and experiment results observable. | Planned |
| 13 | [Databricks Delta and Unity Catalog](06-data-platform/13-databricks-delta-unity-catalog/) | Use governed data-platform concepts as an agent data foundation. | Planned |
| 14 | [Framework Comparison](07-comparison/14-framework-comparison/) | Compare approaches with consistent tasks, criteria, and evidence. | Planned |
| 15 | [Managed Agent Runtime](08-managed-runtime/15-managed-agent-runtime/) | Understand the transition from a local experiment to managed operation. | Planned |

Experiments should remain small, independent, observable, and replaceable.

The initial shared example will be a tiny synthetic Career Brief task, not VISTA.

No experiment should contain private career data, client information, production credentials, or secrets.
