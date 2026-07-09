# ResearchMind 🔬 · AI Multi-Agent Research System

An automated Multi-Agent AI System built from scratch using LangChain, Mistral AI, and Tavily Search. The system features a responsive, dark-themed Streamlit UI where multiple specialized AI agents collaborate sequentially as an intelligent pipeline to search, scrape, write, and automatically review comprehensive reports on any chosen topic.

---

## 🚀 Architecture & Agent Breakdown

The system is constructed around a collaborative multi-agent pattern. Instead of a single LLM trying to do everything, four specialized steps ensure deep, reliable analysis:

1. **Search Agent (Tavily Integration):** Takes the main research topic, optimizes search strings, and hits the live web to fetch relevant references and metadata.
2. **Reader Agent (Scraping Protocol):** Evaluates the raw search outcomes, identifies the most high-value target URLs, and extracts core markdown contents from deep within the web pages.
3. **Writer Chain (Report Engine):** Takes the structured context from both search maps and deep scrapes to synthesize a beautifully formatted markdown report.
4. **Critic Chain (Editorial Reviewer):** Acts as a quality filter, validating formatting, source accuracy, and providing critical revision details.

---

## 🛠️ Tools, Technologies & Dependencies

This system leverages modern engineering tools and frameworks to maintain performance and modularity:

* **Core Architecture Framework:** `LangChain` & `LangChain-Community` (Agent management & execution graph mechanics).
* **LLM Model Ecosystem:** `ChatMistralAI` utilizing high-efficiency semantic processing models (`mistral-small-latest`).
* **Search Infrastructure:** `Tavily API` (Tailored, noise-free AI search routing).
* **Frontend Dashboard Interface:** `Streamlit` (Injected with a responsive custom CSS dark layout theme and dynamic visual session-state pipeline tracking).
* **Web Extraction Utilities:** `BeautifulSoup4`, `requests`, and `lxml` parsing engines.
* **Package & Environment Manager:** `uv` (Fast package parsing and reproducible virtual environment control).

---

## 📦 Local Installation & Setup Guide

### 1. Project Replication
```bash
git clone [https://github.com/shanibokde/multi-agent-research-system.git](https://github.com/shanibokde/multi-agent-research-system.git)
cd multi-agent-research-system