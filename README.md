# WhatsApp-Driven Google Drive Assistant (n8n Workflow)

A smart automation built with **n8n**, enabling users to control Google Drive via WhatsApp using Twilio, OpenAI, and Google APIs.

---

## 🚀 Features

* 📁 `LIST /FolderName` – List files inside a folder
* 🔁 `MOVE /fileId /newParentId` – Move a file to another folder
* 🗑️ `DELETE /fileId` – Delete a file with optional confirmation
* 🧠 `SUMMARY /FolderName` – Summarize all documents in a folder
* 📜 Logging via Google Sheets
* 🔐 Webhook security support (optional)

---

## 🛠️ Prerequisites

* Docker + Docker Compose
* [Twilio Sandbox for WhatsApp](https://www.twilio.com/console/sms/whatsapp/learn)
* [Google Cloud Platform account](https://console.cloud.google.com/)
* [OpenAI API Key](https://platform.openai.com/account/api-keys)
* ngrok (for webhook tunneling during local dev)

---

## 📂 Setup Instructions

### 1. Clone Repo & Setup Environment

```bash
cp .env.sample .env
```

Update `.env` with your:

* Twilio Account SID, Auth Token, Sandbox Number
* Google OAuth Client ID/Secret
* OpenAI API Key

### 2. Start n8n in Docker

```bash
docker-compose up -d
```

Access n8n UI: [http://localhost:5678](http://localhost:5678)

### 3. Twilio WhatsApp Setup

* Join Twilio Sandbox (from Twilio Console)
* Set the webhook URL:

```
https://<your-ngrok-url>/webhook/whatsapp-in
```

### 4. Google Drive OAuth

* Create credentials in GCP Console
* Enable "Google Drive API"
* Use type: **Desktop App**
* Copy credentials into n8n > Credentials > Google Drive (OAuth2)

### 5. OpenAI

* Use `HTTP Request` node to call GPT-4o endpoint:

```http
POST https://api.openai.com/v1/chat/completions
Authorization: Bearer YOUR_OPENAI_API_KEY
```

---

## 💬 WhatsApp Commands

```
LIST /ProjectX
MOVE 1a2b3c4d5e /NewFolderId
DELETE 1a2b3c4d5e
SUMMARY /ProjectX
```

Add `HELP` or `?` for usage list (optional).

---

## 🛡️ Optional Enhancements

* **Confirm Deletion**: Require reply `CONFIRM DELETE <fileId>`
* **Command Parser**: Convert natural phrases like “move report.pdf to Archive”
* **Webhook Token**: Secure webhook with a secret key validation

---

## 📹 Demo Video

Add your `demo.mp4` here showing WhatsApp ↔ Google Drive interaction (≤ 5 mins).

---

## 📄 License

MIT – Customize, fork, and enhance freely.
