# PromptForge AI 2.0

**Smart Interactive Hindi, Hinglish & English to AI Agent Prompt Architect**

PromptForge AI 2.0 is a lightweight, beginner-friendly web app that converts rough prompts written in **Hindi (Devanagari)**, **Hinglish (Roman Hindi + English)**, or **English** into structured, production-ready **Master Prompts** for AI agents.

Instead of blindly rewriting a vague sentence, PromptForge acts like a prompt consultant first: it analyzes your idea, asks smart logical follow-up questions with clickable options, and then builds a complete prompt tailored to the AI tool you plan to use.

---

## Why PromptForge AI?

Beginners often write short prompts like *"mujhe website banani hai"* and get generic, average answers from AI tools because critical details are missing. PromptForge fixes that gap in 3 quick steps—with **no coding skills** and **no API key required for visitors**.

---

## How It Works (3-Step Workflow)

1. **Basic Idea**
   - Type your rough request in Hindi, Hinglish, or English (or click a quick example).
   - Auto-detect identifies your input script/language.
   - Choose the language in which you want PromptForge to ask follow-up questions (**Hinglish**, **Hindi**, or **English**).
   - Select your target AI agent.

2. **Smart Questions**
   - The AI analyzes your specific topic and asks **4 logical clarifying questions** along with *Why this matters* explanations.
   - Pick from clickable option chips (multi-select supported) or type your own custom answer.
   - Click **`+ Ask 2 More Deep Questions`** whenever you want deeper requirements uncovered.

3. **Master Prompt**
   - Combines your original idea and your answers into a structured 6-section Master Prompt:
     1. `ROLE & EXPERTISE`
     2. `OBJECTIVE & CONTEXT`
     3. `SPECIFIC REQUIREMENTS & USER PREFERENCES`
     4. `STEP-BY-STEP EXECUTION WORKFLOW`
     5. `CONSTRAINTS & QUALITY GUARDRAILS`
     6. `EXPECTED OUTPUT FORMAT`
   - View a **Before vs. After Agent Readiness** comparison (`24%` baseline clarity vs. structured score up to `99%`).
   - Switch between **Formatted Preview** and **Raw Copyable Text**, then click **Copy Advanced Prompt** and paste it directly into your target AI tool.

---

## Key Features

- **Multi-language Input:** Supports Devanagari Hindi, Roman Hinglish, and English with live language detection.
- **5 Target AI Agent Modes:**
  - **ChatGPT / Gemini / Claude** — All-rounder reasoning and everyday tasks
  - **Website & App Builder** — Bolt, Cursor, Lovable, and coding prompts
  - **Content & YouTube Agent** — Scripts, Reels, blogs, and ad copy
  - **Automation Agent** — n8n, Make, Zapier, and WhatsApp workflows
  - **Study & Research Agent** — Reports, notes, and exam prep
- **1-Click Smart Upgrades:** Refine any generated Master Prompt with a single click:
  - `+ Add Examples` — Adds concrete input/output examples
  - `Convert to XML Tags` — Restructures into `<role>`, `<context>`, `<instructions>`, `<constraints>`, `<output_format>`
  - `Make Stricter Rules` — Adds tighter anti-hallucination and edge-case rules
  - `Output in Hinglish` — Adapts the prompt into structured Roman Hinglish
- **Free Public AI Mode (Serverless Proxy):** Visitors do not need to paste their own API key. All requests pass through a Netlify Serverless Function where the owner's key stays hidden in environment variables.
- **Private Browser History:** Stores up to **20** recent prompts inside the visitor's own browser (`localStorage`) so they can reopen, copy, or clear them anytime.
- **Smart Offline Fallback:** If the serverless API key is not configured or `index.html` is opened directly without Netlify, the app still provides built-in clarifying questions and a structured template prompt. *(Live dynamic questions, `+ Ask 2 More Deep Questions`, and 1-Click Smart Upgrades require the live backend.)*
- **Keyboard Shortcut:** Press `Ctrl + Enter` (or `Cmd + Enter` on macOS) in Step 1 to analyze your prompt immediately.

