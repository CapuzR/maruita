# maruita

Source of truth for **Maruita** — Maru's personal agent, built on [Openclaw](https://openclaw.ai). Separate gateway process and Telegram bot from Cap, but shares the same stack (same Cloudflare Workers, same shared `CAP_AUTH_TOKEN`, same YNAB budget `MR`).

## What's in here

| Path | What |
|---|---|
| `skills/maruita-capture/SKILL.md` | Maruita's single skill. Captures Maru's Telegram messages (Telegram id `8755649339` only) about expenses and writes them directly to YNAB → `M - Mercantil` account. |
| `config/openclaw.template.json` | Sanitized Openclaw gateway config for Maruita's `--profile maruita` instance. Placeholder for the bot token and internal gateway auth token. |
| `systemd/openclaw-gateway-maruita.service` | systemd unit. Runs Openclaw on port `18790` with `--profile maruita` (isolated state under `~/.openclaw-maruita/`). |

## What's NOT in here (and why)

- **Telegram bot token, gateway auth token** — live in the deployed `~/.openclaw-maruita/openclaw.json` (chmod 600).
- **`CAP_AUTH_TOKEN`** — shared secret with Cap; lives in systemd drop-in at `/etc/systemd/system/openclaw-gateway-maruita.service.d/cap-auth.conf`.
- **OpenAI Codex OAuth credentials** — same account as Cap (`capuzr@gmail.com`). Copied from Cap's `~/.openclaw/agents/main/agent/auth-profiles.json` to `~/.openclaw-maruita/agents/main/agent/auth-profiles.json` on the target machine.
- **Session history, logs, runtime state** — local only.
- **The six Cloudflare Workers** — shared with Cap, separate source of truth under `C:\personal\workers\`.

## Deploy from scratch

Assumes Cap is already deployed on the same machine (Maruita reuses Cap's CAP_AUTH_TOKEN + OAuth credentials).

```bash
# 1. Clone
git clone https://github.com/CapuzR/maruita.git ~/maruita

# 2. Seed Maruita's isolated Openclaw profile
mkdir -p ~/.openclaw-maruita/workspace/skills
cp -r ~/maruita/skills/maruita-capture ~/.openclaw-maruita/workspace/skills/
cp ~/maruita/config/openclaw.template.json ~/.openclaw-maruita/openclaw.json
nano ~/.openclaw-maruita/openclaw.json   # fill: YOUR_MARUITA_BOT_TOKEN, YOUR_GATEWAY_TOKEN
chmod 600 ~/.openclaw-maruita/openclaw.json

# 3. Share Cap's OpenAI Codex OAuth (same account)
mkdir -p ~/.openclaw-maruita/agents/main/agent
cp ~/.openclaw/agents/main/agent/auth-profiles.json ~/.openclaw-maruita/agents/main/agent/
cp ~/.openclaw/agents/main/agent/auth-state.json ~/.openclaw-maruita/agents/main/agent/
cp ~/.openclaw/agents/main/agent/models.json ~/.openclaw-maruita/agents/main/agent/
chmod 600 ~/.openclaw-maruita/agents/main/agent/*.json

# 4. Systemd unit + drop-in (same CAP_AUTH_TOKEN as Cap)
sudo cp ~/maruita/systemd/openclaw-gateway-maruita.service /etc/systemd/system/
sudo mkdir -p /etc/systemd/system/openclaw-gateway-maruita.service.d

# Reuse Cap's token (already in Cap's drop-in):
CAP_TOKEN=$(sudo grep -oP 'CAP_AUTH_TOKEN=\K[^"]+' \
  /etc/systemd/system/openclaw-gateway.service.d/cap-auth.conf | tr -d '"')
sudo tee /etc/systemd/system/openclaw-gateway-maruita.service.d/cap-auth.conf > /dev/null <<EOF
[Service]
Environment="CAP_AUTH_TOKEN=${CAP_TOKEN}"
EOF
sudo chmod 600 /etc/systemd/system/openclaw-gateway-maruita.service.d/cap-auth.conf

sudo systemctl daemon-reload
sudo systemctl enable --now openclaw-gateway-maruita.service
```

Maru's Telegram (user id `8755649339`) then talks to `@maruita_bot` and Maruita responds.

## Updating the skill

1. Edit `skills/maruita-capture/SKILL.md`.
2. Commit + push.
3. On the deployed machine: `cd ~/maruita && git pull`, re-copy the file into the workspace.
4. Maruita picks it up on the next turn (no restart needed for skill body changes; for front-matter `description` changes, a `/reset` in her Telegram speeds re-discovery).

## Privacy model — important

Maruita **shares**: the Cloudflare Workers + the YNAB budget `MR` + the OpenAI Codex account. These are "shared household" resources.

Maruita **does NOT share**: session context, conversation history, Openclaw state, Telegram bot. Her gateway process is separate from Cap's, her workspace (`~/.openclaw-maruita/`) is isolated.

The boundary is enforced at the skill level:
- `maruita-capture` only accepts messages from Maru's Telegram id.
- It reads/writes rows attributed to `Maru` only.
- It never queries Cap · Expenses for Ricardo-attributed rows.

If Maru later wants a Notion workspace of her own for private notes (gifts, health, etc.), that goes in a separate Notion integration scoped only to her — not through Cap Tools.

## Related

- [CapuzR/cap-assistant](https://github.com/CapuzR/cap-assistant) — Ricardo's agent, same stack, separate gateway + bot.
