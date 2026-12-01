# 🇧🇩 Bangladesh AI Agent

**An AI-Powered Multi-Tool Assistant for Bangladesh**

Developed by **Nahida Zaman Urmi**

## 📌 Project Overview

Bangladesh AI Agent is an AI-powered assistant designed to provide information about educational institutions, hospitals, and restaurants across Bangladesh. It combines structured SQLite databases with web search capabilities to retrieve relevant information based on user queries.

The agent uses LangChain to connect different tools and Groq as its Large Language Model (LLM). It automatically selects the appropriate database tool or web search tool depending on the user's question.

## ✨ Key Features

- **Educational Institution Search:** Retrieve information about educational institutions across Bangladesh.
- **Hospital Search:** Find hospitals using available location and institutional information.
- **Restaurant Search:** Retrieve restaurant names, addresses, ratings, and other available details.
- **Web Search Integration:** Search the internet for general knowledge and current information using Tavily.
- **Intelligent Tool Routing:** Automatically selects the relevant tool based on the user's query.
- **Natural Language Interaction:** Allows users to ask questions in natural language and receive clear responses.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| Google Colab | Development environment |
| LangChain | AI agent and tool integration |
| Groq LLM | Language model |
| Tavily Search | Web search integration |
| SQLite | Database management |
| Pandas | Data processing |
| Hugging Face Datasets | Dataset collection |

## 📂 Datasets

This project uses the following datasets from Hugging Face:

1. **Educational Institutions of Bangladesh**  
   https://huggingface.co/datasets/Mahadih534/Institutional-Information-of-Bangladesh

2. **Bangladeshi Hospitals**  
   https://huggingface.co/datasets/Mahadih534/all-bangladeshi-hospitals

3. **Bangladeshi Restaurants**  
   https://huggingface.co/datasets/Mahadih534/Bangladeshi-Restaurant-Data

## 🗄️ Database Information

Three separate SQLite databases were created:

| Database File | Table Name | Records |
|---|---|---:|
| institutions.db | institutions | 34,901 |
| hospitals.db | hospitals | 38,886 |
| restaurants.db | restaurants | 10,758 |

## 🏗️ Project Structure

```text
Bangladesh_AI_Agent/
│
├── Bangladesh_AI_Agent.ipynb
├── institutions.db
├── hospitals.db
├── restaurants.db
└── README.md
```

## ⚙️ Installation & Usage

1. Clone or download this repository.
2. Open `Bangladesh_AI_Agent.ipynb` using Google Colab.
3. Run the installation and import cells.
4. Provide your Groq API key and Tavily API key when prompted.
5. Execute the notebook cells sequentially.
6. Start asking questions about Bangladesh.

## 💬 Example Queries

```text
Find 5 educational institutions in Barguna district.

Find 5 hospitals in Dhaka district.

Find 5 restaurants in Dhaka.

Who is the current Prime Minister of Bangladesh?
```

## 🔑 API Configuration

The project requires:

- Groq API Key
- Tavily API Key

API keys are collected securely at runtime using `getpass`. Never upload API keys or other credentials to a public repository.

## 🧪 Testing

The agent was tested with queries covering all three database tools and web search.

- Educational institution search — Passed
- Hospital search — Passed
- Restaurant search — Passed
- General web search — Passed
- AI agent tool routing — Passed

## ⚠️ Disclaimer

Database information depends on the original datasets and may not represent the latest real-world updates. Web search responses depend on the availability and reliability of external sources.

## 👩‍💻 Author

**Nahida Zaman Urmi**

AI & Machine Learning Enthusiast  
Bangladesh

---

*Developed as a project exploring AI agents, database integration, and web-based information retrieval.*