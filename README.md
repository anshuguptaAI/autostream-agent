# AutoStream Conversational AI Agent

## 📌 Overview

This project implements a conversational AI agent for a fictional SaaS product (AutoStream). The agent answers product-related queries, detects high-intent users, and captures leads through a structured workflow.

---

## 🚀 Features

* Intent detection (greeting, inquiry, high-intent)
* Retrieval-Augmented Generation (RAG) using local JSON file
* Lead capture workflow (name, email, platform)
* Controlled tool execution

---

## ▶️ How to Run

1. Install Python 3.9+
2. Run:

   ```
   python main.py
   ```

---

## 🧠 Architecture (≈200 words)

The system is designed as a lightweight conversational agent with three main components: intent detection, retrieval, and action execution. Intent detection is implemented using rule-based logic that classifies user input into greeting, inquiry, or high-intent categories.

For retrieval, the system uses a local JSON file as a knowledge base. This simulates a Retrieval-Augmented Generation (RAG) approach by dynamically fetching relevant pricing and policy information during runtime.

The agent maintains conversational state using simple variables (`lead_mode`, `lead_data`). When a high-intent signal is detected, the system transitions into a lead capture workflow. It collects user details step-by-step, ensuring validation at each stage.

The tool execution is handled through a function (`mock_lead_capture`) that is triggered only after all required inputs are collected. This ensures controlled and reliable execution of business logic.

This architecture is simple, interpretable, and can be extended using frameworks like LangChain or LangGraph for more advanced agent orchestration.

---

## 📲 WhatsApp Integration (Concept)

This agent can be integrated with WhatsApp using the WhatsApp Business API. A backend service (Flask/FastAPI) can receive incoming messages via webhook, process them through the agent, and send responses back to the user.

---

## 📦 Project Structure

```
main.py
knowledge_base.json
requirements.txt
README.md
```

---

## 🎥 Demo

The demo shows:

1. Greeting interaction
2. Product query (pricing)
3. High-intent detection
4. Lead capture workflow
