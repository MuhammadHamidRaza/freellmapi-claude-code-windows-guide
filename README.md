# 🚀 FreeLLMAPI + Claude Code on Windows

### Run Claude Code with free and keyless AI models through your own local API gateway.

<p align="center">
  <strong>A beginner-friendly, step-by-step Windows setup guide</strong><br/>
  Install · Configure · Connect · Code
</p>

<p align="center">
  <img src="https://img.shields.io/badge/OS-Windows-0078D6?style=for-the-badge&logo=windows&logoColor=white" alt="Windows"/>
  <img src="https://img.shields.io/badge/Node.js-20.18%2B-339933?style=for-the-badge&logo=nodedotjs&logoColor=white" alt="Node.js"/>
  <img src="https://img.shields.io/badge/Claude_Code-Compatible-D97757?style=for-the-badge" alt="Claude Code"/>
  <img src="https://img.shields.io/badge/Cost-Free%20providers-16A34A?style=for-the-badge" alt="Free providers"/>
</p>

<p align="center">
  <em>Use Claude Code with available free/keyless providers — without requiring a paid Anthropic API key for this setup.</em>
</p>

---

## ✨ What is this guide about?

Want to use **Claude Code** but don't have a paid Anthropic API subscription?

This guide shows you how to connect Claude Code to **FreeLLMAPI**, a local API gateway that can route requests to available AI providers, including providers that support keyless access.

You will learn how to:

- Install FreeLLMAPI on Windows.
- Start its local API server and dashboard.
- Enable available free/keyless providers.
- Generate and configure your Unified API Key.
- Connect Claude Code to your local gateway.
- Test your setup and troubleshoot common errors.

> **Important:** Free/keyless provider availability, model access, rate limits, and terms can change. This guide does not guarantee unlimited or uninterrupted free usage.

## 🧭 Table of Contents