---

## Example Inputs to Try

| Input Language | Example Prompt | Suggested Agent |
| :--- | :--- | :--- |
| **Hindi** | `मुझे अपने कपड़े के बिज़नेस के लिए एक वेबसाइट बनानी है` | Website & App Builder |
| **Hinglish** | `mujhe youtube channel ke liye viral tech video script likhwani hai` | Content & YouTube Agent |
| **Hinglish** | `mujhe whatsapp aur google sheets ko connect karke leads save karni hain` | Automation Agent |

---

## Project Structure

```text
promptforge-ai/
├── index.html                  # Complete frontend UI & client logic (HTML + Tailwind CDN + JS)
├── netlify.toml                # Netlify publish directory, functions path & HTTP security headers
├── netlify/
│   └── functions/
│       └── gemini.js           # Serverless Gemini API proxy (keeps GEMINI_API_KEY private)
└── README.md                   # Project documentation
```

---

## Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Frontend** | Vanilla HTML5, CSS3, JavaScript (no build step needed) |
| **Styling & Typography** | Tailwind CSS (CDN), Google Fonts (`Inter` & `JetBrains Mono`) |
| **Backend Proxy** | Netlify Serverless Functions (Node.js) |
| **AI Models** | Google Gemini API — `gemini-2.5-flash` (primary) with `gemini-2.0-flash` fallback |
| **Client Storage** | Browser `localStorage` (`promptforge_v2_public_history`) |

---

## Backend API Overview

All AI requests are sent from `index.html` to the Netlify Function endpoint:

- **Endpoint:** `POST /.netlify/functions/gemini`
- **Environment Variable:** `GEMINI_API_KEY` (stored in Netlify, never sent to the browser)
- **Validation & Guards:**
  - Accepts `POST` and CORS preflight `OPTIONS` requests (`405` otherwise).
  - Rejects payloads exceeding `35,000` characters (`413`) to prevent oversized requests.
  - Returns `500` (`MISSING_SERVER_KEY`) if `GEMINI_API_KEY` is missing, triggering the frontend's offline fallback.
  - Sets `X-Frame-Options: SAMEORIGIN` and `X-Content-Type-Options: nosniff` via `netlify.toml`.

---

## Deploy Your Own Free Copy (GitHub + Netlify)

No local terminal or coding setup is required:

1. **Fork or copy this repository** (`index.html`, `netlify.toml`, and `netlify/functions/gemini.js`) into your own GitHub account.
2. **Get a Gemini API key** from [Google AI Studio](https://aistudio.google.com).
3. **Import into Netlify:**
   - Open [app.netlify.com](https://app.netlify.com).
   - Click **Add new project** (or **Add new site**) → **Import an existing project** → **GitHub**.
   - Select your `promptforge-ai` repository and click **Deploy**.
4. **Add the secret API key:**
   - In your Netlify project, open **Project configuration** (or **Site configuration**) → **Environment variables**.
   - Click **Add a variable**:
     - **Key:** `GEMINI_API_KEY`
     - **Value:** Your Gemini API key from Google AI Studio
   - Save, then go to **Deploys** → **Trigger deploy** → **Deploy site**.

Once deployed, visitors can open the link and start forging prompts immediately without entering any API key.

---

## Privacy, Security & Usage Notes

- **API Key Safety:** The Gemini API key lives strictly inside Netlify Environment Variables and is not embedded in `index.html`.
- **Visitor Privacy:** Saved prompt history is stored locally inside each user's browser (`localStorage`), not in any central database.
- **Public Usage Limits:** If you host this publicly on a free Gemini API tier, heavy traffic may hit Google AI Studio's rate limits or quotas. Consider monitoring usage inside Google AI Studio or adding rate limiting if traffic grows.

---

## Author

Built by **Bhavya Agarwal** — focused on practical, accessible AI tools for everyday creators, students, and builders.
