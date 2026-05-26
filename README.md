# Sales Call Prep Agent — Web

A browser-based version of the [Sales Call Prep Agent](https://github.com/GANDORK94/sales-call-prep-agent). Enter a company name, prospect role, and optional notes. Get a full pre-call briefing rendered on the page in under a minute.

Built with Flask and the Anthropic Claude API. No database, no login, no framework overhead.

---

## What it does

The same four-step agent workflow from the CLI version, exposed through a web form:

1. **Plan** — decides the angle before generating
2. **Context** — organizes what is known about the company and persona
3. **Brief** — generates a seven-section pre-call briefing
4. **Review** — flags weak spots in its own output

The briefing renders as formatted HTML in the browser. No markdown symbols, no copying to a separate viewer.

---

## How to run locally

**1. Clone the repo**

```bash
git clone https://github.com/GANDORK94/sales-call-prep-web.git
cd sales-call-prep-web
```

**2. Create and activate a virtual environment**

```bash
python3 -m venv venv
source venv/bin/activate
```

**3. Install dependencies**

```bash
pip install -r requirements.txt
```

**4. Add your Anthropic API key**

Create a `.env` file in the project root:

```
ANTHROPIC_API_KEY=your_key_here
```

**5. Start the server**

```bash
python app.py
```

Open [http://localhost:5000](http://localhost:5000) in your browser.

---

## File structure

```
sales-call-prep-web/
├── app.py              # Flask server: routes and request handling
├── agent.py            # Four-step agent workflow
├── prompts.py          # One prompt per agent step
├── requirements.txt    # anthropic, flask, python-dotenv
└── templates/
    └── index.html      # Form, spinner, and output display
```

---

## Tech stack

| Tool | Purpose |
|---|---|
| Python 3.9+ | Core language |
| Flask | Web server |
| [Anthropic Python SDK](https://github.com/anthropics/anthropic-sdk-python) | Claude API client |
| Claude Sonnet (`claude-sonnet-4-6`) | Language model |
| python-dotenv | Loads API key from `.env` |
| marked.js (CDN) | Renders markdown as HTML in the browser |

---

## Related

CLI version: [sales-call-prep-agent](https://github.com/GANDORK94/sales-call-prep-agent)

---

## License

MIT
