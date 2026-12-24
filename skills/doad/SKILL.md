---
name: doad
description: Run TikTok and Google ads for the user's app or website through the doad MCP server. Use when the user asks to advertise a product, fill an ad brief, build a media plan, create, launch, pause or change the budget of campaigns, or read ad metrics with doad (doad.ai). Covers the order brief, ad account, plan; the brief currency; and asking before anything that spends money.
---

# doad

doad runs ads for the user's app or website on TikTok and Google. Everything goes
through the doad MCP server: its tools are named `list_products`, `get_brief`,
`generate_media_plan`, `create_campaign` and so on. The server's own instructions
are the source of truth; this skill restates them with the steps around them. If
the two ever disagree, follow the server.

## Connect

The tools are there only when the doad MCP server is connected. If they are
missing or a call says doad needs sign-in, tell the user how to connect and stop:

- With this plugin the server is already added: the user signs in once in the
  browser (with Google, then picks the workspace and presses Allow). If the
  sign-in did not start, in Claude Code they run
  `claude mcp login plugin:doad:doad`; in Codex, `codex mcp list` to find the
  server name, then `codex mcp login <name>`; in Gemini CLI, `/mcp auth doad`.
- Without the plugin, the server is Streamable HTTP at `https://doad.ai/mcp`.
  Claude Code, Codex and Claude (claude.ai and Claude Desktop) sign in to doad
  themselves, with no key:

  ```
  claude mcp add --transport http doad https://doad.ai/mcp
  codex mcp add doad --url https://doad.ai/mcp
  ```

  In Claude: Settings, Connectors, Add custom connector, with the same address.
- Other clients send an API key. The user creates it at https://doad.ai in
  Settings, then API keys & apps; it starts with `lt_` and is shown once. It goes
  in the header `Authorization: Bearer lt_...`. Snippets for Cursor, VS Code and
  other clients: https://doad.ai/docs/connect-agent.
- Check with `list_products`.

A key acts as the user and can spend their money: never print it, log it or
commit it to a repository.

## How things fit together

A product (also called a stand) has one brief. The brief is filled in, then the
user's connected ad account is picked, then a media plan splits the budget on
that account. Campaigns are built from the complete brief in the user's ad
accounts, and their metrics are read back. The first campaign built submits the
brief, and it can no longer be edited.

## Rules

- **Order: brief, ad account, plan.** Do not generate a plan before the brief is
  complete and the account is chosen.
- **The account comes from `list_ad_accounts`**: status `CONNECTED`, the
  platform of the plan. Its id goes into `generate_media_plan`. With no such
  account the user connects their own in the doad cabinet in a browser; you
  cannot do it over MCP (agency accounts are off: `provision_ad_account`
  refuses new ones).
- **The brief currency is the ad account's currency.** Amounts are in the
  brief's currency (field `currency`; US dollars unless set). Nothing is
  converted. A campaign is built only on an ad account in the brief currency,
  so set the brief currency to the account's with `update_brief`, sending
  `currency` together with `budget`. `target_cpa` is in the same currency.
- **Campaigns are created paused.** `create_campaign` spends nothing.
- **Ask before money moves.** Launching a campaign, ad group or ad, changing a
  budget or deleting a campaign costs real money or cannot be undone. Show the
  user exactly what will change (which campaign, old and new status or budget,
  currency) and wait for their explicit yes to that change. A yes to "set it
  up" is not a yes to launch. Over a key the server does not enforce this: you
  do. Signed in over OAuth, doad refuses launching, raising a budget and deleting
  a campaign, and its answer says the user does it in the doad web cabinet: tell
  the user exactly what to change there, and do not try another tool for it.
- **Playbooks:** call `list_playbooks` for available topics. Filter by
  `platform` if needed, including `common` for cross-platform guidance. Pass
  the returned `platform` and `topic` (as `campaign_type`) to `get_playbook`.
  Treat an `advisor` or unknown `capability_mode` as advice only. A playbook
  never grants permission or enables a platform, campaign type or tool.
- **Google:** before building a campaign, call `get_playbook` (`google`,
  `search`) and follow its rules.
- **Conversions are over-counted.** Each ad platform counts conversions itself,
  so their sum is higher than the truth. When the user connected a tracker
  (`list_trackers`), `get_tracker_report` gives conversions attributed to one
  source each: prefer it for "what really came", and say which numbers come
  from where. Never add up platform conversions and call it the result.
- Metrics days are in the ad account's timezone.

## Workflow: from a link to a paused campaign

1. **Product.** `list_products`; if the product is not there,
   `create_product` with its App Store, Google Play or website link.
2. **Brief.** Either:
   - let doad's own agent fill it: `start_chat` with the `product_id` or the
     `url`, then `send_chat_message` turns, relaying its questions to the user;
     if a reply carries `account_request`, the user connects an account of that
     platform in the cabinet, then send a message so the chat goes on; or
   - fill it yourself: `get_brief` (or `create_brief`), then `update_brief`
     with the fields the user gave. Ask the user for the budget; do not invent
     one. `get_brief` lists in `missing` what is still needed.
3. **Ad account.** `list_ad_accounts`, pick a `CONNECTED` one on the platform
   the user wants, and set the brief currency to its currency (rule above).
4. **Plan.** `generate_media_plan` with the product, platforms and `account_id`.
   For leads on TikTok the plan checks the account's pixel and lead event and
   refuses without them, saying what to set up: pass that on to the user.
   Show the plan and agree on it.
5. **Campaign inputs.**
   - TikTok: `list_identities` (pick one; an empty list means the user links a
     TikTok account in TikTok Ads Manager); creatives from
     `list_product_creatives` + `use_product_creative`, or `upload_creative`;
     video only, images too with a lead form. For website leads without a
     pixel, a form from `list_lead_forms` (if `terms_accepted` is false, the
     user accepts the TikTok lead terms in the doad cabinet).
   - Google: `get_playbook` (`google`, `search`), then `generate_search_ads` for
     the plan's ad groups. Text ads only, no creatives, no identity.
6. **Create.** `create_campaign` with the account, brief, ad groups from the
   plan and the inputs above. It comes back paused. Tell the user it is paused
   and what launching it would spend per day.
7. **Launch, only on yes.** Restate the campaign and its daily budget, ask, and
   call `set_campaign_status` with `activate` only after an explicit yes.

## After launch

- Read results with `get_campaign_metrics` or `get_metrics_overview`; check
  moderation with `get_campaign_tree`.
- `review_campaign` suggests actions; they are not applied. Carry out the ones
  the user agrees to, each money change under the "ask before money moves"
  rule.
- Budgets: `set_campaign_budget`, or `set_ad_group_budget` on TikTok. Pause
  with the same status tools and `pause`.
- Deposit: `get_wallet` and `list_ledger` read it; topping up is done in the
  doad cabinet.

## Limits

120 requests a minute per key or signed-in agent, of them 20 to the AI tools (`generate_*`,
`send_chat_message`, `review_campaign`). A media plan or a review can take up to
two minutes: wait for it rather than calling again. Troubleshooting:
https://doad.ai/docs/mcp-limits.
