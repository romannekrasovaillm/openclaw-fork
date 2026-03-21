---
title: "OpenClaw on Ubuntu with DeepSeek R1 (Direct API)"
summary: "Step-by-step guide to install OpenClaw on Ubuntu and configure DeepSeek proprietary API reasoning model"
---

# OpenClaw on Ubuntu with DeepSeek R1 (Direct API)

Complete installation guide for Ubuntu with the DeepSeek R1 reasoning model via the official DeepSeek API (`api.deepseek.com`).

## 1. Install Node.js 24

```bash
curl -fsSL https://deb.nodesource.com/setup_24.x | sudo -E bash -
sudo apt-get install -y nodejs
```

Verify:

```bash
node -v   # should print v24.x.x
npm -v
```

## 2. Install OpenClaw

```bash
npm i -g openclaw@latest
```

If you get `EACCES` permission errors:

```bash
mkdir -p "$HOME/.npm-global"
npm config set prefix "$HOME/.npm-global"
echo 'export PATH="$HOME/.npm-global/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc
npm i -g openclaw@latest
```

Verify:

```bash
openclaw --version
```

## 3. Get a DeepSeek API key

1. Go to [DeepSeek Platform](https://platform.deepseek.com/).
2. Sign up or log in.
3. Create an API key in the dashboard.
4. Copy the key (starts with `sk-`).

## 4. Run onboarding with DeepSeek API (custom provider)

DeepSeek API is OpenAI-compatible, so it connects as a **custom provider**.

Interactive mode:

```bash
openclaw onboard --auth-choice custom-api-key --install-daemon
```

When prompted, enter:
- **Base URL:** `https://api.deepseek.com/v1`
- **Model ID:** `deepseek-reasoner`
- **API key:** your DeepSeek API key

Non-interactive mode:

```bash
export DEEPSEEK_API_KEY="sk-YOUR_KEY_HERE"

openclaw onboard --non-interactive \
  --mode local \
  --auth-choice custom-api-key \
  --custom-base-url "https://api.deepseek.com/v1" \
  --custom-model-id "deepseek-reasoner" \
  --custom-api-key "$DEEPSEEK_API_KEY" \
  --custom-provider-id "deepseek" \
  --install-daemon
```

## 5. Manual configuration (alternative to step 4)

If you prefer to configure manually, edit `~/.openclaw/openclaw.json`:

```json5
{
  agents: {
    defaults: {
      model: { primary: "deepseek/deepseek-reasoner" },
    },
  },
  models: {
    providers: {
      deepseek: {
        baseUrl: "https://api.deepseek.com/v1",
        apiKey: "${DEEPSEEK_API_KEY}",
        api: "openai-completions",
        models: [
          {
            id: "deepseek-reasoner",
            name: "DeepSeek R1 (Reasoning)",
            contextWindow: 64000,
            maxTokens: 8192,
            input: ["text"],
          },
          {
            id: "deepseek-chat",
            name: "DeepSeek V3",
            contextWindow: 64000,
            maxTokens: 8192,
            input: ["text"],
          },
        ],
      },
    },
  },
}
```

Set the API key in the environment:

```bash
echo 'DEEPSEEK_API_KEY=sk-YOUR_KEY_HERE' >> ~/.openclaw/.env
```

## 6. Install the gateway daemon

If you didn't use `--install-daemon` in step 4:

```bash
openclaw gateway install
```

Or:

```bash
openclaw onboard --install-daemon
```

## 7. Verify the installation

```bash
# Check gateway status
openclaw channels status --probe

# Check the systemd service
systemctl --user status openclaw-gateway

# View logs
journalctl --user -u openclaw-gateway -f
```

## 8. Access the web UI

If running on a local machine, open `http://127.0.0.1:18789/`.

If running on a remote VPS, create an SSH tunnel from your laptop:

```bash
ssh -N -L 18789:127.0.0.1:18789 user@your-server
```

Then open `http://127.0.0.1:18789/` and paste your token.

## DeepSeek model IDs

| Model | ID | Description |
|-------|----|-------------|
| DeepSeek R1 | `deepseek-reasoner` | Reasoning model (chain-of-thought) |
| DeepSeek V3 | `deepseek-chat` | General chat model (faster, cheaper) |

## Alternative providers for DeepSeek R1

If you prefer not to use the DeepSeek API directly:

| Provider | Auth choice | Env variable | Model ID |
|----------|------------|--------------|----------|
| Hugging Face | `huggingface-api-key` | `HUGGINGFACE_HUB_TOKEN` | `huggingface/deepseek-ai/DeepSeek-R1` |
| Together AI | `together-api-key` | `TOGETHER_API_KEY` | `together/deepseek-r1` |
| Volcano Engine | `volcengine-api-key` | `VOLCANO_ENGINE_API_KEY` | `volcengine/deepseek-v3-2-251201` |
| Ollama (local) | `ollama` | - | `ollama/deepseek-r1:32b` |

## Troubleshooting

- **`openclaw: command not found`** - Add npm global bin to PATH (see step 2).
- **Gateway not starting** - Run `openclaw doctor` to diagnose issues.
- **Model errors** - Verify your DeepSeek API key is valid and has credits at [platform.deepseek.com](https://platform.deepseek.com/).
- **Service issues** - Run `systemctl --user restart openclaw-gateway` to restart.
- **Env not loaded by daemon** - Make sure `DEEPSEEK_API_KEY` is in `~/.openclaw/.env`, not just in your shell.
