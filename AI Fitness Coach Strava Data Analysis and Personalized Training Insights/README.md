# 🏃‍♂️ AI-Powered Triathlon & Fitness Coach (Strava Insights)

An autonomous, data-driven AI coaching assistant built with **n8n**, **Google Gemini**, and **LangChain**. This workflow integrates with the **Strava API** to automatically trigger whenever a new run, swim, or cycle activity is completed, analyzes performance metrics using advanced AI, structures the feedback into a beautiful HTML format, and delivers personalized coaching insights directly to the athlete via **Email (Gmail)** and **WhatsApp**.

---

## 📸 Demo & User Experience

Below is the n8n execution workflow showing the complete data flow, from the Strava trigger to AI analysis and notification delivery.

<p align="center">
  <img src="assets/n8n_workflow.png" width="100%" alt="n8n Workflow Execution" />
</p>

---

## ⚙️ How It Works (System Architecture)

The workflow operates asynchronously, triggering automatically whenever you finish an activity. It processes the raw telemetry, evaluates it using a custom-tailored LLM agent, and delivers multi-channel feedback.

```mermaid
graph TD
    Trigger([Strava Webhook: New/Updated Activity]) --> CodeInit[n8n Code: Initialize Payload]
    CodeInit --> Combine[n8n Code: Flatten & Combine JSON]
    Combine --> AI[n8n LangChain: Fitness Coach Agent]
    Gemini[Google Gemini Chat Model] -.-> AI
    AI --> Parser[n8n Code: Structure Output]
    Parser --> HTML[n8n Code: Convert to HTML]
    HTML --> Gmail[Gmail Node: Send Email]
    HTML -.-> WhatsApp[WhatsApp Node: Instant Notification]
```

### 🧠 The Workflow Nodes Explained

1.  **Strava Trigger:** Listens for incoming webhook events from your Strava account. Fires automatically when a new activity (swim, bike, or run) is saved or updated.
2.  **Code (Payload Init):** Initializes the incoming event payload and prepares the structure for data transformation.
3.  **Combine Everything (JSON Flattener):** A recursive JavaScript function that flattens complex, nested JSON data structures from the Strava API (containing distance, heart rate, power, speed, SWOLF, cadence, etc.) into a clean text block that the AI can easily parse.
4.  **Google Gemini Chat Model:** Powers the LLM using `gemini-2.0-flash-exp` (Gemini 2.0 Flash) to execute rapid, high-context reasoning.
5.  **Fitness Coach (LangChain Agent):** Configured with system instructions defining its role as an elite Triathlon Coach. It analyzes the flattened activity data, diagnoses inefficiencies, and produces tailored sport-specific training plans:
    *   **Swim:** SWOLF efficiency, stroke counts, pacing intervals, open-water drafting, and technique drills.
    *   **Bike:** FTP power zone distribution, cadence optimization, climbing efficiency, and gearing.
    *   **Run:** Cadence, stride efficiency, pace consistency, heart rate zones, and negative splits.
    *   **Integration:** Multi-sport brick workouts and recovery tactics.
6.  **Structure Output:** Parses the Gemini agent's raw conversational text, splitting it into structured components (paragraphs, lists, headers, numbered lists).
7.  **Convert to HTML:** A JS script that compiles the structured output into a clean, modern, and readable HTML body ready for email delivery.
8.  **Gmail / Send Email:** Sends the completed HTML fitness coaching report to the athlete's inbox.
9.  **WhatsApp Business Cloud:** Can be integrated to push mobile notifications with a summary of the activity and quick motivational feedback.

---

## 🚀 Setup & Installation Guide

### 📋 Prerequisites
*   An **n8n** account (Cloud or Self-hosted).
*   A **Strava Developer Account** with a configured Client ID, Client Secret, and Webhook Subscription.
*   A **Google Gemini API Key** (via Google AI Studio).
*   An email delivery setup (Gmail OAuth2 or standard SMTP credentials).
*   *(Optional)* **WhatsApp Business Cloud API** account credentials.

### 🛠️ Step-by-Step Deployment

1.  **Import the Workflow:**
    *   Download the [workflow.json](workflow.json) file from this directory.
    *   In your n8n workspace, create a new workflow, click the options menu in the top-right corner, and select **Import from File**. Select the downloaded JSON file.
2.  **Configure Strava Credentials:**
    *   Set up an App in the [Strava API Settings](https://www.strava.com/settings/api).
    *   Add your credentials into the **Strava Trigger** node and ensure the webhook is active.
3.  **Configure Gemini Model Credentials:**
    *   Generate an API Key on [Google AI Studio](https://aistudio.google.com/).
    *   Open the **Google Gemini Chat Model** node and add your API key.
4.  **Configure Email and Notifications:**
    *   Add your credentials to the **Gmail** / **Send Email** node to route notifications to your email address (by default it sends to `amjid@amjidali.com` and `email@gmail.com` as placeholders). Update these fields with your personal email.
    *   If using WhatsApp, add your Cloud API credentials to the **WhatsApp Business Cloud** node.
5.  **Test and Activate:**
    *   Click **Execute Workflow** in n8n.
    *   Manually upload or trigger a test activity on Strava.
    *   Verify that you receive the structured email analysis.
    *   Toggle the **Active** switch in the top-right corner to automate the workflow.

---

## 💎 Business Value & Real-World Application

*   **Virtual Coaching at Scale:** Operates as a 24/7 personal coach, rendering high-level triathlon training insights without the high costs of human coaching.
*   **Context-Aware Metrics Analysis:** Automatically translates dry telemetry data (like SWOLF and FTP power zones) into clear, motivational, and actionable advice that improves training outcomes.
*   **Multi-Channel Communication:** Reaches athletes where they are active (Email and WhatsApp), ensuring they get instant feedback right after completing a workout.
*   **Structured Training Logs:** Translates complex JSON API responses into easy-to-read, archivable reports, establishing a consistent feedback loop that helps athletes avoid injury and burnout.
