<!-- # CodeWhisper 🧠💬

CodeWhisper is a conversational AI tool that allows users to interact with GitHub repositories using natural language. It's designed to help you explore large codebases faster, understand complex logic, and get answers to your questions without manually digging through files.

## ✨ Overview

Ever felt lost in a new or massive codebase? CodeWhisper is your smart companion for navigating code. By leveraging the power of Large Language Models (LLMs), it provides a chat interface to "talk" to a repository. Ask questions, get summaries, and find code snippets in a flash.

Why it’s useful:
- **Explore large codebases faster:** No need to `grep` or `find` your way around. Just ask!
- **Understand complex code:** Get explanations for functions, classes, or entire files.
- **Onboard new developers:** Helps new team members get up to speed quickly.

## 🧰 Tech Stack

- **Frontend:** React.js for a clean, modern chat UI.
- **Backend:** LangChain orchestrates the logic between the user, the LLM, and the vector store.
- **LLM:** GPT-4.1 nano provides the conversational intelligence.
- **RAG System:** A dynamic Retrieval-Augmented Generation (RAG) system to fetch relevant code context.

## 🔍 Key Features

- **🧠 Intelligent Query Understanding:** Asks smart questions to understand the repo's structure and code.
- **📂 Context-Aware Response Generation:** Uses a dynamic RAG system to provide answers based on the most relevant parts of the codebase.
- **⚡ Fast Repo Exploration:** Quickly get information about any part of the repository.
- **💬 Clean, Modern Chat UI:** A simple and intuitive interface for interacting with the AI.

## 🚀 How to Use

### 1. Clone the Repository
```bash
git clone https://github.com/your-username/CodeWhisper.git
cd CodeWhisper
```

### 2. Set Up Backend
```bash
cd backend
pip install -r requirements.txt
# Set up your OpenAI API key
export OPENAI_API_KEY='your-api-key'
# Run the backend server
uvicorn main:app --host 0.0.0.0 --port 8000
```

### 3. Set Up Frontend
```bash
cd ../frontend
npm install
# Add your backend API URL to .env
echo "VITE_API_URL=http://localhost:8000" > .env
# Run the frontend development server
npm run dev
```

## ⚙️ Architecture

CodeWhisper is built with a decoupled frontend and backend:
- **Frontend:** A React application that provides the chat interface.
- **Backend:** A FastAPI server that handles user queries.
- **LLM:** GPT-4.1 nano is used for generating responses.
- **Vector Store:** ChromaDB is used to store vector representations of the codebase for efficient retrieval.
- **RAG System:** LangChain's RAG implementation connects the LLM with the vector store to provide context-aware answers.

## 📸 Screenshots

*(placeholder for a GIF of the chat interface in action)*

