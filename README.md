# Octopost

Octopost is the posting layer for your agents. Connect your X, Bluesky, Mastodon, LinkedIn, Threads or Instagram account once, then Claude Code, Cursor, Codex, ChatGPT or your own scripts post through one MCP tool call or REST request. It splits native X threads, handles every character limit, schedules posts, drips them out from a queue, and holds any post a person should check in an approval queue with one-tap approve links. Plans from $29/month with a 7-day trial for $1.

- Website: https://octopost.ink
- MCP server: `https://octopost.ink/mcp` (OAuth 2.1 (sign in, no key to paste) or Authorization: Bearer op_ API key)
- Docs: https://octopost.ink/docs
- Official MCP Registry: `ink.octopost/octopost`
- Pricing: Basic $29/month (3 social accounts, 500 X posts a month), Premium $79/month (10 accounts, 1,500 X posts), Business $199/month (unlimited accounts, 4,000 X posts). Yearly is two months free. Every plan starts with a 7-day trial for $1, card required. No free plan. https://octopost.ink/pricing

## Install

| Agent | How |
|---|---|
| Claude | Add a custom connector with `https://octopost.ink/mcp` |
| Claude Code | `claude mcp add --transport http octopost https://octopost.ink/mcp` |
| Codex | `codex mcp add octopost --url https://octopost.ink/mcp` |
| Gemini CLI | `gemini mcp add --transport http octopost https://octopost.ink/mcp` |
| Cursor and others | Add a remote MCP server with URL `https://octopost.ink/mcp` |

## Tools

- `list_accounts`
- `create_post`
- `schedule_post`
- `queue_post`
- `preview_post`
- `split_thread`
- `get_post`
- `list_posts`
- `update_post`
- `delete_post`
- `approve_queued_post`
- `reject_queued_post`
- `get_queue_status`
- `get_analytics`
- `get_guide`
- `create_upload`

## What it does

- MCP server (OAuth 2.1 or API key), REST API, webhooks and CLI
- X, Bluesky, Mastodon, LinkedIn (personal profiles), Threads, Instagram and YouTube
- Native X threads, character limits handled, per-network variants
- Schedule, interval queue, evergreen posts and RSS-to-post
- Human approval queue with one-tap email links; agents cannot approve their own posts
- Per-key caps, blocked terms and duplicate detection
- Media uploads with alt text
- Post analytics

Made by Great Work LLC. Support: hello@greatwork.company
