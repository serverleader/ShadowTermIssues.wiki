# AI Command Helper Setup Guide

ShadowTerm includes an AI-powered command helper that can generate shell commands from natural language descriptions. This guide explains how to configure and use this feature.

## Table of Contents

- [Overview](#overview)
- [Privacy & Security](#privacy--security)
- [Supported AI Providers](#supported-ai-providers)
- [Setup Instructions](#setup-instructions)
  - [OpenAI](#openai)
  - [Anthropic (Claude)](#anthropic-claude)
  - [Google Gemini](#google-gemini)
  - [OpenRouter](#openrouter)
  - [Ollama (Local)](#ollama-local)
- [Using the AI Command Helper](#using-the-ai-command-helper)
- [AI Snippet Generation](#ai-snippet-generation)
- [Troubleshooting](#troubleshooting)

---

## Overview

The AI Command Helper allows you to describe what you want to do in plain English, and it will generate the appropriate shell command for you. For example:

- "List all files including hidden ones" → `ls -la`
- "Find all Python files modified in the last 24 hours" → `find . -name "*.py" -mtime -1`
- "Show disk usage sorted by size" → `du -sh * | sort -hr`

The AI also provides:
- Risk assessment (low/medium/high)
- Warnings about potentially dangerous commands
- Alternative command suggestions
- Explanation of why the command was chosen

---

## Privacy & Security

**Your privacy is our priority:**

- All data stays on your device and is only sent directly to your chosen AI provider when you use the feature
- No data is collected, stored, or shared by ShadowTerm
- API keys are encrypted and stored securely in your device's Keychain
- You control which AI provider to use

---

## Supported AI Providers

| Provider | Model | Cost | Best For |
|----------|-------|------|----------|
| **OpenAI** | GPT-4o Mini | ~$0.001/request | Best overall accuracy |
| **Anthropic** | Claude 3.5 Haiku | ~$0.001/request | Excellent reasoning |
| **Google Gemini** | Gemini 2.0 Flash | Free tier available | Budget-friendly |
| **OpenRouter** | Various models | Varies | Access to multiple models |
| **Ollama** | Local models | Free | Privacy-focused, offline use |

---

## Setup Instructions

### Accessing AI Settings

1. Open **ShadowTerm**
2. Go to **Settings** (gear icon)
3. Scroll to **AI Features** section
4. Tap **AI Command Helper**

---

### OpenAI

OpenAI's GPT-4o Mini offers excellent accuracy at a very low cost.

#### Getting Your API Key

1. Go to [platform.openai.com/api-keys](https://platform.openai.com/api-keys)
2. Sign in or create an account
3. Click **"Create new secret key"**
4. Give it a name (e.g., "ShadowTerm")
5. Copy the key (starts with `sk-...`)

#### Configuring in ShadowTerm

1. In AI Command Helper settings, select **OpenAI** as the provider
2. Paste your API key in the text field
3. Tap **Save API Key**
4. Tap **Test Connection** to verify it works

> **Note:** OpenAI requires adding payment information to your account. Typical usage costs less than $1/month.

---

### Anthropic (Claude)

Anthropic's Claude 3.5 Haiku provides excellent reasoning capabilities.

#### Getting Your API Key

1. Go to [console.anthropic.com/settings/keys](https://console.anthropic.com/settings/keys)
2. Sign in or create an account
3. Click **"Create Key"**
4. Give it a name (e.g., "ShadowTerm")
5. Copy the key (starts with `sk-ant-...`)

#### Configuring in ShadowTerm

1. In AI Command Helper settings, select **Anthropic** as the provider
2. Paste your API key in the text field
3. Tap **Save API Key**
4. Tap **Test Connection** to verify it works

> **Note:** Anthropic requires adding payment information. New accounts get free credits to start.

---

### Google Gemini

Google Gemini offers a generous free tier, making it great for trying out the feature.

#### Getting Your API Key

1. Go to [aistudio.google.com/app/apikey](https://aistudio.google.com/app/apikey)
2. Sign in with your Google account
3. Click **"Create API Key"**
4. Select or create a Google Cloud project
5. Copy the key (starts with `AIza...`)

#### Configuring in ShadowTerm

1. In AI Command Helper settings, select **Gemini** as the provider
2. Paste your API key in the text field
3. Tap **Save API Key**
4. Tap **Test Connection** to verify it works

> **Tip:** Gemini's free tier is perfect for light usage. No payment required.

---

### OpenRouter

OpenRouter provides access to multiple AI models through a single API, including some free models.

#### Getting Your API Key

1. Go to [openrouter.ai/keys](https://openrouter.ai/keys)
2. Sign in or create an account
3. Click **"Create Key"**
4. Copy the key (starts with `sk-or-...`)

#### Configuring in ShadowTerm

1. In AI Command Helper settings, select **OpenRouter** as the provider
2. Paste your API key in the text field
3. Tap **Save API Key**
4. Select a model from the **Model** picker:
   - `meta-llama/llama-3.1-8b-instruct:free` - Free
   - `google/gemma-2-9b-it:free` - Free
   - `mistralai/mistral-7b-instruct:free` - Free
   - `anthropic/claude-3.5-haiku` - Paid
   - `openai/gpt-4o-mini` - Paid
5. Tap **Test Connection** to verify it works

> **Tip:** Models with `:free` suffix don't require payment.

---

### Ollama (Local)

Ollama runs AI models locally on your computer or server. No API key required, completely private.

#### Prerequisites

1. Install Ollama on your Mac/Linux server: [ollama.ai](https://ollama.ai)
2. Pull a model:
   ```bash
   ollama pull llama3.2
   ```
3. Make sure Ollama is running:
   ```bash
   ollama serve
   ```

#### For Network Access (iPhone/iPad to Mac)

If you want to use Ollama from your iPhone/iPad connecting to a Mac on your local network:

1. Find your Mac's local IP address:
   ```bash
   ipconfig getifaddr en0
   ```
2. Start Ollama with network binding:
   ```bash
   OLLAMA_HOST=0.0.0.0:11434 ollama serve
   ```

#### Configuring in ShadowTerm

1. In AI Command Helper settings, select **Ollama** as the provider
2. Enter the server URL:
   - Local (same device): `http://localhost:11434`
   - Network (to Mac): `http://192.168.x.x:11434` (use your Mac's IP)
3. Tap **Refresh Models** to load available models
4. Select a model from the dropdown
5. Tap **Test Connection** to verify it works

> **Note:** Ollama is completely free and keeps all data on your local network.

---

## Using the AI Command Helper

Once configured, here's how to use the AI Command Helper:

### Method 1: Voice Input Bar

1. Open a terminal session
2. Enable the **Voice Input Bar** (tap the mic icon in the keyboard toolbar or in the extra keys)
3. Toggle to **AI** mode using the switch on the input bar
4. Type or dictate what you want to do (e.g., "show running docker containers")
5. Review the suggested command, risk level, and warnings
6. Choose an action:
   - **Copy** - Copy command to clipboard
   - **Insert** - Insert command into terminal (doesn't execute)
   - **Run** - Execute the command immediately

### Safety Features

The AI Command Helper includes built-in safety measures:

- **Risk Assessment**: Commands are rated as low, medium, or high risk
- **Warnings**: Potentially dangerous operations are flagged
- **Confirmation**: High-risk commands require explicit confirmation
- **Blocked Commands**: Extremely dangerous patterns (like `rm -rf /`) are blocked entirely

---

## AI Snippet Generation

You can also use AI to generate reusable command snippets:

1. Go to **Snippets** in the app
2. Tap **+** to create a new snippet
3. Tap **Generate with AI**
4. Describe what you want the snippet to do
5. Review and edit the generated code
6. Save the snippet for future use

---

## Troubleshooting

### "No API key configured"

Make sure you've saved your API key in Settings → AI Command Helper.

### "Invalid API key"

1. Verify the key is correct (check for extra spaces)
2. Make sure your account has billing enabled (OpenAI, Anthropic)
3. Check if the key has expired or been revoked

### "Cannot connect to Ollama"

1. Make sure Ollama is running (`ollama serve`)
2. Check the URL is correct
3. For network access, ensure:
   - Ollama is bound to `0.0.0.0` not `localhost`
   - Your device is on the same network
   - No firewall blocking port 11434

### "No models found in Ollama"

Pull a model first:
```bash
ollama pull llama3.2
```

### "Rate limited"

Wait a moment and try again. Consider upgrading your API plan if this happens frequently.

### Test Connection Fails

1. Check your internet connection
2. Verify the API key is correct
3. Ensure your account is in good standing with the provider

---

## Cost Estimates

| Usage Level | OpenAI/Anthropic | Gemini | OpenRouter (Free) | Ollama |
|-------------|------------------|--------|-------------------|--------|
| Light (10 requests/day) | ~$0.30/month | Free | Free | Free |
| Medium (50 requests/day) | ~$1.50/month | Free | Free | Free |
| Heavy (200 requests/day) | ~$6/month | May hit limits | May hit limits | Free |

---

## Questions or Issues?

If you have questions or encounter issues, please [open an issue on GitHub](https://github.com/serverleader/shadowterm/issues).
