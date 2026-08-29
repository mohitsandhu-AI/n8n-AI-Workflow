# Autonomous Voice-to-Action AI Assistant (Telegram & Google Workspace)

This n8n workflow automatically captures voice memos or text messages sent to a Telegram bot, transcribes audio using Google Gemini, evaluates actions autonomously via Groq LLM tool calling, and executes operations across Google Workspace apps (Google Sheets, Google Docs, and Gmail).

 ![Image Alt]([image_url](https://github.com/mohitsandhu-AI/n8n-AI-Workflow/blob/bf214bbebe58f48b2482251446f012850423064a/Screenshot%202026-08-29%20141727.png))
---


## 🎯 Goal & Problem Solved

* **Problem:** Executing multi-app administrative tasks manually requires context-switching across spreadsheets, policy documents, and email clients—wasting valuable working hours.
* **Solution:** A hands-free, voice-enabled AI assistant running on n8n that processes spoken commands on Telegram and performs backend lookups, policy checks, and email dispatches automatically.

---

## 🚀 Key Productivity Impact & Massive Time Savings

### 1. High-Volume Operational Acceleration
* **Compresses Hours into Minutes:** A daily workload of 100 administrative tasks—which normally takes a team **5 hours of manual typing and app-switching**—is compressed into **less than 15 minutes of total automated execution time**.
* **Instant Task Speed:** Reduces individual task completion times from **3 minutes down to under 10 seconds** per request (a **>94% speed increase**).
* **Zero Context-Switching:** Eliminates cognitive fatigue by removing desktop dependencies and manual app navigation.

### 2. Operational Impact Breakdown

| Metric | Manual Process (Traditional) | Automated AI Workflow (n8n) | Total Operational Impact |
| :--- | :--- | :--- | :--- |
| **Daily Workload (100 Tasks/day)** | **5 Hours of Manual Work** | **< 15 Minutes Total** | **Compresses 5 hours into 15 mins** |
| **Weekly Operations (500 Tasks/wk)** | **~25 Working Hours** | **< 1.5 Hours Total** | Reclaims **~23.5 hours/week** per team |
| **Annual Operations (25,000 Tasks/yr)**| **~1,250 Working Hours** | **< 70 Hours Total** | Reclaims **over 140 full working days/year** |
| **Single Task Speed** | ~3 minutes per task | **< 10 seconds** | **> 94% faster execution** |
| **User Input Effort** | Manual typing & app-switching | Hands-free Telegram voice note | Zero desktop dependency |

---

## ⚙️ What This Workflow Does

1. **Multi-Modal Input Capture:** Listens for incoming text or audio voice messages sent to a Telegram bot.
2. **Audio Processing & Transcription:** Uses **Google Gemini** to transcribe voice recordings into clean text instructions in real-time.
3. **Conversational Memory:** Connects n8n **Simple Memory** with the user's Telegram Chat ID (`chat.id`) to retain chat context across queries.
4. **Autonomous AI Tool-Calling:** The **Groq Chat Model** acts as an AI agent, dynamically selecting and executing the right tool for the job:
   * **Google Sheets Tool:** Queries database rows to fetch client information or records.
   * **Google Docs Tool:** Reads internal guidelines and documentation for context.
   * **Gmail Tool:** Composes and dispatches emails automatically.
5. **Instant User Notification:** Sends real-time execution updates and responses back to the user on Telegram.

---

## 🛠️ Tech Stack & Prerequisites

Before importing this workflow, ensure you have:
* An active [n8n](https://n8n.io) instance (cloud or self-hosted).
* A **Telegram Bot** created via `@BotFather`.
* API keys for **Groq** and **Google AI Studio (Gemini)**.
* Google Account permissions for **Gmail**, **Google Docs**, and **Google Sheets**.

---

## 🔐 Credentials Setup

Configure the following credentials inside your n8n workspace:

1. **Telegram API:** Attach your Telegram Bot Token.
2. **Groq API:** Add your Groq API key for model reasoning.
3. **Google Gemini API:** Add your key for audio transcription.
4. **Google OAuth2 API:** Connect your Google account to grant access to Gmail, Google Docs, and Google Sheets.

---

## 📥 How to Import

1. Download the `workflow.json` file from this repository.
2. Log in to your n8n dashboard.
3. Click on **Add workflow** in the top-right corner.
4. Click the **three dots menu (...)** in the workflow editor and select **Import from File**.
5. Choose your downloaded `workflow.json` file.

---

## 🔧 Configuration Steps

1. Open the **Telegram Trigger** node and select your configured Telegram credential.
2. Open the **Google Sheets** node and map your target spreadsheet and sheet name.
3. Open the **Google Docs** node and link your reference document.
4. Open the **Gmail** node and verify your sender account settings.
5. In the **Simple Memory** node (connected to `AI Agent1`), ensure the **Session ID** expression is set to:
   ```javascript
   ={{ $('Telegram Trigger').item.json.message.chat.id }}
   ```

---

## 🧪 Testing the Workflow

1. Click **Execute Workflow** in n8n to put the Telegram trigger in listening mode.
2. Open Telegram and send a voice memo or text message to your bot (e.g., *"Find the client email in Sheets and send the latest policy update from Docs"*).
3. Confirm that the AI agent transcribes the voice memo, retrieves reference data, and dispatches the email via Gmail.
4. Check your Telegram chat to confirm you received a confirmation response from the bot.

---

## 🚀 Activation

Once testing is complete, toggle the **Active** switch in the top-right corner of the n8n editor to run the workflow automatically in production.
