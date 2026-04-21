# Azure-AI-Engineering
# 🤖 Azure AI Engineering — Learning & Portfolio Hub

> A curated collection of hands-on projects, notes, and experiments covering the Azure AI Engineering stack — built with real-world open datasets and designed to solve practical problems.

[![Azure AI](https://img.shields.io/badge/Azure-AI%20Foundry-0078D4?style=flat&logo=microsoftazure&logoColor=white)](https://azure.microsoft.com/en-us/products/ai-foundry)
[![Azure OpenAI](https://img.shields.io/badge/Azure-OpenAI-412991?style=flat&logo=openai&logoColor=white)](https://azure.microsoft.com/en-us/products/ai-services/openai-service)
[![Python](https://img.shields.io/badge/Python-3.11+-3776AB?style=flat&logo=python&logoColor=white)](https://www.python.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

---

## 📌 About This Repo

This repository is my personal learning and portfolio space for **Azure AI Engineering**. It covers core concepts, architecture patterns, and end-to-end projects using Azure's AI stack — from prompt engineering to autonomous AI agents.

All projects use **open datasets** (gov.uk, data.world, ONS, DWP) and are built in **Python**, making them reproducible and portfolio-ready.

---

## 🗂️ Repository Structure

```
azure-ai-engineering/
│
├── 00_fundamentals/               # Core concepts & setup guides
│   ├── azure_openai_quickstart/
│   ├── ai_foundry_setup/
│   └── prompt_engineering/
│
├── 01_rag_and_search/             # Retrieval-Augmented Generation
│   ├── azure_ai_search_basics/
│   ├── vector_indexing/
│   └── rag_pipeline/
│
├── 02_ai_agents/                  # Azure AI Foundry Agents
│   ├── function_calling/
│   ├── multi_agent_orchestration/
│   └── agent_with_tools/
│
├── 03_semantic_models/            # Semantic layers over open data
│   ├── pandas_semantic_layer/
│   └── nl_to_sql/
│
├── 04_open_data_projects/         # End-to-end portfolio projects
│   ├── nhs_waiting_times_agent/
│   ├── uk_road_safety_agent/
│   ├── benefits_qa_bot/
│   └── carbon_emissions_tracker/
│
├── 05_mlops_and_pipelines/        # Automation & deployment
│   ├── github_actions_workflows/
│   ├── azure_ml_pipelines/
│   └── scheduled_agents/
│
└── resources/                     # Useful links, cheat sheets, diagrams
```

---

## 🚀 Projects

| # | Project | Dataset | Azure Services | Status |
|---|---------|---------|----------------|--------|
| 1 | [NHS Waiting Times AI Agent](./04_open_data_projects/nhs_waiting_times_agent/) | NHS RTT (gov.uk) | AI Foundry, Azure OpenAI, AI Search | 🔨 In Progress |
| 2 | [UK Road Safety Insight Agent](./04_open_data_projects/uk_road_safety_agent/) | STATS19 (gov.uk) | Azure OpenAI, AI Foundry | 🔨 In Progress |
| 3 | [Benefits & Cost of Living Q&A Bot](./04_open_data_projects/benefits_qa_bot/) | DWP Stat Xplore, ONS | AI Search (RAG), Azure OpenAI | 📋 Planned |
| 4 | [Carbon Emissions Tracker & Forecaster](./04_open_data_projects/carbon_emissions_tracker/) | DESNZ (gov.uk), data.world | Azure OpenAI, Azure ML | 📋 Planned |

---

## 🧠 Topics Covered

### Azure AI Foundry & Agents
- Creating and deploying AI agents
- Function calling & tool use
- Multi-agent orchestration patterns
- Agentic workflows with open data

### Azure OpenAI
- GPT-4o for analysis and summarisation
- Prompt engineering best practices
- Structured outputs & JSON mode
- Embeddings and semantic search

### Azure AI Search
- Vector indexing and hybrid search
- RAG pipeline architecture
- Indexing open datasets (CSV, JSON, PDF)

### Semantic Models & NL2SQL
- Building semantic layers over Pandas DataFrames
- Natural language to SQL with Azure OpenAI
- Query intent classification

### MLOps & Automation
- GitHub Actions for scheduled AI pipelines
- Azure ML pipelines for model deployment
- Auto-updating README summaries from agents

---

## 🛠️ Tech Stack

| Layer | Tools |
|-------|-------|
| Language | Python 3.11+ |
| AI Services | Azure OpenAI (GPT-4o), Azure AI Foundry, Azure AI Search |
| Data | gov.uk open data, data.world, ONS, DWP Stat Xplore |
| UI | Streamlit, Chainlit |
| Automation | GitHub Actions, Azure ML Pipelines |
| Notebooks | Jupyter |

---

## ⚙️ Getting Started

### Prerequisites
```bash
# Clone the repo
git clone https://github.com/YOUR_USERNAME/azure-ai-engineering.git
cd azure-ai-engineering

# Create a virtual environment
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate

# Install base dependencies
pip install -r requirements.txt
```

### Environment Variables
Create a `.env` file in the root (never commit this):
```env
AZURE_OPENAI_ENDPOINT=https://YOUR_RESOURCE.openai.azure.com/
AZURE_OPENAI_API_KEY=your_api_key_here
AZURE_OPENAI_DEPLOYMENT=gpt-4o
AZURE_AI_SEARCH_ENDPOINT=https://YOUR_SEARCH.search.windows.net
AZURE_AI_SEARCH_KEY=your_search_key_here
AZURE_AI_FOUNDRY_PROJECT=your_project_name
```

---

## 📚 Learning Resources

- [Azure AI Foundry Docs](https://learn.microsoft.com/en-us/azure/ai-foundry/)
- [Azure OpenAI Service Docs](https://learn.microsoft.com/en-us/azure/ai-services/openai/)
- [Azure AI Search Docs](https://learn.microsoft.com/en-us/azure/search/)
- [gov.uk Open Data](https://www.data.gov.uk/)
- [data.world UK Datasets](https://data.world/datasets/uk)
- [ONS Open Data](https://www.ons.gov.uk/data)

---

## 🗺️ Roadmap

- [x] Repo structure & README
- [ ] Azure OpenAI quickstart notebook
- [ ] NHS Waiting Times Agent — v1
- [ ] UK Road Safety Agent — v1
- [ ] RAG pipeline with AI Search
- [ ] Multi-agent orchestration demo
- [ ] Benefits Q&A Bot — v1
- [ ] Carbon Emissions forecasting pipeline
- [ ] Full write-up blog posts for each project

---

## 🤝 Contributing

This is a personal learning repo, but suggestions and ideas are welcome! Feel free to open an issue or discussion.

---

## 📄 License

MIT License — see [LICENSE](LICENSE) for details.

---

## 👋 Connect

If you found this useful or are working on similar things, let's connect!

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/YOUR_PROFILE)
[![GitHub](https://img.shields.io/badge/GitHub-Follow-181717?style=flat&logo=github&logoColor=white)](https://github.com/YOUR_USERNAME)

> ⭐ Star this repo if you find it helpful — it helps others discover it too!
