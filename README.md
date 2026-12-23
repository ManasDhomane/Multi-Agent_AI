# 🤖 Multi-Agent AI Research System

An AI-powered research automation system that uses multiple specialized AI agents to search, analyze, summarize, and generate structured research reports with minimal human intervention.

## 🚀 Overview

The **Multi-Agent AI Research System** automates the research process using a multi-agent architecture. Instead of relying on a single AI model, the system coordinates multiple specialized agents to perform different research tasks, improving the organization and quality of generated reports.

The system uses LangChain, LangGraph, and the Tavily Search API to collect information, analyze relevant content, generate reports, and review the final output.

## ✨ Key Features

- 🔍 **Search Agent:** Searches the web and collects relevant research information using Tavily API.
- 📖 **Reader Agent:** Reads and analyzes retrieved information.
- ✍️ **Writer Agent:** Generates structured and informative research reports.
- 🧐 **Critic Agent:** Reviews generated content and provides feedback to improve quality.
- 🔄 **Multi-Agent Coordination:** Coordinates specialized agents through an automated workflow.
- 📊 **Interactive Interface:** Provides a user-friendly interface using Streamlit.
- ⚡ **Automated Research:** Reduces manual effort in information gathering and report generation.

## 🏗️ System Architecture

The system consists of four specialized AI agents coordinated through a research pipeline.

```text
          User Research Query
                  |
                  v
             Search Agent
                  |
                  v
             Reader Agent
                  |
                  v
             Writer Agent
                  |
                  v
             Critic Agent
                  |
                  v
          Final Research Report
```

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| LangChain | LLM application framework |
| LangGraph | Multi-agent workflow orchestration |
| Tavily API | Web search and information retrieval |
| Streamlit | Interactive user interface |
| LLM API | AI-powered reasoning and content generation |

## 📂 Project Structure

```text
Multi-Agent_AI/
│
├── agents.py          # Specialized AI agents
├── tools.py           # Search and research tools
├── pipeline.py        # Multi-agent workflow
├── app.py             # Streamlit application
├── requirements.txt   # Project dependencies
├── .gitignore
└── README.md
```

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/ManasDhomane/Multi-Agent_AI.git
```

### 2. Navigate to the Project Directory

```bash
cd Multi-Agent_AI
```

### 3. Create a Virtual Environment

```bash
python -m venv venv
```

Activate the environment:

**Windows:**
```bash
venv\Scripts\activate
```

**macOS/Linux:**
```bash
source venv/bin/activate
```

### 4. Install Dependencies

```bash
pip install -r requirements.txt
```

### 5. Configure API Keys

Create a `.env` file in the project root and add the API keys required by your implementation.

```env
TAVILY_API_KEY=your_tavily_api_key
OPENAI_API_KEY=your_llm_api_key
```

Keep your API keys private. Never commit your `.env` file to GitHub.

### 6. Run the Application

```bash
streamlit run app.py
```

Open the local URL displayed in your terminal to access the application.

## 🔄 How It Works

1. **User Input:** The user enters a research topic or query.
2. **Information Retrieval:** The Search Agent retrieves relevant information from the web.
3. **Content Analysis:** The Reader Agent analyzes the retrieved information.
4. **Report Generation:** The Writer Agent creates a structured research report.
5. **Quality Review:** The Critic Agent evaluates the generated report.
6. **Final Output:** The system presents the generated research report.

## 🎯 Use Cases

- Academic and technical research
- Industry and market research
- Topic exploration and analysis
- Automated information gathering
- Research report generation

## 🔮 Future Enhancements

- Add PDF and document-based research.
- Implement source citations and reference management.
- Improve agent collaboration and feedback loops.
- Add research history and report export functionality.
- Integrate additional LLM providers.

## 👨‍💻 Author

**Manas Dhomane**

Computer Engineering Student | AI & Full-Stack Development

- GitHub: [@ManasDhomane](https://github.com/ManasDhomane)
- Project Repository: [Multi-Agent AI Research System](https://github.com/ManasDhomane/Multi-Agent_AI)

---

⭐ If you find this project interesting, consider giving it a star!
