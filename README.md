# Minecraft AI chat bot

A small Minecraft **Java Edition** bot that listens for `!ai ...` in chat, asks an OpenAI-compatible AI API to interpret the request, and performs one safe, allowlisted action.

## What it can do

- Reply in chat
- Follow a visible/online player or come near the player who issued the command
- Walk to coordinates within 64 blocks
- Stop moving, jump once, and report its position/health

It cannot build, mine, attack, use items, or perform arbitrary actions. Pathfinding is configured not to dig, parkour, or sprint. Keep the bot on a server where you have permission to connect it.

## Setup

Requires Node.js 20+ and a Minecraft Java server. Copy `.env.example` to `.env` and set the server and AI API values. The bot reads environment variables directly; load `.env` with your preferred environment manager, or export the variables in your shell.

```sh
npm install
cp .env.example .env
# Edit .env, then load its values into your environment.
npm start
```

For example, with `dotenv-cli` installed separately, run `npx dotenv -e .env -- npm start`. Do not commit `.env` or share your AI API key.

`MC_AUTH=microsoft` enables Mineflayer Microsoft authentication. Leave `MC_AUTH` unset for servers configured for offline-mode access. Use `MC_VERSION` only if you need to pin a Minecraft version.

## Chat examples

```text
!ai follow Steve
!ai come here
!ai go to 10 64 -20
!ai stop
!ai jump
!ai what is your status?
```

If `BOT_OWNER` is set, only that exact in-game username (case-insensitive) may issue commands. Otherwise, any player can use the prefix. Commands have a short per-player cooldown and are processed one at a time.

## AI API configuration

`AI_BASE_URL` is the API base URL (default `https://api.openai.com/v1`); the bot calls its `/chat/completions` endpoint using function/tool calling. `AI_MODEL` selects the model. The configured service must support OpenAI-compatible Chat Completions tool calls.

## Troubleshooting

- Confirm the server is reachable and the bot account is allowed to join.
- Check that `AI_API_KEY`, `AI_BASE_URL`, and `AI_MODEL` are valid for your AI provider.
- Review the console for connection or API errors. API keys must remain private.
