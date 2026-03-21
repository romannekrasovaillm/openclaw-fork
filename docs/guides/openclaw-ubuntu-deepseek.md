---
title: "OpenClaw on Ubuntu with DeepSeek R1"
summary: "Step-by-step guide to install OpenClaw on Ubuntu and configure DeepSeek API reasoning model"
---

# OpenClaw on Ubuntu with DeepSeek R1 (Reasoning)

Complete installation guide for Ubuntu with the DeepSeek R1 reasoning model via Hugging Face Inference.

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

## 3. Get a Hugging Face token

1. Go to [Hugging Face Settings - Tokens](https://huggingface.co/settings/tokens/new?ownUserPermissions=inference.serverless.write&tokenType=fineGrained).
2. Create a fine-grained token with the **Make calls to Inference Providers** permission.
3. Copy the token (starts with `hf_`).

## 4. Run onboarding with Hugging Face

Interactive mode:

```bash
openclaw onboard --auth-choice huggingface-api-key --install-daemon
```

Enter your HF token when prompted. In the model dropdown, select **DeepSeek R1** (`deepseek-ai/DeepSeek-R1`).

Non-interactive mode:

```bash
openclaw onboard --non-interactive \
  --mode local \
  --auth-choice huggingface-api-key \
  --huggingface-api-key "hf_YOUR_TOKEN_HERE" \
  --install-daemon
```

This sets `huggingface/deepseek-ai/DeepSeek-R1` as the default reasoning model.

## 5. Configure DeepSeek R1 as default model (optional)

If you skipped model selection during onboarding, edit `~/.openclaw/openclaw.json`:

```json5
{
  agents: {
    defaults: {
      model: { primary: "huggingface/deepseek-ai/DeepSeek-R1" },
    },
  },
}
```

Or set the token as an environment variable:

```bash
echo 'HUGGINGFACE_HUB_TOKEN=hf_YOUR_TOKEN_HERE' >> ~/.openclaw/.env
```

## 6. Verify the installation

```bash
# Check gateway status
openclaw channels status --probe

# Check the systemd service
systemctl --user status openclaw-gateway

# View logs
journalctl --user -u openclaw-gateway -f
```

## 7. Access the web UI

If running on a local machine, open `http://127.0.0.1:18789/`.

If running on a remote VPS, create an SSH tunnel from your laptop:

```bash
ssh -N -L 18789:127.0.0.1:18789 user@your-server
```

Then open `http://127.0.0.1:18789/` and paste your token.

## Alternative DeepSeek providers

Instead of Hugging Face, you can use DeepSeek R1 through other providers:

| Provider | Auth choice | Env variable | Model ID |
|----------|------------|--------------|----------|
| Together AI | `together-api-key` | `TOGETHER_API_KEY` | `together/deepseek-r1` |
| Volcano Engine | `volcengine-api-key` | `VOLCANO_ENGINE_API_KEY` | `volcengine/deepseek-v3-2-251201` |
| Ollama (local) | `ollama` | - | `ollama/deepseek-r1:32b` |

## Troubleshooting

- **`openclaw: command not found`** - Add npm global bin to PATH (see step 2).
- **Gateway not starting** - Run `openclaw doctor` to diagnose issues.
- **Model errors** - Verify your HF token has the Inference Providers permission.
- **Service issues** - Run `systemctl --user restart openclaw-gateway` to restart.
