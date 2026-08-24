# Workforce AI Security Demo

A standalone browser-based demo that simulates inline inspection of employee GenAI prompts.

## Features

- Employee AI assistant experience
- Predefined demo scenarios
- Sensitive data / PII detection
- Secret and credential detection
- Source-code / IP detection
- Prompt-injection detection
- Risk score (0-100)
- ALLOW / WARN / BLOCK policy enforcement
- Security-event timeline
- Demo metrics dashboard
- Responsive layout
- No backend required

## Run locally

Just open `index.html` in a modern browser.

For a local web server:

```bash
python -m http.server 8000
```

Then browse to:

```text
http://localhost:8000
```

## GitHub Codespaces

Copy these files into the root of your repository:

- `index.html`
- `style.css`
- `app.js`

Then start a web server:

```bash
python -m http.server 8000
```

Open port 8000 from the Codespaces "Ports" tab.

## GitHub Pages

1. Push these files to the repository.
2. Go to **Settings → Pages**.
3. Set source to **Deploy from a branch**.
4. Select your main branch and `/ (root)`.
5. Save.

## Important

This version is a simulator. It does **not** send prompts to OpenAI, Azure OpenAI, ChatGPT, or any external service.

For a production-style version, add a backend endpoint:

```text
Browser
   |
   v
Security API / Policy Engine
   |------- BLOCK / WARN
   |
   +------- ALLOW ------> Approved LLM
```

Never put real LLM API keys in `app.js` or other browser-side JavaScript.
