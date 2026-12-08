# Hi there 👋, I'm Oscar Curto

I'm an **AI Engineer at Provectus** in Madrid with 5+ years of experience building software and AI for regulated industries, first in **pharmaceutical manufacturing** and now in **banking**. Today I build agentic systems, production RAG and LLM evaluation with Python, Go, PyTorch, LangGraph and AWS. Next, I want to build AI systems that stay reliable at scale, and that is what my road to Staff Engineer is about.

A few things I've shipped:

- 🏦 A digital twin platform that models **1M+ banking customers** to simulate how they respond to personalized products, raising offer acceptance by **10%**.
- 🧾 A serverless pipeline that turns invoice photos into pre-filled bank transfers, processing **300K invoices a month** in production at **90% field-level accuracy**.
- 🧪 A benchmark of fine-tuned open-weight LLMs against Claude Haiku on **4× A10G GPUs**, comparing quality, latency and throughput to choose models for production.
- 🤖 A **10-agent** cloud-migration copilot that turns plain-language requirements into AWS architectures, effort estimates and three-year cost projections.
- 💊 Manufacturing workflows standardized across **12 global pharma sites**, and equipment commissioned for **Moderna's COVID-19 vaccine**.

## 🚀 About Me

- 🔭 I'm currently working at **Provectus**, building GenAI for banking and financial services: multi-agent workflows, document processing and provider-agnostic LLM platforms.
- 🌱 I'm on the road to **Staff Engineer**, going deeper into scalability, event-driven architectures, distributed systems, resilience and observability.
- 👯 I'd love to collaborate on production RAG for regulated industries, agentic workflows with real guardrails and open-source tools for evaluating LLMs.
- 💬 Ask me about RAG and retrieval evaluation, multi-agent systems, fine-tuning and serving LLMs, AWS serverless, or what happens when an ingestion pipeline sees the same message twice.
- ⚗️ I'm a chemical engineer by training. Years of GMP in pharma taught me that if it isn't documented, it didn't happen, and I still build that way.
- 🎓 Master's in Data Science, Machine Learning and Advanced AI (MBIT) · 🏅 AWS Certified Solutions Architect – Associate
- 🌍 Spanish (native) · English (professional) · German (A1)
- 📍 Based in **Madrid, Spain**
- 📫 Reach me at **[oscarcurtogarcia@gmail.com](mailto:oscarcurtogarcia@gmail.com)** or on **[LinkedIn](https://www.linkedin.com/in/oscarcurtogarcia/)**

## 🧭 Road to Staff Engineer

Production RAG, agentic systems and LLM evaluation are my day-to-day work. Staff Engineer is the direction I'm growing in: owning how those systems behave in production, making trade-offs explicit and leaving systems that other teams can run. This is the engineering I'm investing in:

- ⚡ **Scalability:** running LLM workloads for 1M+ customers with batch inference, and measuring latency and throughput before choosing a model.
- 📨 **Event-driven architectures:** RAG ingestion with S3 events, SQS and Lambda that absorbs duplicates, outages and backlogs.
- 🌐 **Distributed systems:** at-least-once delivery makes duplicates normal, so I use job leases and conditional writes to stop stale workers from overwriting newer work.
- 🛡️ **Resilience:** agents and pipelines that isolate failures, retry safely and recover when a provider goes down.
- 🔭 **Observability:** alerts, runbooks and reconciliation reports that show what a pipeline didn't process, not only what it did.

I practice this in the open in my [Event-Driven RAG Ingestion Lab](https://github.com/oscarcurtog/event-driven-rag-ingestion-lab), with architecture decision records, runbooks and a production-readiness review next to the code.

## 🛠️ Tech Stack

- **Languages:** ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square)
- **GenAI & agents:** ![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langgraph&logoColor=white) ![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white) ![LangSmith](https://img.shields.io/badge/LangSmith-1C3C3C?style=flat-square&logo=langchain&logoColor=white) ![Google ADK](https://img.shields.io/badge/Google%20ADK-4285F4?style=flat-square&logo=google&logoColor=white) ![MCP](https://img.shields.io/badge/MCP-000000?style=flat-square&logo=modelcontextprotocol&logoColor=white)
- **LLM training & serving:** ![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white) ![Hugging Face](https://img.shields.io/badge/Hugging%20Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black) ![vLLM](https://img.shields.io/badge/vLLM-30A2FF?style=flat-square&logo=vllm&logoColor=white) ![MLflow](https://img.shields.io/badge/MLflow-0194E2?style=flat-square&logo=mlflow&logoColor=white)
- **AWS & data:** ![Amazon Bedrock](https://img.shields.io/badge/Amazon%20Bedrock-232F3E?style=flat-square) ![AWS Lambda](https://img.shields.io/badge/AWS%20Lambda-232F3E?style=flat-square) ![Amazon SQS](https://img.shields.io/badge/Amazon%20SQS-232F3E?style=flat-square) ![Amazon S3](https://img.shields.io/badge/Amazon%20S3-232F3E?style=flat-square) ![DynamoDB](https://img.shields.io/badge/DynamoDB-232F3E?style=flat-square) ![PostgreSQL + pgvector](https://img.shields.io/badge/PostgreSQL%20%2B%20pgvector-4169E1?style=flat-square&logo=postgresql&logoColor=white)
- **Engineering:** ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white) ![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white) ![Ruff](https://img.shields.io/badge/Ruff-D7FF64?style=flat-square&logo=ruff&logoColor=black) ![uv](https://img.shields.io/badge/uv-DE5FE9?style=flat-square&logo=uv&logoColor=white)

## 🧪 Featured Projects

**📥 [Event-Driven RAG Ingestion Lab](https://github.com/oscarcurtog/event-driven-rag-ingestion-lab)** · Python · AWS on LocalStack

- **Problem:** RAG answers depend on ingestion, and real pipelines see duplicate events, failed deliveries, provider outages and index changes.
- **What I built:** S3 events flow through SQS and Lambda into a DynamoDB processing ledger with job leases, a dead-letter queue, reconciliation reports and a blue-green index migration demo.
- **What you can check:** results from recorded runs, such as a five-minute embedding outage with 1,000 queued messages drained after recovery, plus ADRs, runbooks and a [five-minute walkthrough](https://github.com/oscarcurtog/event-driven-rag-ingestion-lab/blob/main/docs/interview.md). The unit tests run without LocalStack.

**⚖️ [EU Financial Regulation RAG Foundation](https://github.com/oscarcurtog/Bank_regulatory)** · Python · pgvector · CI

- **Problem:** compliance questions need answers that cite the exact article, and every citation has to be verified before anyone relies on it.
- **What I built:** the engineering foundation over DORA, MiCA and PSD2 (331 articles): verified ingestion from EUR-Lex, a legal-hierarchy parser, structural chunking, a judged retrieval benchmark, pre-registered retrieval and generation experiments, a pgvector index and Pydantic data contracts.
- **What you can check:** an honest status section (retrieval selected, generation evaluated, no user-facing answers yet), documented limitations, Docker images and green GitHub Actions CI with 1,500+ passing tests. Clone it and run the checks with uv.

**📝 [Release Note Agent](https://github.com/oscarcurtog/release-note-agent)** · Python · Amazon Bedrock · GitHub MCP

- **Problem:** release notes get written at the end, from memory, even though the pull requests already hold the details.
- **What I built:** a CLI agent that reads PR context through GitHub MCP with a REST fallback, drafts structured release notes with Amazon Bedrock, validates the output and posts a preview. Publishing to a GitHub Release is a separate command, gated by the user's repository role and an idempotency key.
- **What you can check:** the CLI's `--help`, the prompts and output validation, and the publishing safeguards. Inspecting a real PR needs a GitHub token, and drafting needs Bedrock access.

**More on my profile**

- 🧰 [uv Guide](https://github.com/oscarcurtog/uv-guide) · [Ruff Guide](https://github.com/oscarcurtog/ruff-guide): step-by-step guides in Spanish for reproducible Python projects and fast linting and formatting, from the first command to CI.
- 📊 [FIFA 21 EDA](https://github.com/oscarcurtog/fifa_21_notebook_EDA) · [Wine Quality](https://github.com/oscarcurtog/PC1_Wine_Quality): data cleaning and exploratory analysis of 18,979 messy player records, and a group project predicting wine quality with regression and classification.

## 📊 GitHub Stats

<p>
  <a href="https://github.com/oscarcurtog"><img width="415" alt="Oscar Curto's GitHub stats" src="https://helio-github-stats.vercel.app/api?username=oscarcurtog&amp;show_icons=true&amp;theme=radical&amp;hide_border=true&amp;count_private=true&amp;card_width=437" /></a>
  <a href="https://github.com/oscarcurtog"><img width="415" alt="Oscar Curto's GitHub contribution streak" src="https://streak-stats.demolab.com/?user=oscarcurtog&amp;theme=radical&amp;hide_border=true&amp;card_width=437" /></a>
</p>

<p>
  <a href="https://github.com/oscarcurtog"><img width="100%" alt="Oscar Curto's GitHub contribution calendar for the past year" src="https://ghchart.rshah.org/fe428e/oscarcurtog" /></a>
</p>

<p>
  <a href="https://github.com/oscarcurtog?tab=repositories"><img width="415" alt="Most used languages in Oscar Curto's public repositories" src="https://helio-github-stats.vercel.app/api/top-langs/?username=oscarcurtog&amp;layout=compact&amp;theme=radical&amp;hide_border=true&amp;card_width=437" /></a>
</p>

## 📫 Let's Connect

[![LinkedIn](https://img.shields.io/badge/LinkedIn-oscarcurtogarcia-0A66C2?style=flat-square)](https://www.linkedin.com/in/oscarcurtogarcia/)
[![Email](https://img.shields.io/badge/Email-oscarcurtogarcia%40gmail.com-D14836?style=flat-square)](mailto:oscarcurtogarcia@gmail.com)
