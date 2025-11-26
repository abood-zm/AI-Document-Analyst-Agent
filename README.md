# AI Document Analyst Agent

A LangGraph-powered AI agent that analyzes business documents (PDFs) and extracts actionable insights.  
It parses PDFs, summarizes key sections, answers questions, detects risks, and generates an action-oriented report.

This project demonstrates a practical, production-minded LLM workflow useful for companies in the UAE and UK where contract analysis, compliance, HR automation, and financial document processing are common.

---

## 🚀 Features

- **PDF Ingestion & Parsing**  
  Extracts clean text and structured sections from uploaded PDF files.

- **Intelligent Document Summaries**  
  Condenses long documents into concise, structured summaries.

- **Context-Aware Q/A**  
  Ask questions about the document — the agent answers using grounded content.

- **Risk & Clause Detection**  
  Automatically highlights:
  - missing or unclear signatures  
  - penalties or fees  
  - deadlines  
  - obligations  
  - compliance issues  
  - financial terms  

- **Action Suggestions Report**  
  Converts all insights into a simple, actionable list for decision-makers.

- **Modular LangGraph Workflow**  
  Easy to extend with new nodes, memory, routing, or improved logic.

---

## 🧠 Tech Stack

- **Python**
- **LangGraph**
- **LangChain**
- **LLMs** (OpenAI, Anthropic, Groq, Mistral — bring your own key)
- **PDF Processing** (pypdf, LangChain loaders)
- Optional: **Streamlit** for a simple UI

---

## 📂 Project Structure

