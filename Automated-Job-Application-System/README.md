# 💼 AI-Powered Automated Job Application System

An autonomous job search, evaluation, and application tracking pipeline built using **n8n**, **Apify**, **OpenAI GPT models**, and **Google Sheets**. This workflow scrapes job listings from Indeed, evaluates each role against the candidate's custom resume, scores the relevance out of 10, drafts a tailored cover letter, and updates the tracking spreadsheet.

---

## 📸 Workflow & Execution Screenshots

Below is the n8n execution workflow showing the complete data flow, along with the Google Sheet database tracking the generated cover letters and application statuses.

<p align="center">
  <img src="assets/workflow_screenshot.jpg" width="100%" alt="n8n Workflow Execution" />
</p>

<p align="center">
  <img src="assets/google_sheets_output.jpg" width="100%" alt="Google Sheets Job Listings Database" />
</p>

---

## ⚙️ How It Works (System Architecture)

The system is orchestrated inside **n8n** using a linear workflow. Rather than manual copy-pasting, the workflow automates the entire ingestion-evaluation-storage lifecycle.

```mermaid
graph TD
    Trigger([Schedule Trigger: Daily 8 AM]) --> Scraper[Apify: Indeed Jobs Scraper]
    Scraper --> FetchItems[Apify: Get Dataset Items]
    FetchItems --> Limiter[n8n: Limit to 5 Items]
    Limiter --> Evaluator[OpenAI Model: Score Match /10]
    Evaluator --> Writer[OpenAI Model: Draft Tailored Cover Letter]
    Writer --> Sheets[Google Sheets: Append or Update Row]
```

### 🧠 The Workflow Nodes Explained

1.  **Schedule Trigger:** Runs the workflow automatically at a set interval (default: every morning at 8:00 AM).
2.  **Run an Actor (Apify Indeed Scraper):** Triggers the `borderline/indeed-scraper` actor on Apify to scrape Indeed for specified job queries (e.g., `"Ai engineer"` in `"Hyderabad"`).
3.  **Get Dataset Items (Apify):** Connects to the Apify API and extracts the raw job details from the actor run's default dataset.
4.  **Limit:** Caps the run to a specified number of items (default: 5 listings) to conserve API tokens and process high-quality leads incrementally.
5.  **Message a Model (Job Evaluator):** Feeds the scraped job listings details (Salary, Remote status, Benefits, Job type, Description) and the candidate's resume into OpenAI's model to calculate a fit score out of 10 based on predefined criteria.
6.  **Message a Model 1 (Cover Letter Writer):** Feeds the job listing details and the candidate's resume to draft a customized, ATS-friendly cover letter matching the candidate's profile to the job's key requirements.
7.  **Append or Update Row in Sheet (Google Sheets):** Saves the Job Title, Job Description, Platform (Indeed), Link, Date, Rating, Company Name, Cover Letter, Salary, City, Expired status, and Remote status, setting the initial application `Status` to `"To Do"`.

---

## 🚀 Setup & Installation Guide

This project can be imported directly into your **n8n** instance.

### 📋 Prerequisites
*   An **n8n** account (Cloud or Self-hosted).
*   An **Apify API token** (with access to `borderline/indeed-scraper`).
*   An **OpenAI API Key** (or n8n OpenAI free credits/standard credentials).
*   A Google Account with a spreadsheet configured.

### 🛠️ Step-by-Step Deployment

1.  **Create the Google Sheet:**
    *   Create a Google Sheet named `Job Listings Database` (or use your existing sheet name).
    *   Name the first sheet **Sheet1**.
    *   Set up the following column headers in Row 1:
        `Title`, `Job Description`, `Platform`, `Link`, `Date`, `Rating`, `Company Name`, `Cover Letter`, `Salary`, `City`, `Expired`, `Remote`, `Status`.
2.  **Import the Workflow:**
    *   Download [workflow.json](workflow.json) from this folder.
    *   In n8n, create a new workflow, click the top-right menu, and select **Import from File**. Select the downloaded JSON.
3.  **Configure Apify Credentials:**
    *   Create an Apify account and retrieve your API token.
    *   In the **Run an Actor** and **Get dataset items** nodes, select or create your Apify credentials.
4.  **Configure OpenAI Credentials:**
    *   Add your OpenAI API credentials to the **Message a model** and **Message a model1** nodes.
5.  **Configure Google Sheets:**
    *   Authenticate your Google Sheets account in the **Append or update row in sheet** node.
    *   Select your spreadsheet and sheet name, then map the Columns to their respective fields.
6.  **Insert Your Resume & Rubric:**
    *   Open the **Message a model** (Job Evaluator) and **Message a model1** (Cover Letter Writer) nodes.
    *   Replace the placeholder `SAMPLE RESUME` with your own resume text.
    *   Customize the grading rubric in the Job Evaluator node to match your priorities (e.g. higher weights for remote or specific technologies).
7.  **Activate the Workflow:**
    *   Test by clicking **Execute Workflow**.
    *   Once verified, toggle the **Active** switch in the top-right corner to automate it daily.

---

## 💎 Business Value & Real-World Application

*   **Job Hunt on Autopilot:** Keeps your job search running 24/7 without manual searching or logging into job boards.
*   **ATS Optimization & Relevance Scoring:** Uses AI to filter out low-fit positions, ensuring you only spend time applying to roles where your resume fits the profile.
*   **Custom Cover Letters in Seconds:** Automatically structures and creates customized cover letters highlighting your skills directly relevant to the specific description, increasing response rates.
*   **Centralized CRM for Job Applications:** Organizes all listings in Google Sheets, making it easy to track which jobs are pending, applied to, or rejected.
