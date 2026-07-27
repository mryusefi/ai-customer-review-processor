# AI Customer Review Processor

![n8n](https://img.shields.io/badge/n8n-1.87+-orange?style=flat-square&logo=n8n)
![Ollama](https://img.shields.io/badge/Ollama-Llama%203.2%203B-blue?style=flat-square)
![Google Sheets](https://img.shields.io/badge/Google%20Sheets-Output-green?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-purple?style=flat-square)

A production-ready **n8n workflow** that automatically analyzes customer reviews using a local LLM (Ollama), stores results in Google Sheets, and sends email alerts for negative feedback — all powered by **Llama 3.2 (3B)** running locally.

![Workflow Overview](workflow-overview.png)

---

## Table of Contents

- [How It Works](#how-it-works)
- [Features](#features)
- [Prerequisites](#prerequisites)
- [Quick Start (Docker)](#quick-start-docker)
- [Quick Start (Manual)](#quick-start-manual)
- [Configuration](#configuration)
- [API Usage](#api-usage)
- [Workflow Nodes Explained](#workflow-nodes-explained)
- [Project Structure](#project-structure)
- [Troubleshooting](#troubleshooting)
- [License](#license)

---

## How It Works

```mermaid
flowchart LR
    A[HTTP Webhook</br>POST /sentiment] --> B[Parse Request Body]
    B --> C[Analyze Sentiment</br>Llama 3.2 via Ollama]
    B --> D[Merge Data]
    C --> E[Parse Model Response]
    E --> D
    D --> F{Sentiment</br>Negative?}
    F -->|Yes| G[Send Email Alert]
    F -->|No| H[Save to</br>Google Sheets]
    F -->|Yes| H
```

1. A **POST** request hits the webhook with a customer review (name, email, review text)
2. The review is sent to **Ollama** running **Llama 3.2 (3B)** for sentiment analysis
3. The model returns `positive`, `negative`, or `neutral`
4. If **negative**, an **email alert** is sent immediately (in addition to saving the row)
5. Every review is **appended to Google Sheets** for tracking and reporting

---

## Features

- **🔒 100% Local AI** — Uses Ollama with Llama 3.2 3B; no API costs, no data leaves your machine
- **📊 Google Sheets Logging** — Every review + sentiment automatically recorded in a spreadsheet
- **🚨 Negative Review Alerts** — Real-time email notification when a customer leaves negative feedback
- **⚡ Fast & Lightweight** — Llama 3.2 3B runs on CPU or modest GPU, responses in seconds
- **📦 Docker-Ready** — One command to spin up the full stack
- **🔧 Configurable via .env** — All credentials and settings externalized

---

## Prerequisites

| Requirement | Version / Notes |
|---|---|
| [Docker](https://docs.docker.com/get-docker/) & [Docker Compose](https://docs.docker.com/compose/install/) | v2+ |
| — or — [n8n](https://docs.n8n.io/hosting/installation/) | v1.87+ (self-hosted) |
| [Ollama](https://ollama.com/) | [Download](https://ollama.com/download) |
| Llama 3.2 3B model | Run `ollama pull llama3.2:3b` |
| Google account | For Google Sheets & Gmail |

> **Note:** The workflow uses Gmail for email alerts. If you prefer another email provider (SMTP, SendGrid, etc.), swap the Gmail node for an SMTP node in n8n.

---

## Quick Start (Docker)

The fastest way to get running:

```bash
# 1. Clone the repository
git clone https://github.com/your-username/ai-customer-review-processor.git
cd ai-customer-review-processor

# 2. Configure environment
cp .env.example .env
# Edit .env with your Google Sheets ID, email, etc.

# 3. Start n8n with Docker
docker compose up -d

# 4. Open n8n (http://localhost:5678) and activate the workflow
```

After starting, open `http://localhost:5678`, log in with the credentials from your `.env`, and click the **"Active"** toggle on the workflow.

---

## Quick Start (Manual)

If you already have n8n running:

```bash
# 1. Pull the LLM model
ollama pull llama3.2:3b

# 2. Copy and fill the environment file
cp .env.example .env
# Edit .env with your values

# 3. Import the workflow into n8n
#    n8n UI → Workflows → Import from File → select ai-customer-review-processor.json

# 4. Set up credentials in n8n (see CREDENTIALS_SETUP.md)
# 5. Re-link credentials on each node
# 6. Activate the workflow
```

See **[CREDENTIALS_SETUP.md](CREDENTIALS_SETUP.md)** for detailed credential configuration.

---

## Configuration

All sensitive configuration lives in `.env` (never committed to git):

| Variable | Required | Default | Description |
|---|---|---|---|
| `GOOGLE_SHEETS_ID` | **Yes** | — | Spreadsheet ID from the Google Sheets URL |
| `ALERT_EMAIL` | **Yes** | — | Email recipient for negative review alerts |
| `GOOGLE_SHEETS_SHEET_NAME` | No | `Sheet1` | Sheet tab name inside the spreadsheet |
| `OLLAMA_BASE_URL` | No | `http://localhost:11434` | Your Ollama server URL |
| `N8N_BASIC_AUTH_USER` | No | `admin` | n8n dashboard username (Docker only) |
| `N8N_BASIC_AUTH_PASSWORD` | No | `change-me` | n8n dashboard password (Docker only) |

---

## API Usage

Send a customer review to the webhook endpoint:

```bash
curl -X POST http://localhost:5678/webhook/sentiment \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Jane Doe",
    "email": "jane@example.com",
    "review": "The product arrived late and the quality was disappointing."
  }'
```

**Response** (the workflow returns the sentiment result):

```json
{
  "sentiment": "negative"
}
```

### Expected Fields

| Field | Type | Description |
|---|---|---|
| `name` | string | Customer name |
| `email` | string | Customer email address |
| `review` | string | The customer review text |

---

## Workflow Nodes Explained

| Node | Type | Purpose |
|---|---|---|
| **Webhook** | Webhook | Receives POST requests at `/sentiment` |
| **Parse Request Body** | Set | Extracts `name`, `email`, `review` from the incoming payload and constructs the LLM prompt |
| **Ollama Chat Model** | Ollama LM | Connects to local Ollama instance with Llama 3.2 3B |
| **Analyze Review Sentiment** | LLM Chain | Sends the review to the model for sentiment classification |
| **Parse Model Response** | Set | Extracts the JSON result (`{sentiment: "..."}`) from the model output |
| **Merge Review & Sentiment** | Merge | Combines the original review data with the sentiment result |
| **Is Negative Sentiment** | IF | Branches: `negative` path sends email alert; all results go to Google Sheets |
| **Send Negative Review Alert** | Gmail | Sends an alert email with review details and timestamp |
| **Save to Google Sheets** | Google Sheets | Appends a row with Name, Email, Review, Sentiment, Date |

---

## Project Structure

```
ai-customer-review-processor/
├── ai-customer-review-processor.json   # n8n workflow export
├── CREDENTIALS_SETUP.md                # Step-by-step credential setup guide
├── docker-compose.yml                  # Docker Compose for n8n + workflow
├── .env.example                        # Environment variable template
├── .gitignore                          # Files excluded from git
├── workflow-overview.png               # Workflow visualization
└── README.md                           # This file
```

---

## Troubleshooting

### "Ollama not reachable"
Make sure Ollama is running and accessible. In Docker, n8n uses `http://host.docker.internal:11434` by default. On Linux, you may need `http://172.17.0.1:11434`.

### "Google Sheets node shows error"
1. Verify your `GOOGLE_SHEETS_ID` is correct (the long ID in the sheet URL, not the full URL)
2. Make sure the credential in n8n is properly linked and the Google account has access to the sheet
3. Check that the sheet exists and the named tab matches `GOOGLE_SHEETS_SHEET_NAME`

### "Gmail node auth failed"
Gmail OAuth2 credentials require the n8n OAuth callback URL to be properly configured. See [n8n Gmail documentation](https://docs.n8n.io/integrations/builtin/credentials/google/).

### "Credential IDs are placeholders"
After importing the workflow, you must re-link credentials. Open each node, click on the credential, and select the ones you've created in your n8n instance.

---

## License

MIT — feel free to use, modify, and distribute. Built with [n8n](https://n8n.io/) and [Ollama](https://ollama.com/).
