# 🤖 AI RAG Agent — Custom Chatbot Integration

This project showcases a production-ready **Retrieval-Augmented Generation (RAG) Chatbot** built for **Anhayo** (an AI Automation Agency). The system comprises two main n8n workflows that automate the ingestion of business documents and orchestrate an intelligent conversational agent that handles lead qualification, answers service and pricing questions, and routes prospects to book discovery calls.

---

## 📸 System Demonstration

### 1. Document Indexing Pipeline (n8n Workflow v0.1)
This pipeline triggers automatically when a new file is uploaded to the designated Google Drive folder. It downloads the file, splits/loads it, generates OpenAI embeddings, and upserts it into the Pinecone Vector Database.

<p align="center">
  <img src="assets/indexing_workflow.png" width="100%" alt="n8n Document Indexing Pipeline" />
</p>

### 2. Conversational RAG Chat Agent (n8n Workflow v0.2)
This workflow handles user queries from the website's chat widget. The AI Agent pulls relevant context from Pinecone using a custom retriever tool, remembers the conversation window using memory buffers, and generates accurate, guardrail-compliant responses.

<p align="center">
  <img src="assets/chat_agent_workflow.png" width="100%" alt="n8n Conversational AI Agent Workflow" />
</p>

### 3. Live Chatbot Interactions
Here is the chatbot in action on the Anhayo homepage, demonstrating services list retrieval, pricing packages, detailed scoping context, and automated booking:

<p align="center">
  <img src="assets/chatbot_services_demo.png" width="24%" alt="Services Retrieval" />
  <img src="assets/chatbot_pricing_demo.png" width="24%" alt="Pricing Packages" />
  <img src="assets/chatbot_pricing_details_demo.png" width="24%" alt="Detailed Scoping" />
  <img src="assets/chatbot_booking_demo.png" width="24%" alt="Discovery Call Booking" />
</p>

---

## 🛠️ Tech Stack & Ecosystem

- **Workflow Orchestration:** `n8n` (utilizing LangChain & Advanced AI nodes)
- **Vector Database:** `Pinecone` (Index: `anhayo-chatbot-demo`)
- **Large Language Models:** OpenAI (`gpt-4o-mini` / `gpt-4o` equivalent)
- **Embeddings Model:** OpenAI `text-embedding-3-small` (1536 dimensions)
- **Document Source:** `Google Drive API` (polling for changes)
- **Chat Interface:** Custom chat widget embedded on the website communicating via webhooks

---

## 🏗️ Architecture & Core Components

The implementation split-logic separates document ingestion (indexing) from document querying (retrieval & generation) to optimize performance and reduce runtime latency.

```mermaid
graph TD
    %% Indexing Flow
    GD[Google Drive Folder] -->|New File Uploaded| GDT[Google Drive Trigger]
    GDT -->|Trigger| DF[Download File Node]
    DF -->|Binary Data| DD[Default Data Loader]
    DD -->|Document Chunks| PVS1[(Pinecone Vector Store)]
    EO1(Embeddings OpenAI) -->|Vector Dimensions| PVS1
    
    %% Chat/Query Flow
    User[Website Visitor] -->|SendMessage| CT[Chat Trigger Node]
    CT -->|Webhook Payload| Agent[AI Agent Node]
    OCM(OpenAI Chat Model) -->|Reasoning Engine| Agent
    SM(Simple Memory) <-->|Context Window| Agent
    Agent <-->|Search Query / Context| PVS2[(Pinecone Vector Store)]
    EO2(Embeddings OpenAI) -->|Vector Dimensions| PVS2
    Agent -->|Response Payload| User
    
    style GDT fill:#f96,stroke:#333,stroke-width:2px
    style CT fill:#f96,stroke:#333,stroke-width:2px
    style Agent fill:#4b2,stroke:#333,stroke-width:2px
    style PVS1 fill:#36b,stroke:#333,stroke-width:2px
    style PVS2 fill:#36b,stroke:#333,stroke-width:2px
```

### 1. Ingestion Workflow (`indexing_workflow.json`)
- **Google Drive Trigger:** Polls a specific folder (e.g. `Chatbot-demo`) every minute for new file creation events.
- **Download File:** Retrieves the file using the file ID from the trigger metadata.
- **Default Data Loader:** Converts the binary file (PDF / MD / TXT) into text documents.
- **Pinecone Vector Store (Insert Mode):** Automatically calculates vector representations using OpenAI Embeddings and registers the content in the `anhayo-chatbot-demo` index.

### 2. Conversational Agent Workflow (`chat_agent_workflow.json`)
- **Chat Trigger:** Exposes a public webhook to communicate with the frontend chat widget.
- **AI Agent Node:** An agent configured with tool-calling capabilities. It evaluates user messages and decides whether to query the knowledge base or reply directly.
- **Pinecone Vector Store (Retrieve Mode):** Exposed as a tool called `Anhayo Knowledge Base` to query semantic fragments from the vector database.
- **Window Buffer Memory:** Keeps the last few exchanges in context to maintain chat continuity.
- **System Prompt Guardrails:** Strictly constrains agent persona, forces fallback to human handoff when unsure, and forbids hallucination of prices, timelines, or compliance certifications.

---

## 📖 Knowledge Base Structure

The RAG pipeline is fueled by `knowledge_base.md`, which is structured as discrete, highly-retrievable chunks containing:
1. **Company Facts:** Core operations, location, target markets, and primary contacts.
2. **Services breakdown:** Details on AI Voice/Chat Agents, WhatsApp Automation, CRM Syncs, and BI Dashboards.
3. **Pricing Packages:** Standard prices starting from $300 setup and $75/month maintenance.
4. **Process Workflows:** Discovery -> Scoping -> Building -> Going Live.
5. **Q&A Section:** Direct pairs addressing setup times, language support, and security compliance.
6. **Escalation Rules:** Conditions for routing conversations to live email or WhatsApp support.

---

## 🚀 Setup & Installation Guide

To import and run this system on your own n8n instance:

### Step 1: Vector Database Setup
1. Log in to your **Pinecone** account.
2. Create a new index named `anhayo-chatbot-demo`.
3. Set the dimensions to **1536** (if using OpenAI `text-embedding-3-small` or `text-embedding-ada-002`) and metric to **Cosine**.

### Step 2: Google Drive Setup
1. Create a folder in Google Drive (e.g. `Chatbot-demo`).
2. Obtain the Folder ID from the URL (the alphanumeric string after `/folders/`).
3. Place your knowledge base files (like the provided [knowledge_base.md](knowledge_base.md)) into this folder.

### Step 3: n8n Import
1. In n8n, create a new workflow, click the top-right menu icon, and select **Import from File**. Import [indexing_workflow.json](indexing_workflow.json).
2. Create another new workflow and import [chat_agent_workflow.json](chat_agent_workflow.json).

### Step 4: Credential Configuration
For both workflows, configure and authorize the following credentials:
- **Google Drive OAuth2 API:** For accessing and downloading Google Drive files.
- **OpenAI API Key:** For text generation and embedding calculations.
- **Pinecone API:** For writing and searching vector databases.

### Step 5: Webhook Integration
1. Open the Chat Agent workflow.
2. Under **When chat message received**, toggle to **Production** or **Test** mode to retrieve your webhook URL.
3. Inject the webhook URL into your website's custom chat widget script to start fielding live inquiries.
