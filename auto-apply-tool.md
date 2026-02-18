# Auto-Apply Tool — Exa + Browserbase Template

Source: https://www.browserbase.com/templates/exa-browserbase

Automates job discovery and application using Exa AI search + Browserbase/Stagehand browser agent.

---

## What It Does

5-step automated pipeline:

1. **Job Discovery** — Exa AI-powered search to find companies and postings
2. **Career Page ID** — Domain-specific Exa searches to find the right apply page
3. **Data Extraction** — Stagehand parses titles, requirements, responsibilities
4. **Response Generation** — AI generates tailored application content per role
5. **Form Completion** — Automated form filling, resume upload, concurrent submissions

---

## Stack

| Layer | Tool |
|---|---|
| Search | Exa AI |
| Browser Automation | Browserbase + Stagehand |
| Scripting | Playwright |
| Languages | TypeScript or Python |

---

## Setup

**TypeScript:**
```bash
npx create-browser-app --template exa-browserbase
```

**Python:**
```bash
uvx create-browser-app --template exa-browserbase
```

---

## Use Case for This Repo

Point this at the job postings in `README.md`, feed it your resume, and let it auto-fill applications for the quant intern roles in bulk.

Useful for applying to the watch-list firms (Jump, Optiver, Kronos) the moment they re-open.
