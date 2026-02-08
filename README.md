# 🧠 AI Meeting Architect

A self-hosted automation pipeline that converts unstructured meeting notes into structured Action Items using Google Gemini and n8n.

## 🚀 Features
- **Local Privacy:** Runs entirely in a self-hosted Docker container.
- **AI Intelligence:** Uses `Google Gemini 1.5 Flash` for context-aware summarization.
- **Automated Delivery:** Dispatches structured reports via SMTP/Gmail OAuth2.
- **Zero-Cost Operation:** Leverages free-tier API limits for internal tooling.

## 🛠️ Tech Stack
- **Orchestration:** [n8n](https://n8n.io/) (Self-hosted via Docker)
- **LLM Engine:** Google Gemini API
- **Transport:** SMTP / IMAP

## ⚙️ How to Run
1. **Install Docker:** Ensure Docker Desktop is running.
2. **Import Workflow:**
   - Download `meeting-architect.json` from this repo.
   - In n8n, go to **Workflows** -> **Import from File**.
3. **Configure Credentials:**
   - **Google Gemini:** Get an API key from Google AI Studio.
   - **Gmail/SMTP:** Use an App Password (if using 2FA).

## 📸 Architecture
![Workflow Diagram](https://github.com/your-username/ai-meeting-architect/assets/...)
*(Upload your "Architecture Screenshot" here to look professional)*

---
*Built by Rinshid Razaq, Chief Growth Officer at CosmIQ.*
