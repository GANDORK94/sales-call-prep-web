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

### Mac — step-by-step setup

Estimated time: **10–15 minutes**. No prior coding experience needed.

---

#### Prerequisites

Before starting, you need two free tools installed on your Mac.

**Python 3.9+**

Open **Terminal** (press `Cmd + Space`, type *Terminal*, hit Enter) and check if Python is already installed:

```bash
python3 --version
```

If you see a version number like `3.11.x`, you're good. If not, download the installer from [python.org/downloads](https://www.python.org/downloads/) and run it.

**Git**

Check if Git is installed:

```bash
git --version
```

If not, run the following command — a dialog will appear asking you to install the Xcode Command Line Tools. Click **Install** and wait a few minutes.

```bash
xcode-select --install
```

**Anthropic API key**

1. Go to [console.anthropic.com](https://console.anthropic.com) and create a free account (or log in).
2. Click **API Keys** in the left sidebar → **Create Key**.
3. Copy the key (starts with `sk-ant-...`). You won't be able to see it again.

> Keep your API key private — treat it like a password.

---

#### Setup steps

**1. Open Terminal and download the project**

Open **Terminal** (press `Cmd + Space`, type *Terminal*, hit Enter), then run:

```bash
cd ~/Desktop
git clone https://github.com/GANDORK94/sales-call-prep-web.git
```

A folder called `sales-call-prep-web` will appear on your Desktop.

**2. Navigate into the project folder**

> ⚠️ This step is important. Every command from here onwards must be run from inside this folder.

```bash
cd ~/Desktop/sales-call-prep-web
```

Your terminal prompt should now end with `sales-call-prep-web`. If it still shows `Desktop`, run the command above again.

**3. Create a virtual environment**

```bash
python3 -m venv venv
```

**4. Activate the virtual environment**

```bash
source venv/bin/activate
```

You'll see `(venv)` appear at the start of your terminal prompt — that means it's active.

**5. Install dependencies**

```bash
pip install -r requirements.txt
```

Text will scroll past as packages install. Wait for it to finish (usually under a minute).

**6. Add your API key**

Run the command below, replacing `YOUR_KEY_HERE` with your actual key from the prerequisites step:

```bash
echo "ANTHROPIC_API_KEY=YOUR_KEY_HERE" > .env
```

For example: `echo "ANTHROPIC_API_KEY=sk-ant-abc123" > .env`

**7. Start the app**

```bash
python app.py
```

You'll see output like:

```
 * Running on http://127.0.0.1:5001
 * Press CTRL+C to quit
```

Open your browser and go to `http://localhost:5001`. The app is ready to use.

---

#### Starting the app again later

Each time you want to run the app, open Terminal and run these three commands in order:

```bash
cd ~/Desktop/sales-call-prep-web
source venv/bin/activate
python app.py
```

Then open `http://localhost:5001` in your browser. To stop the app, press `Ctrl + C` in the terminal.

---

#### Troubleshooting

| Problem | Fix |
|---|---|
| `python3: command not found` | Python isn't installed — go back to the Prerequisites section |
| `Module not found` error | Virtual environment not active — make sure you see `(venv)` in your prompt, then re-run `pip install -r requirements.txt` |
| API error when generating a briefing | Check your `.env` file has the correct key with no spaces around `=` |
| `Port 5000 already in use` | On macOS this is usually AirPlay Receiver. Go to **System Settings → General → AirDrop & Handoff** and turn off **AirPlay Receiver**. The app has been updated to run on port 5001 by default — open `http://localhost:5001`. |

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
