# Installing OsmO Phone Calls (for AI agents such as Cline)

OsmO Phone Calls is a hosted remote MCP server. There is nothing to clone, build or run. Your client
connects to `https://api.getosmo.app/mcp` over Streamable HTTP. Then OsmO's voice AI can place real
phone calls for the user and read back the outcome, summary, transcript and recording link, and
the user can run their OsmO AI phone receptionist (who called, pause the AI, put-through, VIP and block
lists, caller rules, bookings).

## 1. Add the server

There is **no API key**. The server uses OAuth 2.1 (PKCE, dynamic client registration), so your
client must support MCP OAuth sign-in. In the Cline CLI, run:

```sh
cline mcp add osmo https://api.getosmo.app/mcp --transport streamableHttp --yes
```

On December 5, 2026, the Cline client completed guest authorization, discovered six guest tools and returned a successful `osmo_help` response.

For the Cline extension, add this to `cline_mcp_settings.json`:

```json
{
  "mcpServers": {
    "osmo": {
      "type": "streamableHttp",
      "url": "https://api.getosmo.app/mcp",
      "disabled": false,
      "autoApprove": []
    }
  }
}
```

Other clients: add a remote/HTTP server named `osmo` with the same URL.

## 2. Choose how to connect

Open the authorization page in your MCP client. For a first test, select **Continue without an account**, choose your country, and run `osmo_help`. It shows what the guest connection can do without dialing a phone.

To see calls from your own OsmO account, choose phone sign-in and enter your number and verification code on OsmO’s page. Keep the code out of the chat. For incoming calls, your mobile line must already forward calls to the OsmO receptionist on that account. Then ask, “Who called me today, and what did they want?” [Set up incoming calls on your existing number](https://getosmo.app/ai-calls/ai-receptionist-keep-your-number)

For outbound calls, new eligible accounts in the US, Canada, the UK and Australia receive 50 web credits. A connected call to a listed business or toll-free number costs 3 credits. An eligible domestic personal call costs 6. Unanswered calls use zero credits.

## 3. Check it

Call `osmo_help`. It is read-only and places no call. It lists what this account can do.

**Do not call `place_call` as a test.** A confirmed call rings a real phone and uses credits.
Signed-in clients can dial immediately. Guests confirm a preview. Keep `autoApprove` empty so the user approves each call.

## Notes

- Guests can call a listed business or customer-care number found by OsmO, up to twice a day. A personal number requires phone sign-in. It does not call emergency services, send text messages or send email.
- Follow [`skills/osmo-phone-calls/SKILL.md`](skills/osmo-phone-calls/SKILL.md) and
  [`skills/osmo-ai-receptionist/SKILL.md`](skills/osmo-ai-receptionist/SKILL.md) for how to use the
  tools. Network details: [README, Authentication and network](README.md#authentication-and-network).
