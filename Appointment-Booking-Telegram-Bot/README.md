# 📅 AI-Powered Appointment Booking Telegram Bot

An intelligent, conversational scheduling agent built using **n8n**, **LangChain**, and **Google Calendar**. This bot runs autonomously to onboard clinic patients, diagnose general symptoms, check real-time availability, and book appointments without human intervention.

---

## 📸 Demo & User Experience

Below is the user conversation flow within Telegram, showing the bot collecting patient information, querying availability, and booking the appointment.

<p align="center">
  <img src="assets/telegram_chat_start.jpg" width="380" alt="Patient Onboarding" />
  <img src="assets/telegram_chat_end.jpg" width="380" alt="Appointment Confirmation" />
</p>

---

## ⚙️ How It Works (System Architecture)

The system is orchestrated inside **n8n** using an Agentic framework. Instead of a rigid, rule-based chatbot, this implementation utilizes a **ReAct (Reasoning and Action) Agent** that dynamically chooses which tool to run based on the user's conversation.

```mermaid
graph TD
    User([Telegram User]) <-->|Chat Message| TG_Trigger[Telegram Webhook Trigger]
    TG_Trigger <-->|Prompt & History| Agent[LangChain AI Agent]
    
    subgraph AI Engine
        Agent <--> LLM[Google Gemini / Groq LLM]
        Agent <--> Memory[Simple Conversation Memory]
    end
    
    subgraph Dynamic Tools
        Agent <-->|Check Availability| Tool_Read[Google Calendar API: Read Tool]
        Agent <-->|Book Appointment| Tool_Write[Google Calendar API: Create Event Tool]
    end
    
    Agent -->|Success Response| TG_Send[Send Confirmation Message]
```

### 🧠 The Workflow Nodes Explained

1.  **Telegram Trigger:** Acts as a webhook that listens to incoming messages from the patient.
2.  **AI Agent (LangChain):** The brain of the workflow. It coordinates the conversation flow, processes messages using the LLM, reads memory, and executes calendar tools.
3.  **Google Gemini / Groq Chat Models:** Powers the natural language understanding (NLU), allowing patients to describe their symptoms naturally (e.g., "I have a fever" or "flu symptoms").
4.  **Simple Memory:** Stores the conversation history so that patient details (Name, DOB, email) are remembered across multiple messages.
5.  **Google Calendar Tools:**
    *   **Get Availability:** Queried by the AI Agent to fetch free slots for the requested date.
    *   **Create Event:** Triggered by the AI Agent once the patient confirms their preferred doctor and time slot.
6.  **Send Text Message:** Formats the final booking confirmation card and sends it to the user.

---

## 🚀 Setup & Installation Guide

This project can be imported directly into your **n8n** instance.

### 📋 Prerequisites
*   An **n8n** account (Cloud or Self-hosted).
*   A **Telegram Bot Token** (obtainable via [@BotFather](https://t.me/BotFather)).
*   A Google Cloud Project with the **Google Calendar API** enabled (or OAuth credentials configured in n8n).
*   An API Key for **Google AI Studio (Gemini)** or **Groq Cloud**.

### 🛠️ Step-by-Step Deployment

1.  **Import the Workflow:**
    *   Download [workflow.json](file:///c:/Users/kaith/Downloads/AAW%20Projects/Appointment-Booking-Telegram-Bot/workflow.json) from this folder.
    *   In n8n, create a new workflow, click the top-right menu, and select **Import from File**. Select the downloaded JSON.
2.  **Set Up Telegram Bot Credentials:**
    *   Create a new Telegram Bot using [@BotFather](https://t.me/BotFather) and copy the HTTP API token.
    *   In the n8n **Telegram Trigger** and **Send a text message** nodes, configure your Telegram credentials by inserting the token.
3.  **Configure the Chat Model:**
    *   Create an API key in Google AI Studio or Groq Cloud.
    *   Configure your credentials in the **Google Gemini Chat Model** or **Groq Chat Model** node.
4.  **Connect Google Calendar:**
    *   Authenticate your Google Calendar account in the n8n credential manager.
    *   Ensure the **Get availability** and **Create an event** tools point to your desired calendar ID.
5.  **Activate the Workflow:**
    *   Click **Execute Workflow** to test, then toggle the **Active** switch in the top-right corner to go live.

---

## 💎 Business Value & Real-World Application

*   **Medical Clinics:** Fully automates patient intake, booking, and slot coordination.
*   **Service Providers:** Easily customizable for salons, consultants, auto-repair shops, and personal trainers.
*   **Time Savings:** Frees up front-desk administrative staff by automations.
*   **API Agnostic:** Can be easily linked to CRMs like HubSpot or EHR (Electronic Health Record) software to sync patient records automatically.