- [How It Works](#-how-it-works)
- [Requirements](#-requirements)
- [Step 1 — Install the Requirements](#-step-1--install-the-requirements)
- [Step 2 — Download FreeLLMAPI](#-step-2--download-freellmapi)
- [Step 3 — Start the Gateway](#-step-3--start-the-gateway)
- [Step 4 — Open the Dashboard](#-step-4--open-the-dashboard)
- [Step 5 — Enable Free Providers](#-step-5--enable-free-providers)
- [Step 6 — Copy Your Unified API Key](#-step-6--copy-your-unified-api-key)
- [Step 7 — Connect Claude Code](#-step-7--connect-claude-code)
- [Step 8 — Test Your Setup](#-step-8--test-your-setup)
- [Useful URLs](#-useful-urls)
- [Troubleshooting](#-troubleshooting)
- [Security Best Practices](#-security-best-practices)
- [Official Resources](#-official-resources)

## 🔄 How It Works

FreeLLMAPI runs locally on your computer and acts as a bridge between Claude Code and the AI providers configured in your gateway.

```mermaid
flowchart TD
    A["💻 You"] --> B["Claude Code"]
    B --> C["FreeLLMAPI Gateway<br/>localhost:3001"]
    C --> D["Provider Selection / Routing"]
    D --> E["Free or Keyless AI Providers"]
    E --> F["🤖 AI Model Response"]
    F --> B
```

**The important idea:** Claude Code communicates with your local gateway. FreeLLMAPI handles the connection to the configured providers.

## 📋 Requirements

Before starting, make sure you have these tools installed:

| Tool | Purpose | Download |
|---|---|---|
| Git | Download the source code | [Git for Windows](https://git-scm.com/downloads) |
| Node.js 20.18+ | Run FreeLLMAPI and its CLI | [Node.js](https://nodejs.org/) |
| Claude Code | AI coding assistant | [Official documentation](https://code.claude.com/docs/en/overview) |

### Verify your installation

Open **Command Prompt (CMD)** and run:

```cmd
node --version
npm --version
git --version
```

Make sure Node.js is version **20.18 or newer**.

## 1️⃣ Step 1 — Install the Requirements

If you haven't installed Git and Node.js yet:

1. Download Git for Windows.
2. Install Node.js 20.18 or newer.
3. Follow the Claude Code installation instructions in its official documentation.
4. Open a new CMD window.
5. Run the version commands above.

If a command is not recognized, reopen CMD after installation. If it still fails, check that the application was added to your Windows PATH.

## 2️⃣ Step 2 — Download FreeLLMAPI

Open Command Prompt and clone the official repository:

```cmd
git clone https://github.com/tashfeenahmed/freellmapi.git
```

Enter the project directory:

```cmd
cd freellmapi
```

Install dependencies:

```cmd
npm install
```

Wait until npm finishes installing the packages.

## 3️⃣ Step 3 — Start the Gateway

Start the development environment:

```cmd
npm run dev
```

The local services should normally be available at:

| Service | Address |
|---|---|
| API Gateway | `http://localhost:3001` |
| Development Dashboard | `http://localhost:5173` |

> **Keep this terminal open.** Closing it stops the development server.

## 4️⃣ Step 4 — Open the Dashboard

Open your browser and visit:

**[http://localhost:5173](http://localhost:5173)**

The dashboard is where you can manage providers, models, API keys, and related settings.

### Dashboard preview

<!-- Add your own screenshot here after capturing the running dashboard. -->
<!-- Recommended file: assets/dashboard.png -->

<p align="center">
  <em>📸 Dashboard screenshot — add your actual FreeLLMAPI dashboard image here.</em>
</p>

To add a screenshot:

1. Create an `assets` folder in your GitHub repository.
2. Capture the dashboard while FreeLLMAPI is running.
3. Save the screenshot as `assets/dashboard.png`.
4. Replace this placeholder with:

```html
<p align="center">
  <img src="assets/dashboard.png" alt="FreeLLMAPI dashboard" width="900"/>
</p>
```

**Before uploading:** Hide API keys, tokens, private information, and account details.

## 5️⃣ Step 5 — Enable Free and Keyless Providers

Inside the dashboard:

1. Open the **Models** section.
2. Review the available providers and models.
3. Identify providers that support keyless access.
4. Enable the providers you want to use.
5. Check their health and status.
6. Review the fallback chain and model availability.

Examples of providers shown during the setup include:

| Provider | What to check |
|---|---|
| AI Horde | Availability and model access |
| AI Sense | Provider health |
| HAL-X | Available models |
| Keenable | Provider status |
| Kilo Gateway | Gateway availability |
| OVH | Credentials and model availability |
| Parallel | Provider configuration |

> **Note:** This is an illustrative list, not a guarantee that every provider is currently available or keyless. Check the live dashboard for current requirements.

## 6️⃣ Step 6 — Copy Your Unified API Key

This is one of the most important steps.

FreeLLMAPI provides a **Unified API Key** that your coding agent uses to authenticate with the local gateway.

Follow these steps:

1. Open the dashboard.
2. Navigate to **Keys**.
3. Find the Unified API Key.
4. Click the **Copy** button.
5. Keep the complete key private.

### ⚠️ Important: Do not copy the masked preview

The dashboard may show something similar to:

```text
freellma••••••••••••4d4b
```

That is only a masked preview. It is **not** your complete API key.

Use the dashboard's Copy button to copy the actual key.

**Never share your complete key in:**

- YouTube videos or screenshots.
- Public GitHub repositories.
- Public messages or comments.
- Screen recordings.

## 7️⃣ Step 7 — Connect Claude Code

Now connect Claude Code to your local FreeLLMAPI gateway.

### Check Claude Code

Open a new CMD window:

```cmd
claude --version
```

If the command works, continue.

### Set your Unified API Key

In that same CMD window, run:

```cmd
set "FREELLMAPI_API_KEY=PASTE_YOUR_COMPLETE_KEY_HERE"
```

Replace the placeholder with the complete key copied from your dashboard.

**Do not use the masked key.**

### A. Preview the configuration

Run the dry-run command first:

```cmd
npx freellmapi setup-claude --url http://localhost:3001 --dry-run
```

This previews the configuration changes without applying them.

If it succeeds, continue.

### B. Configure Claude Code

Run:

```cmd
npx freellmapi setup-claude --url http://localhost:3001
```

The CLI configures Claude Code to communicate with your local gateway.

According to the project's CLI workflow, the command merges its configuration changes and creates a timestamped backup before modifying an existing configuration file.

### C. Launch Claude Code

Use the recommended launcher:

```cmd
npx freellmapi launch
```

The launcher is designed to inject gateway credentials into the Claude Code process for that run.

You can now try using Claude Code through FreeLLMAPI.

## 8️⃣ Step 8 — Test Your Setup

Try this simple prompt inside Claude Code:

```text
Create a simple HTML page with:
- A heading
- A paragraph
- A button
- A clean and responsive design

Keep the code beginner-friendly.
```

You can also ask Claude Code to:

- Explain an existing project.
- Read and summarize a source file.
- Fix a small bug.
- Create a basic React component.
- Generate a simple website.

### Verify the requests

Open the FreeLLMAPI dashboard and check whether:

- Requests are reaching your local gateway.
- A provider/model is handling the requests.
- The provider is healthy.
- Responses are being returned successfully.

If the request fails, see the troubleshooting section below.

## 🔗 Useful Local URLs

| Service | URL |
|---|---|
| FreeLLMAPI API Server | [localhost:3001](http://localhost:3001) |
| Development Dashboard | [localhost:5173](http://localhost:5173) |
| OpenAI-Compatible Endpoint | `http://localhost:3001/v1` |
| Claude Code Gateway Base URL | `http://localhost:3001` |

> **Important:** Claude Code uses the Anthropic Messages API. Use the gateway root URL (`http://localhost:3001`) for this setup, not the OpenAI-compatible `/v1` endpoint.

## 🛠️ Troubleshooting

### 1. Invalid API Key

**Possible error:**

```text
Invalid API key
```

**Fix:**

1. Open the FreeLLMAPI dashboard.
2. Navigate to Keys.
3. Copy the complete Unified API Key.
4. Set it again:

```cmd
set "FREELLMAPI_API_KEY=YOUR_COMPLETE_KEY"
```

5. Retry the setup.

Do not use the masked dashboard preview.

### 2. Unicode Bullet / ByteString Error

**Possible error:**

```text
Cannot convert argument to a ByteString
```

This can happen when the copied value contains Unicode bullet characters (`•`) from the masked preview.

**Fix:** Copy the actual key using the dashboard's Copy button and set the variable again.

### 3. Gateway Not Reachable

**Possible error:**

```text
Could not reach the FreeLLMAPI gateway
```

**Check:**

1. Is the FreeLLMAPI development server still running?
2. Is the API server using port `3001`?
3. Can you open `http://localhost:3001`?
4. Are another application or firewall rules interfering with the connection?

Then retry the CLI command.

### 4. Claude Code Still Shows Anthropic Billing Errors

Claude Code may be using an existing Anthropic login or credentials instead of the local gateway.

**Try:**

```cmd
npx freellmapi launch
```

Check your existing Claude Code authentication and environment configuration if the problem continues. Avoid sharing authentication files or credentials while troubleshooting.

### 5. Provider Is Not Responding

A provider may temporarily fail because of:

- Rate limits.
- Provider downtime.
- Network or DNS errors.
- Temporary model unavailability.
- Changed provider access requirements.

**Fix:** Check provider health in the dashboard and try another available provider/model.

## ⚡ Quick Command Reference

For users who have already installed the requirements:

```cmd
:: Clone the official repository
git clone https://github.com/tashfeenahmed/freellmapi.git

:: Enter the project directory
cd freellmapi

:: Install dependencies
npm install

:: Start FreeLLMAPI
npm run dev

:: Set your complete Unified API Key
set "FREELLMAPI_API_KEY=YOUR_COMPLETE_KEY"

:: Preview Claude Code configuration
npx freellmapi setup-claude --url http://localhost:3001 --dry-run

:: Configure Claude Code
npx freellmapi setup-claude --url http://localhost:3001

:: Launch Claude Code through FreeLLMAPI
npx freellmapi launch

:: View available CLI commands
npx freellmapi --help
```

**Windows CMD reminder:** The `set` command only sets an environment variable for the current CMD session. If you open another CMD window, set the key again.

## 🔐 Security Best Practices

- Never publish your Unified API Key.
- Never commit API keys, passwords, or `.env` secrets to GitHub.
- Keep the local gateway private unless you understand the security implications of exposing it to a network.
- Do not put your real API key in screenshots or tutorials.
- Follow each provider's terms of service.
- Remember that free services may have usage limits or availability changes.

## 📚 Official Resources

Use the original project documentation for the latest commands and implementation details.

| Resource | Link |
|---|---|
| FreeLLMAPI Repository | [GitHub](https://github.com/tashfeenahmed/freellmapi) |
| FreeLLMAPI CLI Guide | [CLI README](https://github.com/tashfeenahmed/freellmapi/blob/main/cli/README.md) |
| Coding Agents Guide | [Agent Clients](https://github.com/tashfeenahmed/freellmapi/blob/main/docs/en/clients/01-agent-clients.md) |
| Installation Guide | [Installation](https://github.com/tashfeenahmed/freellmapi/blob/main/docs/en/install/01-install.md) |
| Claude Code Documentation | [Official Docs](https://code.claude.com/docs/en/overview) |

## 🙌 Support the Projects

If this guide helped you:

- ⭐ Star the original [FreeLLMAPI repository](https://github.com/tashfeenahmed/freellmapi).
- Share the guide with other developers.
- Subscribe to the YouTube channel for more practical AI coding tutorials.

---

<p align="center">
  <strong>Built for developers who want to experiment, learn, and build with AI.</strong>
  <br/>
  Happy Coding! 💻
</p>

<p align="center">
  <sub>This guide documents a Windows source-code installation using the development server. Commands, dashboard behavior, and provider availability may change as the project evolves. Always check the official documentation.</sub>
</p>