![CodeWhisper UI](https://i.imgur.com/placeholder.png)

## 📦 Dependencies

- **LangChain:** For building the core RAG pipeline.
- **ChromaDB:** As the vector store for a fast and efficient similarity search.
- **OpenAI API:** To access the GPT-4.1 nano model.
- **React.js:** For the frontend application.
- **FastAPI:** For the backend server.

## 🤖 Example Queries

Here are some questions you can ask CodeWhisper:
- "What does `train.py` do?"
- "Show me all functions that use `load_model()`"
- "Explain the `forward` method in the `ResNet` class."
- "Where is the database connection configured?"

---

Happy coding! 🚀 -->



# CodeWhisper-AI 🧠💬

### AI-Powered Codebase Assistant for GitHub Repositories

![Python](https://img.shields.io/badge/Python-3.10+-blue)
![FastAPI](https://img.shields.io/badge/FastAPI-Backend-green)
![React](https://img.shields.io/badge/React-Frontend-61DAFB)
![LangChain](https://img.shields.io/badge/LangChain-RAG-orange)
![Gemini](https://img.shields.io/badge/Gemini-LLM-purple)
![ChromaDB](https://img.shields.io/badge/ChromaDB-VectorDB-red)

CodeWhisper-AI is an AI-powered codebase assistant that enables developers to interact with GitHub repositories using natural language. Built using Retrieval-Augmented Generation (RAG), LangChain, Gemini, FastAPI, React, and ChromaDB, it helps developers understand unfamiliar codebases, explore project structures, locate relevant files, and retrieve implementation details without manually navigating hundreds of files.

---

## ✨ Overview

Understanding a new repository can be time-consuming and overwhelming. CodeWhisper-AI simplifies repository exploration by allowing developers to chat directly with GitHub repositories.

Simply provide a GitHub repository URL and ask questions such as:

- What does this repository do?
- Explain the project architecture.
- Which files handle authentication?
- Describe a specific class or function.
- Show functions related to model training.
- Explain the workflow of the project.

The system automatically clones the repository, processes its files, generates semantic embeddings, stores them in a vector database, retrieves relevant context, and generates intelligent responses grounded in the repository content.

### Why CodeWhisper-AI?

- 🚀 Explore large codebases faster
- 📖 Understand complex code structures
- 🔍 Find relevant files, functions, and classes instantly
- 👩‍💻 Accelerate developer onboarding
- 🤖 Leverage AI-powered repository understanding
- ⚡ Reduce time spent manually searching through code

---

## 🎯 Project Highlights

- Developed an AI-powered codebase assistant capable of understanding GitHub repositories through natural language interaction.
- Implemented a Retrieval-Augmented Generation (RAG) pipeline using ChromaDB and semantic embeddings.
- Built a repository ingestion pipeline for processing source code and documentation files.
- Designed query classification logic for repository-level, file-level, function-level, and follow-up questions.
- Integrated Google Gemini for contextual reasoning and code understanding.
- Developed a React frontend and FastAPI backend for seamless user interaction.
- Enabled semantic retrieval across large repositories with low-latency responses.
- Built an intelligent retrieval workflow that grounds responses in repository content rather than relying solely on LLM knowledge.

---

## 🚀 Key Features

✅ GitHub Repository Ingestion

✅ Semantic Code Search

✅ Function & Class-Level Understanding

✅ Multi-File Context Retrieval

✅ Query Classification & Routing

✅ ChromaDB Vector Search

✅ Gemini-Powered Reasoning

✅ FastAPI Backend

✅ React Frontend

✅ Retrieval-Augmented Generation (RAG)

✅ Context-Aware Responses

---

## 🧰 Tech Stack

### Frontend

- React.js
- Vite
- Axios
- Modern Responsive UI

### Backend

- FastAPI
- Python

### AI & Retrieval

- LangChain
- Google Gemini
- Google Generative AI Embeddings
- ChromaDB
- Retrieval-Augmented Generation (RAG)

### Development Tools

- Git
- GitHub
- VS Code

---

## ⚙️ Architecture

```text
User Query
    │
    ▼
React Frontend
    │
    ▼
FastAPI Backend
    │
    ▼
GitHub Repository Ingestion
    │
    ▼
Code & Documentation Processing
    │
    ▼
Text Chunking
    │
    ▼
Embedding Generation
    │
    ▼
ChromaDB Vector Store
    │
    ▼
Retriever
    │
    ▼
Gemini LLM
    │
    ▼
Context-Aware Response
```

---

## 🔍 How It Works

### 1. Repository Ingestion

- Accepts a public GitHub repository URL
- Clones the repository locally
- Extracts source code and documentation files
- Builds a repository file symbol table

### 2. Code Processing

- Splits files into manageable chunks
- Generates semantic embeddings
- Stores vectors in ChromaDB for efficient retrieval

### 3. Query Understanding

Questions are classified into:

- Repository-Level Questions
- File-Specific Questions
- Function/Class Questions
- Follow-Up Questions

### 4. Retrieval-Augmented Generation

- Retrieves the most relevant repository context
- Passes retrieved context to Gemini
- Generates repository-grounded responses

---

## 🚀 Installation

### 1. Clone the Repository

```bash
git clone https://github.com/priyanshukumari1000/CodeWhisper-AI.git
cd CodeWhisper-AI
```

### 2. Backend Setup

```bash
cd backend

python -m venv venv

# Windows
venv\Scripts\activate

# Linux / Mac
source venv/bin/activate

pip install -r requirements.txt
```

Create a `.env` file inside the backend directory:

```env
GOOGLE_API_KEY=YOUR_GEMINI_API_KEY
```

Run the backend server:

```bash
python -m uvicorn app.main:app --port 8001
```

### 3. Frontend Setup

```bash
cd frontend

npm install

npm run dev
```

Open:

```text
http://localhost:5173
```

---

## 🚀 Usage

### Step 1

Start the backend server.

### Step 2

Start the frontend application.

### Step 3

Paste a public GitHub repository URL.

### Step 4

Initialize the repository.

### Step 5

Ask questions about the codebase.

### Example Repository

```text
https://github.com/user/project
```

### Example Questions

```text
What does this repository do?

Explain the architecture.

Which files contain API endpoints?

How is authentication implemented?

Show functions related to model training.

Explain the UserService class.

Describe the repository workflow.
```

---

## 📸 Screenshots

### Repository Initialization

![Repository Initialization](assets/img1.png)

### Chat Interface

![Chat Interface](assets/img2.png)

---

## 🤖 Example Queries

### Repository-Level Questions

- What does this project do?
- Explain the architecture of this repository.
- How does the overall workflow function?
- Summarize the project structure.

### File-Level Questions

- Explain the purpose of app.py.
- What does config.py contain?
- Describe the responsibilities of main.py.

### Function & Class Questions

- Explain the UserService class.
- How does the load_model() function work?
- Show all functions related to authentication.
- Describe the repository ingestion pipeline.

### Follow-Up Questions

- Can you explain that in more detail?
- Which file contains that implementation?
- What dependencies are involved?
- Show related files.

---

## 📂 Project Structure

```text
CodeWhisper-AI/
│
├── backend/
│   ├── app/
│   ├── requirements.txt
│   └── .env
│
├── frontend/
│   ├── src/
│   ├── public/
│   └── package.json
│
├── assets/
│   ├── img1.png
│   └── img2.png
│
├── README.md
└── .gitignore
```

---

## 📦 Core Dependencies

- LangChain
- ChromaDB
- FastAPI
- React.js
- Google Generative AI
- Gemini API
- GitPython
- Pydantic

---

## 🔮 Future Improvements

- Support for private repositories
- Repository visualization and dependency graphs
- Multi-repository querying
- Conversation persistence
- Docker deployment
- Advanced code summarization
- Repository relationship mapping
- Deployment on cloud platforms

---

## 👩‍💻 Author

### Priyanshu Kumari

AI Developer | Machine Learning Enthusiast | Undergraduate Researcher

**Research Interests**
- Generative AI
- Retrieval-Augmented Generation (RAG)
- Deep Learning
- Large Language Models (LLMs)
- AI for Security
- Intelligent Developer Tools

**GitHub:** https://github.com/priyanshukumari1000

---

⭐ If you found this project useful, consider starring the repository.

Happy Coding! 🚀