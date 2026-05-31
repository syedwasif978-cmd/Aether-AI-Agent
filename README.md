<div align="center">

# 🌌 Aether AI Agent
### The Autonomous Data Intelligence Engine for the Modern Enterprise

<br/>

[![Python 3.10+](https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://python.org)
[![DeepSeek V3](https://img.shields.io/badge/DeepSeek_V3-SOTA_Reasoning-6366F1?style=for-the-badge)](https://deepseek.com)
[![LangChain](https://img.shields.io/badge/LangChain-Agentic_Orchestration-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white)](https://langchain.com)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Enterprise_Ready-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)](https://postgresql.org)
[![Security: SOC2 Ready](https://img.shields.io/badge/Security-SOC2_Ready-success?style=for-the-badge)](https://github.com/jamarius-fortson/Aether-AI-Agent)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge)](./LICENSE)

<br/>

> **"Democratizing data intelligence through autonomous reasoning."**

**Aether Intelligence** is a production-grade, autonomous data agent that bridges the gap between natural language and complex relational databases. Unlike traditional NL-to-SQL tools, Aether utilizes a **ReAct (Reasoning and Acting) framework** to perform schema introspection, multi-step query planning, and self-correction, delivering high-fidelity insights and interactive visualizations in seconds.

[**Explore Architecture**](#-system-architecture) • [**Security Blueprint**](#-security--integrity) • [**Quick Start**](#-deployment-guide) • [**Roadmap**](#-future-roadmap)

---

</div>

## 💎 The Engineering Vision

In modern enterprises, data is often locked behind SQL proficiency gates. Analysts waste ~40% of their time writing boilerplate queries, while stakeholders wait days for simple insights. 

**Aether Intelligence** solves this by providing:
- **Zero-Barrier Access**: Ask questions in plain English; get validated results and charts.
- **Autonomous Reasoning**: The agent doesn't just guess; it *understands* the schema through iterative introspection.
- **Enterprise Security**: Dual-layer SQL injection protection and read-only enforcement by design.
- **Production Scalability**: Built with a modular architecture supporting SQLite for prototyping and PostgreSQL for production.

---

## ✨ Core Capabilities

### 🧠 Advanced ReAct Reasoning Engine
Aether employs a sophisticated reasoning loop that mimics a human data scientist:
1.  **Observational Schema Mapping**: Automatically scans table definitions, column types, and foreign key relationships.
2.  **Iterative Query Synthesis**: Drafts, validates, and refines SQL queries before execution.
3.  **Cross-Functional JOIN Logic**: Intelligently resolves relationships across normalized tables without manual mapping.
4.  **Executive Insight Generation**: Translates raw data into business-relevant narratives.

### 📊 Intelligent Visualization Layer
The `ResultVisualizer` engine dynamically selects the optimal UI component based on data distribution:
- **Time-Series Analysis**: Spline-based line charts for trend detection.
- **Categorical Comparisons**: Donut and Bar charts with high-contrast, premium color palettes.
- **Correlation Mapping**: Scatter plots for multi-dimensional relationship analysis.
- **Summary Metrics**: Real-time calculation of totals, averages, and growth indices.

### 🛡️ Hardened Security Architecture
We treat data integrity as a first-class citizen:
- **Lexical Audit (Layer 1)**: Immediate rejection of malicious patterns (DROP, DELETE, TRUNCATE) at the input level.
- **Execution Proxy (Layer 2)**: All queries are routed through a `SafeSQLExecutor` that enforces `SELECT`-only privileges and global `LIMIT 100` constraints.
- **Environment Isolation**: Secure credential management via `.env` integration.

---

## 🏗️ System Architecture

```mermaid
graph TD
    User([User Prompt]) --> Security1{Lexical Audit}
    Security1 -- Blocked --> Error[Security Alert]
    Security1 -- Validated --> Agent[Aether Core Agent]
    
    subgraph "Reasoning Loop (ReAct)"
        Agent --> Schema[Schema Inspector]
        Schema --> Agent
        Agent --> Planner[Query Planner]
        Planner --> Agent
    end
    
    Agent --> Tool[Safe SQL Executor]
    Tool --> DB[(Product DB)]
    DB --> Tool
    Tool -- Result Set --> Viz[Visualizer Engine]
    
    Viz --> UI[Streamlit Dashboard]
    Agent -- Chain of Thought --> UI
    UI --> User
```

### Technical Stack
- **Core Orchestration**: LangChain (Agentic Workflows)
- **Neural Core**: DeepSeek V3 (State-of-the-art Reasoning)
- **Database Logic**: SQLAlchemy & Pandas
- **Visualization**: Plotly Premium Dark
- **UI Framework**: Streamlit with Custom Glassmorphism CSS

---

## 🚀 Deployment Guide

### Prerequisites
- Python 3.10 or higher
- DeepSeek API Key ([Platform](https://platform.deepseek.com))

### 1. Environment Setup
```bash
git clone https://github.com/jamarius-fortson/Aether-AI-Agent.git
cd Aether-AI-Agent
python -m venv venv
source venv/bin/activate  # Windows: venv\\Scripts\\activate
pip install -r requirements.txt
```

### 2. Configuration
Create a `.env` file in the root directory:
```env
DEEPSEEK_API_KEY=your_secure_api_key_here

# For Production PostgreSQL (Optional)
# DATABASE_TYPE=postgresql
# POSTGRES_DB_URL=postgresql://user:password@host:5432/dbname
```

### 3. Launching the Engine
```bash
# Initialize demo synthesis database
python setup_db.py

# Launch the intelligence interface
streamlit run app.py
```

---

## 💡 Industry Use Cases & Examples

| Category | Example Question | Under the Hood |
| :--- | :--- | :--- |
| **Sales Performance** | "What is the total revenue per country for the last 90 days?" | `JOIN` orders & customers + `GROUP BY` country + `WHERE` date filter. |
| **User Churn** | "List customers who spent more than $5000 but haven't ordered in 60 days." | Subquery/Aggregation + Date comparison logic. |
| **Inventory** | "Which product categories have the highest price variance?" | `STDDEV` or Min/Max logic with categorical grouping. |
| **Trends** | "Show monthly sales growth for the Electronics category." | Time-series conversion + percentage change calculation. |

---

## 📂 Project Structure & Governance

```text
Aether-AI-Agent/
├── agent.py             # Core Intelligence Logic (ReAct Framework)
├── tools.py             # Security-Hardened Database Proxies (SafeSQLExecutor)
├── visualizer.py        # Dynamic Chart Synthesis Engine (Auto-selection logic)
├── app.py               # Premium Streamlit Interface (Glassmorphism & UX)
├── setup_db.py          # Synthetic Data Generator (40 Customers, 250 Orders)
├── test_agent.py        # CI/CD Validation Suite (Core Smoke Tests)
└── requirements.txt     # Enterprise Dependency Manifest
```

### Demo Data Schema (E-Commerce)
- **`customers`**: Profiles with segmentation (Corporate, Retail, etc.) and geographic data.
- **`products`**: Catalog with hierarchical categories (Electronics, Furniture) and pricing metrics.
- **`orders`**: Real-time transaction logs with shipping statuses and financial totals.

---

## 🗺️ Future Roadmap

### 📦 Phase 1: Knowledge Expansion (Complete)
- [x] Multi-table JOIN resolution.
- [x] Conversational memory integration (5-entry sliding window).
- [x] Automated visualization selection (Timeline/Bar/Donut/Scatter).

### 🚀 Phase 2: Intelligence Orchestration (Q4 2026)
- [ ] **Multi-Agent Swarm**: Specialized agents for query generation vs. post-processing logic.
- [ ] **Vector Schema Pruning**: Embeddings-based table discovery for massive warehouses.
- [ ] **Semantic Caching**: LLM-based query result caching for instant repeated answers.

### 🏢 Phase 3: Enterprise ecosystem (Q2 2027)
- [ ] **RBAC (Role Based Access)**: Column-level security and user-specific data masking.
- [ ] **Cloud Connectors**: Seamless integration with Snowflake, BigQuery, and Redshift.
- [ ] **Export Center**: One-click professional PDF and Excel report generation.

---

## 🤝 Contributing to Aether

We welcome contributions from the global engineering community. 
1. **Fork & Branch**: Create a feature branch from `main`.
2. **Adhere to Standards**: Use Python type hints and Pydantic for data validation.
3. **Commit often**: Use [Conventional Commits](https://www.conventionalcommits.org/).

---

## 📄 License

Aether Intelligence is open-source software licensed under the **MIT License**.

Built with ❤️ by [Jamarius](https://github.com/jamarius-fortson/)

<div align="center">
<br/>
<i>Empowering humans to speak the language of data.</i>
<br/>
<br/>

[![GitHub Stars](https://img.shields.io/github/stars/jamarius-fortson/Aether-AI-Agent?style=social)](https://github.com/jamarius-fortson/Aether-AI-Agent)
</div>
