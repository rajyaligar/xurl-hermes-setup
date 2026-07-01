# xurl Hermes Setup Skill

Set up X API access for Hermes Agent using the official [`xurl`](https://github.com/xdevplatform/xurl) CLI.

This repo contains a reusable Hermes Agent skill that walks an agent through installing `xurl`, configuring OAuth2, troubleshooting WSL/Windows/Termius issues, and verifying access safely — without exposing secrets.

Built from a real setup driven from an iPhone using voice notes + Termius + Hermes Agent.

## What this enables

Once set up, Hermes can help you:

- summarize X mentions
- search X for useful conversations
- find reply opportunities
- draft posts, replies, and threads
- bookmark useful research
- post only after approval
- run recurring X research/engagement digests

## Quick start

Give this repo or the skill file to Hermes Agent and say:

> Use this xurl Hermes setup skill to connect my X account safely. Install xurl if needed, check my environment, and walk me through OAuth without asking me to paste secrets into chat.

Skill file:

```text
skills/xurl-hermes-setup/SKILL.md
```

## Manual install into Hermes

Copy the skill folder into your Hermes skills directory:

```bash
mkdir -p ~/.hermes/skills/social-media
cp -R skills/xurl-hermes-setup ~/.hermes/skills/social-media/
```

Then start a new Hermes session and ask:

```text
Use the xurl-hermes-setup skill to set up xurl for me safely.
```

## Secret safety

Do **not** paste any of these into an AI chat:

- Client Secret
- Consumer Secret / API Secret
- Bearer Token
- Access Token
- Token Secret
- contents of `~/.xurl`

The skill is designed so the agent can guide setup while the human enters secrets directly in their own terminal.

## Hermes Tweet plugin path

After xurl is configured, use [Hermes Tweet](https://github.com/Xquik-dev/hermes-tweet) when the workflow should run as a packaged Hermes Agent plugin instead of a terminal setup skill. Hermes Tweet covers X/Twitter exploration, profile and timeline reads, and explicitly gated tweet or follow actions with its own environment checks.

## Why xurl?

`xurl` is the official X Developer Platform CLI. It supports shortcut commands like:

```bash
xurl whoami
xurl mentions -n 20
xurl search "AI agents" -n 10
xurl post "Hello world"
```

It also supports raw X API v2 calls:

```bash
xurl /2/users/me
xurl -X POST /2/tweets -d '{"text":"Hello world"}'
```

That makes it a great tool surface for terminal-capable AI agents.

## Files

```text
skills/xurl-hermes-setup/SKILL.md   # The actual Hermes skill
examples/prompts.md                 # Copy-paste prompts
```

## License

MIT
