# Conversational AI with LangChain and Groq (LLaMA 3.3 70B)

## 📌 Project Overview

This project demonstrates how to build a conversational AI system using **LangChain** integrated with **Groq's LLaMA 3.3 70B model**.

The notebook walks through:

* Basic LLM invocation
* Chat without memory (stateless interaction)
* Chat with manual conversation history
* Prompt templates for structured prompting
* Session-based memory using LangChain

---

## 🚀 Technologies Used

* Python
* LangChain
* Groq API
* LLaMA 3.3 70B Versatile
* Jupyter Notebook

---

## 🏗 Features Implemented

### 1️⃣ Basic Chat (Without Memory)

Sends independent queries to the model without storing history.

### 2️⃣ Chat With Manual Memory

Maintains conversation context using:

* `HumanMessage`
* `AIMessage`

### 3️⃣ Prompt Templates

Uses `ChatPromptTemplate` to structure:

* System instructions
* User input

### 4️⃣ Session-Based Memory

Implements scalable memory using:

* `ChatMessageHistory`
* `RunnableWithMessageHistory`

Supports multiple user sessions.

---

## 🔑 Setup Instructions

### 1️⃣ Clone Repository

```bash
git clone https://github.com/yourusername/your-repo-name.git
cd your-repo-name
```

### 2️⃣ Install Dependencies

```bash
pip install langchain langchain-groq langchain-community
```

### 3️⃣ Set Environment Variable

Windows:

```powershell
setx GROQ_API_KEY "your_api_key_here"
```

Mac/Linux:

```bash
export GROQ_API_KEY="your_api_key_here"
```

### 4️⃣ Run Notebook

Open the notebook and execute all cells.

---

## 📊 Learning Outcomes

* Understanding stateless vs stateful LLM systems
* Prompt engineering fundamentals
* Memory handling in LangChain
* Integrating Groq-hosted LLaMA models
* Building scalable conversational AI systems

---

## 🎯 Future Improvements

* Add tool usage (file reading, web search)
* Convert into a Streamlit/FastAPI web app
* Implement multi-agent system
* Deploy as an AI assistant

---

## 📜 License

This project is for educational and research purposes.
