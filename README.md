# doad plugin

Run TikTok and Google ads for your app or website without leaving your coding agent. The plugin connects your agent to [doad](https://doad.ai): it fills the ad brief from your product, builds a media plan on your own ad account, creates campaigns paused and reads their metrics back. Your agent can also add tracking to your code, because it sees the repository.

## Install

Claude Code:

```
claude plugin marketplace add vibexsoft/doad-plugin
claude plugin install doad@doad
```

Codex: install doad from the plugin directory once it is listed there. Until then, add the server itself; Codex signs in the same way:

```
codex mcp add doad --url https://doad.ai/mcp
```

Antigravity:

```
agy plugin install https://github.com/vibexsoft/doad-plugin
```

Grok Build and Cursor: install doad from the plugin marketplace once it is listed there.

Gemini CLI:

```
gemini extensions install https://github.com/vibexsoft/doad-plugin
```

then run `/mcp auth doad` in Gemini CLI to sign in.

## Sign in

The first time your agent calls doad, it opens doad.ai in your browser:

1. Sign in with Google, if you are not signed in to doad yet.
2. Check the request. The page shows which app is asking and, in larger type, the address it returns you to. Claude, Claude Code and Codex carry a "verified" mark; any other app gets an "unverified app" warning: allow it only if you started the connection yourself.
3. Pick the workspace the agent will work in and press Allow.

The agent then works in that workspace with the rights of an API key, except the money actions below and managing API keys and connected apps. You stay signed in while you use the agent: access renews itself, and after 30 days without use doad asks you to sign in again.

If the agent says doad needs sign-in, run `claude mcp login plugin:doad:doad` in Claude Code; in Codex, find the server name with `codex mcp list` and run `codex mcp login <name>`; in Gemini CLI, run `/mcp auth doad`.

To cut an agent off, open Settings → API keys & apps → Connected apps in doad and press Disconnect. Its calls are refused within a minute.

## What the plugin sends and where

- The plugin adds one MCP server, `https://doad.ai/mcp`. Every tool call your agent makes goes there with its arguments: product links, brief fields, campaign settings, budgets, and the reports it asks for.
- Sign-in goes through doad.ai with OAuth. The plugin stores no key or password in its files; your agent keeps the access token it gets after you allow access.
- The skill in `skills/doad/` is instructions for the agent and sends nothing by itself.

## Money

Campaigns are created paused and spend nothing. Pausing a campaign, an ad group or an ad and lowering a daily budget work from the agent. Launching, raising a budget and deleting a campaign are refused over this sign-in: do them in the web cabinet at doad.ai, where you see the exact change before it applies.

Deposits are topped up only in the web cabinet, never from the agent.

## Links

- Privacy: https://doad.ai/privacy
- Terms: https://doad.ai/terms
- Docs: https://doad.ai/docs/connect-agent
