## Setting Up Credentials

This project requires three sets of credentials in n8n. Follow the steps below after importing the workflow.

### 1. Google Sheets

1. Go to **n8n → Credentials → Add Credential**
2. Search for **"Google Sheets OAuth2 API"**
3. Follow the OAuth2 flow (connect your Google account)
4. Name the credential: `Google Sheets account`

### 2. Gmail (Email Alerts)

1. Go to **n8n → Credentials → Add Credential**
2. Choose **"Gmail OAuth2"** (or SMTP if preferred)
3. Follow the OAuth2 flow (connect your Gmail account)
4. Name the credential: `Gmail account`

### 3. Ollama (Local LLM)

1. Go to **n8n → Credentials → Add Credential**
2. Search for **"Ollama API"**
3. Set the base URL to your Ollama instance (default: `http://localhost:11434`)
4. Name the credential: `Ollama account`

### 4. Environment Variables

Create a `.env` file from the template and fill in your values:

```bash
cp .env.example .env
```

Then edit `.env` with your actual configuration:

| Variable | Description |
|---|---|
| `GOOGLE_SHEETS_ID` | Your Google Sheets spreadsheet ID |
| `GOOGLE_SHEETS_SHEET_NAME` | Sheet name (default: `Sheet1`) |
| `ALERT_EMAIL` | Email to receive negative review alerts |
| `OLLAMA_BASE_URL` | Ollama server URL |
| `N8N_BASIC_AUTH_USER` | n8n login username |
| `N8N_BASIC_AUTH_PASSWORD` | n8n login password |

### 5. Import the Workflow

After setting up credentials, import `ai-customer-review-processor.json` into n8n:

1. Open n8n (default: `http://localhost:5678`)
2. Go to **Workflows → Import from File**
3. Select `ai-customer-review-processor.json`
4. Re-link the credentials on each node (they will show as "missing" since credential IDs are instance-specific)
5. Activate the workflow

### Getting Your Google Sheets ID

Open your Google Sheet and copy the ID from the URL:

```
https://docs.google.com/spreadsheets/d/1aBcDeFgHiJkLmNoPqRsTuVwXyZ/edit
                                       ^^^^^^^^^^^^^^^^^^^^^^^^
                                       This is your GOOGLE_SHEETS_ID
```
