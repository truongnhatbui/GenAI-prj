# Generative AI (GenAI) Project Folder Structure Template

A production ready template to help you kickstart and organize your Generative AI projects with clarity and scalability in mind.  

Designed to reduce chaos in early development and support long term maintainability with proven structure and practices.

---

## Project Overview

A production ready template for building scalable Generative AI apps — structured, maintainable, and built on real world best practices.

---

## Key Components

```

📁 config/ → YAML config for models, prompts, logging
📁 data/ → Prompts, embeddings, and other dynamic content
📁 examples/ → Minimal scripts to test key features
📁 notebooks/ → Quick experiments and prototyping
📁 tools/ → Registry and implementation of external tools, APIs, and MCP integrations available to agents.
📁 orchestration/ → Defines agent workflows, execution graphs, routing logic, and shared runtime state.
📁 api/ → Service layer exposing agent capabilities through REST/streaming endpoints.
📁 governance/ → Safety, compliance, auditing, and guardrail mechanisms for responsible AI operation.
📁 evals/ → Evaluation framework for measuring agent performance, safety, accuracy, and regressions.
📁 tests/ → Unit, integration, and end-to-end tests
📁 docs/ → Architecture documentation, design decisions, and technical references.

📁 src/ → The core engine — all logic lives here:
├── agents/ → Agent classes: planner, executor, base agent
├──── orchestrator/ → Central planner responsible for task decomposition, routing, and agent coordination.
├──── specialists/ → Domain-specific agents that perform focused tasks such as retrieval, coding, and compliance checks.
├── memory/ → Short-term and long-term memory modules
├── pipelines/ → Chat flows, doc processing, and task routing
├── retrieval/ → Vector search and document lookup
├── skills/ → Extra abilities: web search, code execution
├── vision_audio/ → Multimodal processing: image and audio
├── prompt_engineering/→ Prompt chaining, templates, few-shot logic
├── llm/ → OpenAI, Anthropic, and custom LLM routing
├── fallback/ → Recovery logic when LLMs fail
├── guardrails/ → PII filters, output validation, safety checks
├── handlers/ → Input/output processing and error management
└── utils/ → Logging, caching, rate limiting, token counting

```
---

## Best Practices

- Track prompt versions and results  
- Separate configs using YAML files  
- Structure code by clear module boundaries  
- Cache responses to reduce latency and cost  
- Handle errors with custom exceptions  
- Use notebooks for rapid testing and iteration  
- Monitor API usage and set rate limits  
- Keep code and docs in sync  
- An Orchestrator to break down tasks and coordinate execution
- Specialist Agents for retrieval, coding, compliance, analysis, and domain-specific work
- Tools Layer to connect APIs, databases, MCP servers, and external systems
- Orchestration Layer to manage workflows, routing, and state
- Prompt Library to centralize reusable prompts and templates
- Governance Layer for security, compliance, guardrails, and auditing
- Evaluation Framework to continuously measure accuracy, safety, and performance
- API Layer to expose capabilities across products and teams
- Testing Infrastructure to validate reliability before production
- Documentation that helps new engineers understand the system quickly

---

## Getting Started

1. Clone the repo  
2. Install via `requirements.txt`  
3. Set up model configs  
4. Check sample code  
5. Begin in notebooks  

---

## Development Tips

- Use modular structure  
- Test components early  
- Track with version control  
- Keep datasets fresh  
- Monitor API usage  

---

## Core Files

- `requirements.txt` – Package dependencies  
- `README.md` – Project overview and usage  
- `Dockerfile` – Container build instructions  

---

## License

This project is licensed under the [Apache 2.0 License](https://www.apache.org/licenses/LICENSE-2.0).  
You are free to use, modify, and distribute with minimal restriction.

---
