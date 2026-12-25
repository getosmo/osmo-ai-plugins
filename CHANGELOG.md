# Changelog

## 1.8.2

- New OsmO logo. The sample card pictures are new screenshots that show it. No tool, price or behaviour changed.
- Cursor, Claude, Codex, Antigravity and Gemini manifests read 1.8.2; `grok/osmo/` is 1.4.2.

## 1.8.1

- One price: every connected call uses 3 credits, to a business or a personal number. Before, a personal number used 6 on signed-in web credits. A call that does not connect is still free, and the limit of 5 different non-business numbers in 24 hours is unchanged.

## 1.8.0

- Continue without an account: on the OsmO connect page a new user can pick "Continue without an account" and place a call to a listed business or customer-care number that OsmO just found for them, in the US, UK, Canada, Australia or India. They give a name, confirm the preview, and can place at most two calls a day. Signing in with a phone number is still needed for a personal number, more calls, several numbers at once, scheduled calls, Keep going, the receptionist and call history.
- Cursor, Claude, Codex, Antigravity and Gemini manifests now read 1.8.0 with that guest-versus-signed-in wording. `grok/osmo/` is 1.4.0 and `server.json` (Official MCP Registry entry `app.getosmo/phone-calls`) is 1.6.0.
- Matches ChatGPT listing 1.9.0 (OsmO Phone Calls), which OpenAI approved on 3 Dec 2026.

## 1.7.2

- Free and web plugin users can call any valid number. A listed business or toll-free number uses 3 credits when it connects; any other number uses 6. A call that does not connect is free. Up to 5 different non-business numbers in 24 hours.
- New clients dial as soon as the user asks, and Keep going is on unless `keepGoing` is false. ChatGPT's approved listing still asks for a confirmation until that store listing is resubmitted.
- Cursor, Claude, Codex and Antigravity plugin manifests now read 1.7.2, with the same any-number, immediate-dial and Keep going wording as the Gemini extension. The Claude marketplace card uses that wording too.

## 1.7.1

- The repo now lives in the official **getosmo** GitHub organization (`github.com/getosmo/osmo-ai-plugins`); the old `Mountainheads-Private-limited/osmo-ai-plugins` address redirects. Every manifest's `repository` points at the new address.
- `grok/osmo/` is the Grok Build plugin (MCP server + skill), referenced by the xAI plugin marketplace by URL and pinned commit.

## 1.7.0

- `osmo-ai-receptionist` now connects to OsmO's dedicated receptionist server, `https://api.getosmo.app/mcp/receptionist` (server name `osmo-receptionist`, so it can sit next to `osmo` in the same client). It adds `missed_calls`, `call_back` (call back someone who called you in the last 30 days, preview first) and `screen_caller` (block or always put through a caller from one of their calls).

## 1.6.1

- Every `SKILL.md` now passes the Agent Skills spec checker (LGTM): descriptions with a colon are quoted, `metadata` values are plain strings, and the block/VIP list step no longer reads like a read-then-send chain.

## 1.6.0

- Three new skills, one job each, on the same OsmO MCP server and sign-in:
  - `osmo-call-screening`: screen calls to your own number (spam calls, missed calls, the caller's message instead of voicemail, block and VIP lists, caller rules).
  - `osmo-customer-service-calls`: call a company's customer care line, get through the phone menu, wait on hold and bring back the answer.
  - `osmo-book-by-phone`: restaurant reservations and appointments made, moved or cancelled by a phone call.
- Call-screening, spam-call, customer-service and reservation keywords in the plugin manifests.

## 1.5.0

- Describes MCP release 12: a live call card in AI apps that show MCP Apps cards (such as Claude) — Confirm, the call's progress, summary, recording player, Call again / Schedule; up to 5 calls placed together in one card.
- Scheduled calls in your own time zone: wall-clock time plus an IANA `timeZone` (daylight-saving safe); `list_scheduled_calls` shows local times.
- After a call, a ready result can offer to call again now or later with the same words (`callAgain`).
- In Claude and ChatGPT a status check waits for a short call to finish, so the result comes back in the same turn.
- A confirmed call is placed once (`confirmKey`; a repeat answers `already_placed`).
- Skill `osmo-phone-calls` 1.2.0 and `GEMINI.md`: confirmKey, call card, call-again offer and time-zone steps.
- Skill `osmo-ai-receptionist` 1.2.0: call-backs at a time in your own time zone, shown on the call card where the app supports cards.

## 1.4.0

- Every manifest describes all 27 tools of MCP release 11: calls (up to 5 numbers, scheduling, recordings, call-backs) and the AI receptionist (pause the AI, put-through, VIP and block lists, caller rules, assistant language, bookings, Facts, connections).
- Skill `osmo-phone-calls` 1.1.0: how to find numbers, call contacts and recent callers, schedule and cancel calls, open recordings and app chats, and read the account status.
- Skill `osmo-ai-receptionist` 1.1.0: removed the greeting claim (the greeting, names and voice are changed in the OsmO app); added pause AI, VIP and block lists, assistant and language, Facts, connections, recordings, tagging people in rules, upcoming and past bookings.
- `GEMINI.md` now covers the receptionist too.

## 1.3.0

- New skill `osmo-ai-receptionist`: run your OsmO AI phone receptionist from your AI app (missed calls, greeting, caller rules, bookings).
- Receptionist keywords in every plugin manifest.

## 1.2.0

- Antigravity plugin (`.antigravity-plugin/plugin.json`, `mcp_config.json`). Sign-in uses OAuth client metadata documents, so no client id is needed.
- Skill 1.0.3: the description now starts "Make phone calls with AI".

## 1.1.0

- Claude Code plugin and marketplace (`.claude-plugin/`): `/plugin marketplace add Mountainheads-Private-limited/osmo-ai-plugins`.
- Codex plugin (`.codex-plugin/plugin.json`): `codex plugin marketplace add Mountainheads-Private-limited/osmo-ai-plugins`.
- Cursor plugin: display name, repository and skills path.
- `llms-install.md` for agents such as Cline. `assets/logo.png` is now 400×400 and under 50 KB (catalog icon limits).
- `server.json` with the repository link for the MCP Registry.
- `SECURITY.md`, `CONTRIBUTING.md`, issue templates.
- README: setup for every supported app, one-click Cursor and VS Code install, tool table, cost, and
  what it can't do. Fixed the OpenClaw install command (`openclaw skills install @getosmo/osmo-phone-calls`).
- Skill 1.0.2: Claude Code and Codex connect steps; who OsmO can call.

## 1.0.0

- First release: Agent Skill, Cursor plugin, Gemini CLI extension.
