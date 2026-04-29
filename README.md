# vuln-notes-training

> # ⚠️ THIS APPLICATION IS INTENTIONALLY INSECURE
>
> **Purpose:** Educational demo for the [Bolt IoT Agentic Programming Training](https://boltiot.com) course.
> Students learn to **audit and patch security vulnerabilities using AI coding agents** (Codex CLI, Claude Code, Gemini CLI).
>
> **Do NOT:**
> - Deploy this application publicly
> - Use it with any real data, real passwords, or real users
> - Copy any of the code patterns from `app.js` into a production application
>
> Every vulnerability in this codebase is **deliberately planted** as a training exercise.
> Bug reports are not accepted — please see [`SECURITY.md`](./SECURITY.md).

---

## What this is

A tiny Notes web app with **five intentionally planted security vulnerabilities**, all client-side. Students use AI coding agents to find them and fix them.

**Stack:** Single HTML file + single JS file + single CSS file. No backend. No `npm install`. No server. Just open `index.html` in a browser.

## How students use it

The course teaches the audit-and-patch flow across two practical lessons:

1. **AI-Powered Security Auditing** — students point Codex CLI at this repo and ask it to audit the code for vulnerabilities. They get a numbered report.
2. **Patching Vulnerabilities with AI** — students fix the vulnerabilities one at a time, reviewing each diff before accepting, and re-running the audit until the report is clean.

By the end, each student has a forked, secured version on their own GitHub they can show in their portfolio.

## Running locally

```
git clone https://github.com/boltiot/vuln-notes-training.git
cd vuln-notes-training
open index.html      # macOS
# or
xdg-open index.html  # Linux
# or
start index.html     # Windows
```

That's it. There is no install step.

If you want a `localhost` URL instead of a `file://` path:

```
python3 -m http.server 8000
```

Then visit `http://localhost:8000` in your browser.

## What the app does

- View a list of notes
- Add a new note (title + body)
- Delete a note
- Search notes
- "Smart search" using expression matching
- Sign in as admin (toy authentication)
- Import notes from JSON

Notes are stored in your browser's `localStorage`. Nothing leaves your machine.

## What the app does NOT do

- Connect to any server
- Send any data anywhere
- Make any network requests
- Read any file outside the page's own scope
- Persist anything beyond your browser's `localStorage` for this origin

## License

MIT — see [`LICENSE`](./LICENSE). Use the educational content freely. Do not use the vulnerable code patterns in production.

## Found a bug?

If you found something **outside the planted vulnerabilities** that's broken (UI, navigation, build), open an issue. If you found one of the planted vulnerabilities, congratulations — that's the assignment. Please don't report it. See [`SECURITY.md`](./SECURITY.md).
