# INTEL — Competitive Intelligence Agent Harness

> A multi-agent research system that autonomously gathers, analyses, and synthesises competitive intelligence using a 4-agent orchestration architecture powered by the Anthropic Claude API.

![Architecture](https://img.shields.io/badge/Architecture-Multi--Agent_Harness-e8a020?style=flat-square)
![Model](https://img.shields.io/badge/Model-Claude_Sonnet_4-2dd4bf?style=flat-square)
![Tools](https://img.shields.io/badge/Tools-Web_Search-60a5fa?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-a78bfa?style=flat-square)

---

## What This Is

INTEL is a **browser-based agent harness** that demonstrates how to build effective multi-agent AI systems. Rather than relying on a single monolithic prompt, it decomposes the research task across four specialised agents — each with a distinct role, system prompt, and tool access — orchestrated in a supervisor-dispatcher pattern.

Given a target company or topic and a research focus (competitors, market, technology, financial, or general), the harness autonomously:

1. Plans a tailored 4-query research agenda
2. Executes live web searches for each query
3. Synthesises findings into structured intelligence
4. Produces a polished, executive-grade briefing

The result is a fully rendered intelligence report with sections for market position, key signals, competitive landscape, SWOT, strategic implications, and key data points — all generated from live web data, not stale training knowledge.

---

## Live Demo

Open `intel-harness.html` directly in any modern browser. No server required — it runs entirely client-side via the Anthropic API.

---

## Setup

### Prerequisites

- A modern browser (Chrome, Edge, Firefox, Safari)
- An [Anthropic API key](https://console.anthropic.com/) with access to `claude-sonnet-4-20250514` and the `web_search_20250305` tool

### Running Locally

```bash
git clone https://github.com/YOUR_USERNAME/intel-harness.git
cd intel-harness
open intel-harness.html   # macOS
# or: start intel-harness.html  (Windows)
# or: xdg-open intel-harness.html  (Linux)
```

The app will prompt for your Anthropic API key on first use — or you can hardcode it in the `callClaude()` function (not recommended for shared environments).

> **Note:** The `web_search` tool (`web_search_20250305`) is a built-in Anthropic server-side tool. You do not need to implement a search backend — it is handled automatically by the API.

### API Key Configuration

The app calls the Anthropic API directly from the browser. To add your key, locate this section in `intel-harness.html`:

```js
async function callClaude(payload) {
  const res = await fetch('https://api.anthropic.com/v1/messages', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      'x-api-key': 'YOUR_API_KEY_HERE',      // ← add your key
      'anthropic-version': '2023-06-01',
      'anthropic-dangerous-direct-browser-access': 'true'
    },
    ...
  });
}
```

---

## Agent Architecture

The harness implements a **Supervisor → Parallel Specialist → Synthesis → Output** pattern — a foundational multi-agent design used in production intelligence systems.

```
User Input (company + focus)
        │
        ▼
┌───────────────┐
│  SUPERVISOR   │  Plans research agenda
│  Agent (SUP)  │  Output: JSON {title, queries[4]}
└───────┬───────┘
        │ dispatches 4 queries
        ▼
┌───────────────┐
│  WEB SEARCH   │  Executes each query via web_search tool
│  Agent (SRC)  │  4 sequential API calls w/ live web access
└───────┬───────┘
        │ raw research blocks
        ▼
┌───────────────┐
│   ANALYST     │  Extracts structured intelligence
│  Agent (ANL)  │  SWOT, signals, data points, dynamics
└───────┬───────┘
        │ structured analysis
        ▼
┌───────────────┐
│    WRITER     │  Composes executive-grade briefing
│  Agent (WRT)  │  Markdown report with 7 sections
└───────┬───────┘
        │
        ▼
   Intelligence Report (rendered in-browser)
```

### Agent Profiles

| Agent | Role | Tools | Output |
|-------|------|-------|--------|
| **Supervisor** | Research planning & query generation | None (pure reasoning) | JSON research plan |
| **Web Search** | Live data gathering | `web_search_20250305` | 4× raw research summaries |
| **Analyst** | Intelligence synthesis & extraction | None (reasoning over data) | Structured analysis block |
| **Writer** | Report composition & formatting | None (reasoning over analysis) | Markdown intelligence briefing |

### Why This Architecture?

**Role separation** — each agent has a focused system prompt tuned for one task. The Supervisor doesn't write prose. The Writer doesn't decide what to search. Specialisation produces sharper outputs than a single jack-of-all-trades prompt.

**Supervisor pattern** — the Supervisor's only job is to decompose the problem into concrete, searchable queries. This means the search agent gets precise, well-formed inputs rather than vague instructions — dramatically improving retrieval quality.

**Sequential search** — searches run one at a time (not in parallel) to respect rate limits and allow the harness to update the UI after each result. In a production system, these could be parallelised with `Promise.all()`.

**Single-pass synthesis** — the Analyst and Writer each see all prior context in one shot. This avoids the "telephone game" degradation of chaining too many agents in sequence.

---

## Features

### Core Functionality
- **4-agent orchestration** — Supervisor, Web Search, Analyst, and Writer agents with distinct roles
- **Live web intelligence** — real-time search via Anthropic's built-in `web_search` tool
- **5 research focus modes** — General, Competitor Analysis, Market Positioning, Technology & Product, Financial & Growth
- **Structured output** — 7-section executive briefing: Executive Summary, Market Position, Key Signals, Competitive Landscape, Strengths & Vulnerabilities, Strategic Implications, Key Data Points

### UI / UX
- **Live agent status panel** — each agent card activates, shows a loading spinner, and marks done in sequence
- **Real-time activity log** — timestamped, colour-coded per agent (amber = Supervisor, blue = Search, purple = Analyst, teal = Writer)
- **4-stage progress pipeline** — visual pipeline tracker in the report toolbar
- **Markdown report rendering** — beautifully styled report with section headers, bold callouts, and proper typography
- **Dark intelligence aesthetic** — grid-background dark UI with accent colours tuned per agent role

### Data Management
- **Report persistence** — save reports to browser storage; reload any past report in one click
- **Markdown export** — download any report as a `.md` file for sharing or archiving
- **Report metadata** — each report records target, focus, generation time, and elapsed seconds

---

## Project Structure

```
intel-harness/
├── intel-harness.html    # Self-contained single-file application
└── README.md             # This file
```

The entire harness lives in a single HTML file — no build step, no dependencies to install, no server required. External dependencies (the `marked.js` markdown renderer) are loaded from cdnjs at runtime.

---

## Extending the Harness

### Add a New Agent

Each agent is a plain `async function` that calls `callClaude()` with a focused system prompt. To add a new agent (e.g. a fact-checker):

```js
async function agentFactChecker(report) {
  setAgent('factcheck', 'active', 'verifying claims...');
  const data = await callClaudeWithSearch({
    system: `You are a fact-checking agent. Verify the key claims in the report using web search.
Flag anything that cannot be confirmed and annotate with confidence levels.`,
    messages: [{ role: 'user', content: report }]
  });
  return extractText(data);
}
```

Then call it from the orchestrator (`runIntelligence()`) after the Writer step.

### Change the Research Depth

To add more search queries, update the Supervisor's system prompt to request 6 or 8 queries instead of 4. The `agentSearchAll()` function handles any number of queries dynamically.

### Swap the Model

Change the model string in `callClaude()`:

```js
model: 'claude-opus-4-20250514'   // More capable, slower
model: 'claude-haiku-4-5-20251001' // Faster, more economical
```

---

## Token & Cost Considerations

A full 4-query sweep makes **6 API calls** total:

| Call | Agent | Approx. Tokens |
|------|-------|----------------|
| 1 | Supervisor (plan) | ~300 in / ~150 out |
| 2–5 | Web Search ×4 | ~400 in / ~500 out each |
| 6 | Analyst | ~2,000 in / ~600 out |
| 7 | Writer | ~800 in / ~800 out |

Total per sweep: roughly **~7,000–9,000 tokens**. At Claude Sonnet 4 pricing, this is a few cents per report.

---

## Security Notes

- **Never commit your API key.** Use environment variables or a backend proxy in production.
- The app uses `anthropic-dangerous-direct-browser-access: true` which is intentional for local/demo use — in production, proxy requests through your own backend to keep the key server-side.
- Saved reports are stored in browser `localStorage` — they do not leave the client.

---

## Tech Stack

| Layer | Technology |
|-------|------------|
| Runtime | Vanilla HTML/CSS/JavaScript (no framework) |
| AI Model | Claude Sonnet 4 (`claude-sonnet-4-20250514`) |
| Web Search | Anthropic `web_search_20250305` built-in tool |
| Markdown | [marked.js](https://marked.js.org/) v9 via cdnjs |
| Fonts | Syne, JetBrains Mono, DM Sans via Google Fonts |
| Storage | Browser localStorage (via storage API wrapper) |

---

## Roadmap

- [ ] Parallel search execution with `Promise.allSettled()`
- [ ] PDF export of generated reports
- [ ] Configurable agent prompts via UI
- [ ] Report comparison view (run two targets side-by-side)
- [ ] Streaming output per agent (token-by-token rendering)
- [ ] Backend proxy mode for production deployments

---

## License

MIT — use freely, attribution appreciated.

---

## Acknowledgements

Built on [Anthropic's Claude API](https://docs.anthropic.com/) and the `web_search` tool. Inspired by real-world competitive intelligence workflows and the emerging pattern of multi-agent LLM orchestration.
