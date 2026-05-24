# 🤖 AI Competitive Intelligence Feed

> An automated multi-agent system that tracks competitor activity daily and delivers a smart morning briefing to your inbox — built with n8n, Google Gemini AI, and Hacker News API.

**Built by [Saif Ulla Khan F](https://github.com/saifulla-khan)**

---

## 🚀 What It Does

<img width="1916" height="1033" alt="Screenshot 2026-05-24 125321" src="https://github.com/user-attachments/assets/8b8f9892-0ec5-4c5b-b7cb-6b20e6e3f781" />


Every morning at 8AM, this system automatically:

1. **Fetches** the latest news about your competitors from Hacker News
2. **Analyzes** each competitor using an AI agent (Google Gemini) to extract business signals — new products, pricing changes, partnerships, hiring moves
3. **Rates** each signal by importance: 🔴 High / 🟡 Medium / 🟢 Low
4. **Synthesizes** all reports into a single executive briefing
5. **Delivers** a clean HTML email to your inbox — zero manual effort

No more manually googling competitors. No more missing major moves. Just open your email.

---

## 🧠 Multi-Agent Architecture

```
Schedule Trigger (8AM daily)
        │
        ▼
Define Competitors (array of company names)
        │
        ▼
Split Into Competitors (one item per company)
        │
        ▼
Fetch Competitor News (Hacker News API — free, no auth)
        │
        ▼
Format News Data
        │
        ▼
┌─────────────────────────────────┐
│  Agent 1: Intelligence Agent    │  ← runs once per competitor
│  Model: Gemini 1.5 Flash        │
│  Output: structured JSON with   │
│  signals + threat level         │
└─────────────────────────────────┘
        │
        ▼
Aggregate All Reports
        │
        ▼
┌─────────────────────────────────┐
│  Agent 2: Briefing Writer       │  ← runs once total
│  Model: Gemini 1.5 Flash        │
│  Output: polished HTML email    │
└─────────────────────────────────┘
        │
        ▼
Format Email → Send via Gmail
```

---

## 🛠️ Tech Stack

| Tool | Purpose |
|------|---------|
| [n8n](https://n8n.io) | Workflow orchestration & automation |
| [Google Gemini 1.5 Flash](https://aistudio.google.com) | AI agents for analysis & writing |
| [Hacker News Algolia API](https://hn.algolia.com/api) | Free real-time competitor news |
| Gmail OAuth2 | Email delivery |

---

## ⚙️ How to Set It Up

### Prerequisites
- n8n instance (cloud or self-hosted)
- Google Gemini API key (free at [aistudio.google.com](https://aistudio.google.com))
- Gmail account

### Steps

1. **Import the workflow** — download `workflow.json` and import it into your n8n instance via `File → Import`

2. **Add your competitors** — open the `Define Competitors` node and update the array:
   ```
   ["OpenAI", "Anthropic", "Your Competitor Here"]
   ```

3. **Connect Gemini API** — add your Gemini API key as a credential in both AI agent nodes

4. **Connect Gmail** — authenticate with Gmail OAuth2 on the `Send Morning Briefing` node

5. **Update recipient email** — set your email address in the `Format Email` node

6. **Activate** — toggle the workflow ON and it runs every morning at 8AM automatically

---

## 📬 Sample Output

The briefing email includes:
- **Executive Summary** — 2-3 sentence overview of the competitive landscape
- **Per-Competitor Section** — signals with importance ratings and threat level
- **This Week's Actions** — top 3 things your product team should do

---

## 💡 Why I Built This

Tools like Crayon charge thousands of dollars per month for competitive intelligence. I built an open-source alternative in a weekend using n8n + Gemini AI that does the same core job for free.

This project demonstrates:
- Multi-agent AI orchestration
- Full automation with zero ongoing manual effort
- Real-world use of LLMs for structured data extraction
- n8n workflow design patterns

---

## 📄 License

MIT — use it, fork it, build on it.

---

*Built with n8n + Google Gemini AI | [@saifulla-khan](https://github.com/saifulla-khan)*
