# 💬 CommentInsight (n8n Edition)

### AI-Powered Comment Intelligence & Sentiment Analysis, built with n8n

![n8n](https://img.shields.io/badge/n8n-workflows-EA4B71?logo=n8n&logoColor=white)
![Claude](https://img.shields.io/badge/AI-Anthropic%20Claude-D97757)
![YouTube](https://img.shields.io/badge/YouTube-Data%20API%20v3-FF0000?logo=youtube&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-self--hosted-2496ED?logo=docker&logoColor=white)
![License](https://img.shields.io/github/license/girmamogestekle/CommentInsight-n8n)

**CommentInsight** collects user comments from platforms such as **YouTube**, analyzes them with **AI sentiment analysis**, and turns thousands of raw comments into clear audience insights: what people love, what they complain about, and what to do next.

It is built as a set of **modular n8n workflows**: an API gateway, platform connectors, and an AI sentiment service powered by Claude.

---

## ✨ Features

### ✅ YouTube Integration
- Fetch **total comment count** for a video
- Fetch **paginated comments** (`pageSize`, `pageToken`)
- Fetch **recent comments**
- Normalize every response into a **unified comment model**

### ✅ Pagination
Every comment response returns consistent pagination metadata:
```json
{
  "pageSize": 20,
  "pageToken": "QURTSl9pM...",
  "nextPageToken": "QURTSl9pM2x...",
  "hasNextPage": true
}
```

### 🤖 AI Sentiment Analysis (Claude)
- Classifies each comment as **positive**, **negative**, or **neutral**
- Returns **sentiment counts** and percentages
- Generates an **overall AI summary** of audience opinion
- Produces a **recommendation** for the content creator or product team
- Includes **video content understanding** (title and description as context)

### 🗺️ Planned
- **More sources:** Reddit, Amazon Reviews, TikTok, Twitter/X, blog comments
- **More analysis:** topic extraction, emotion analysis, trend detection, toxicity and spam detection, multi-language support
- **Reports and agents:** scheduled AI reports and autonomous AI agents (n8n AI Agent node)

---

## 🏗️ Architecture

```mermaid
flowchart LR
    Client["🧑‍💻 Client<br/><small>Postman / Frontend</small>"] --> GW["🚪 API Gateway<br/><small>Webhook workflow</small>"]
    GW --> CON["🔀 Connector Router<br/><small>Switch by source</small>"]
    CON --> YT["▶️ YouTube Connector<br/><small>Sub-workflow</small>"]
    CON -. planned .-> RD["Reddit / TikTok / X<br/><small>Sub-workflows</small>"]
    YT --> API["🌐 YouTube Data API v3"]
    GW --> SEN["🤖 Sentiment Service<br/><small>Sub-workflow + Claude</small>"]
```

| Component | n8n Implementation |
|---|---|
| API Gateway | **Webhook** workflow that exposes the REST endpoints |
| Connector Router | **Switch** node that routes by `source` to a platform sub-workflow |
| YouTube Connector | Sub-workflow (HTTP Request + token-based pagination) |
| Sentiment Service | Sub-workflow (Anthropic Claude node) |
| Shared Data Model | **Code** node that normalizes data into one comment model |
| Secrets & Config | **n8n Credentials** (encrypted) + `.env` |
| Resilience | Node-level **Retry On Fail**, **Batching**, and **Wait** nodes |

### Design Principles
- **Separation of concerns:** one workflow per responsibility
- **Shared data model:** every connector returns the same comment structure
- **Platform abstraction:** adding a new source means adding one sub-workflow
- **Secret management:** no keys in workflows or Git; all secrets live in n8n Credentials
- **Environment isolation:** separate `.env` files for dev, staging, and prod
- **Scalable pagination:** token-based paging through YouTube's `nextPageToken`

> 📌 A diagram of every workflow is generated automatically in [`/diagrams`](./diagrams) on each commit.

---

## 🧩 Workflows

| File | Purpose |
|---|---|
| `workflows/01-api-gateway.json` | Webhook endpoints that validate requests and route them |
| `workflows/02-youtube-connector.json` | Fetches total, paginated, and recent comments |
| `workflows/03-sentiment-analysis.json` | Claude sentiment, summary, and recommendation |
| `workflows/04-error-handler.json` | Global error workflow: logs and notifies on failures |

---

## 🔌 API Usage

**Endpoint** (n8n Webhook):
```
POST http://localhost:5678/webhook/api/connectors/v1/comments/page
```

**Request body:**
```json
{
  "source": "YOUTUBE",
  "url": "https://www.youtube.com/watch?v=VIDEO_ID",
  "pageSize": 20,
  "pageToken": null
}
```

**Response:**
```json
{
  "source": "YOUTUBE",
  "videoId": "VIDEO_ID",
  "comments": [
    {
      "id": "Ugx...",
      "author": "Jane Doe",
      "text": "This tutorial saved me hours!",
      "likeCount": 42,
      "publishedAt": "2026-11-20T14:03:00Z"
    }
  ],
  "pageSize": 20,
  "nextPageToken": "QURTSl9pM2x...",
  "hasNextPage": true
}
```

**Sentiment endpoint:**
```
POST http://localhost:5678/webhook/api/sentiment/v1/analyze
```
```json
{
  "summary": { "positive": 128, "negative": 17, "neutral": 55 },
  "overallSentiment": "positive",
  "aiSummary": "Viewers found the tutorial clear and practical; a few reported outdated code in step 4.",
  "recommendation": "Pin a comment with updated code for step 4 and consider a follow-up video."
}
```

> 💡 While testing in the n8n editor, use the `/webhook-test/...` URL instead of `/webhook/...`.

---

## 🛠️ Tech Stack

| Area | Technology |
|---|---|
| Automation | **n8n** (self-hosted) |
| AI | **Anthropic Claude** (Claude Sonnet 5.5 / Opus 5.5) |
| Data source | **YouTube Data API v3** |
| Infrastructure | **Docker / Docker Compose** |
| Secrets | **n8n Credentials** (encrypted with `N8N_ENCRYPTION_KEY`) |
| CI/CD | **GitHub Actions**: auto-generated workflow diagrams |
| Environments | dev, staging, prod |

---

## 🚀 Getting Started

### Prerequisites
- [Docker Desktop](https://www.docker.com/products/docker-desktop/)
- A **YouTube Data API v3** key ([Google Cloud Console](https://console.cloud.google.com/))
- An **Anthropic API key** from the [Claude Console](https://console.anthropic.com/). Use a **workspace-scoped** key that starts with `sk-ant-api03-`.

### 1. Clone the repository
```bash
git clone https://github.com/girmamogestekle/CommentInsight-n8n.git
cd CommentInsight-n8n
```

### 2. Configure the environment
```bash
cp .env.example .env
```
Edit `.env` and set a strong `N8N_ENCRYPTION_KEY`. You can generate one with:
```bash
openssl rand -hex 32
```

### 3. Start n8n
```bash
docker compose up -d
```
Open **http://localhost:5678** and create your owner account.

### 4. Import the workflows
```bash
docker compose exec n8n n8n import:workflow --separate --input=/home/node/workflows
```
Or in the UI: **Workflows → Import from File**.

### 5. Add credentials (in the n8n UI)
| Credential | Type | Setting |
|---|---|---|
| `YouTube API Key` | **Query Auth** | Name: `key`, Value: your YouTube API key |
| `Anthropic Claude` | **Anthropic** | API key: `sk-ant-api03-...` |

Open each workflow and select these credentials on the nodes that need them.

### 6. Activate and test
Activate the **API Gateway** workflow, then send a request:
```bash
curl -X POST http://localhost:5678/webhook/api/connectors/v1/comments/page \
  -H "Content-Type: application/json" \
  -d '{"source":"YOUTUBE","url":"https://www.youtube.com/watch?v=VIDEO_ID","pageSize":20}'
```

---

## 📂 Project Structure

```
CommentInsight-n8n/
├── workflows/                    # Exported n8n workflow JSON files
├── diagrams/                     # Auto-generated Mermaid diagrams (GitHub Actions)
├── docs/                         # Architecture notes and screenshots
├── images/                       # README images
├── scripts/
│   ├── n8n_to_mermaid.py         # Converts workflow JSON → Mermaid diagram
│   └── export-workflows.sh       # Exports workflows from Docker into /workflows
├── .github/workflows/
│   └── diagrams.yml              # CI: regenerate diagrams on every push
├── docker-compose.yml            # n8n service
├── .env.example                  # Environment variable template
├── .gitignore
├── LICENSE
└── README.md
```

---

## 🔄 Saving Changes to Git

After editing workflows in n8n, export them and commit:
```bash
./scripts/export-workflows.sh
git add workflows/
git commit -m "feat: update youtube connector pagination"
git push
```
GitHub Actions then regenerates the diagrams in `/diagrams` automatically.

---

## 🔒 Security

- API keys are stored **only** in n8n Credentials, encrypted with `N8N_ENCRYPTION_KEY`.
- Exported workflow JSON contains credential **names and IDs**, never secret values.
- `.env`, the n8n database, and credential exports are excluded by `.gitignore`.
- **Never** commit `.env` or paste API keys into screenshots, issues, or chats.

---

## 🧠 AI Engineering Highlights

- **Structured LLM output:** Claude returns validated JSON (sentiment, counts, summary, recommendation) that downstream nodes can parse reliably
- **Prompt design:** video title and description are passed as context so the analysis understands what the comments refer to
- **Batching & cost control:** comments are processed in batches to stay within token limits and keep API costs predictable
- **Resilient API calls:** retries and rate-limit handling for both the YouTube and Claude APIs
- **Extensible by design:** new platforms plug in as sub-workflows; an autonomous AI agent is on the roadmap

---

## 🗺️ Roadmap

- [x] YouTube connector: total, paginated, and recent comments
- [x] Unified comment model and pagination
- [x] Claude sentiment analysis with summary and recommendation
- [x] Auto-generated workflow diagrams
- [ ] Reddit connector
- [ ] Amazon Reviews, TikTok, and Twitter/X connectors
- [ ] Topic extraction and emotion analysis
- [ ] Toxicity and spam detection
- [ ] Multi-language support
- [ ] Scheduled AI reports (email or Slack)
- [ ] Autonomous AI agent (n8n AI Agent node)

---

## 👤 Author

**Girma Moges Teklemariam**
AI Engineer | Software Engineer | LLM Applications & Workflow Automation

- 💼 LinkedIn: [your-linkedin](https://linkedin.com/in/your-profile)
- 🐙 GitHub: [@girmamogestekle](https://github.com/girmamogestekle)
- 📧 Email: your.email@example.com

> 💡 Available for freelance AI automation, LLM integration, and n8n workflow projects.

---

## 📄 License

This project is licensed under the [MIT License](LICENSE).
