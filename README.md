# Callout for Antigravity

Give your Antigravity agent a phone. [Callout](https://callout.jp) places real
outbound phone calls with an AI voice agent, in Japanese or English, to numbers
in Japan, the United States and Canada, and returns the outcome, a summary and
the full transcript.

Use it to ask a business a question, make or change a booking, or check an
order, without leaving your editor.

## What this plugin adds

- **The Callout MCP (Model Context Protocol) server**, at
  `https://mcp.callout.jp/mcp`, with 5 tools:

  | Tool | What it does |
  |---|---|
  | `callout_create_call` | Starts a call and returns its ID. This is the only tool that places a call or spends credits. |
  | `callout_wait_for_call_completion` | Returns when the call has ended. |
  | `callout_get_call_status` | Says where a call is, without waiting. |
  | `callout_get_call_result` | The outcome, a summary, and what the other side asked for that the call could not give. |
  | `callout_get_transcript` | What was said. |

- **A skill** that teaches the agent how to place a call well: how to write the
  number, what a booking call must include, how to read the result, and to ask
  you before dialling.

## Install

From this repository, with the Antigravity command-line tool (`agy`):

```bash
agy plugin install https://github.com/susurobo/callout-antigravity-plugin
```

Once Callout is listed in the Antigravity Marketplace, `agy plugin install callout`
also works, as does Customizations › Marketplace › Callout › Add in the
Antigravity app.

## Sign in

1. In Antigravity's command-line tool, type `/plugin`, expand **callout** under
   Installed, and choose **Sign in**. In the desktop app, open Customizations ›
   Installed › MCP Servers and click **Authenticate** next to callout.
2. A browser window opens. Sign in with your Callout account and click Allow.
3. The browser shows an authorization code. Copy it and paste it back into
   Antigravity where it asks for the code.

The plugin then shows "signed in to mcp.callout.jp". No account yet?
[Create one](https://app.callout.jp/signup); the first call is free.

To disconnect, open the [Developer page](https://app.callout.jp/developer) ›
Connected apps › Disconnect.

### Using an API key instead

If you prefer a key to a browser sign-in, skip this plugin's sign-in and add
the server to your own `~/.gemini/config/mcp_config.json`, with a key created
on the [Developer page](https://app.callout.jp/developer):

```json
{
  "mcpServers": {
    "callout": {
      "serverUrl": "https://mcp.callout.jp/mcp",
      "headers": { "Authorization": "Bearer co_sk_your_key" }
    }
  }
}
```

## Try it

> Call +81 3 1234 5678 and ask whether they are open this Sunday and until what time.

> Call the restaurant at +81 75 123 4567 and book a table for 2 people at 19:00
> tomorrow under the name Sato. My callback number is +81 90 1234 5678.

## Cost

Calls use the same credits as the Callout web app. A call that reaches a
conversation costs 1 credit for up to 4 minutes, and 2 credits if it is
extended and runs past 4 minutes (8 minutes at most). Unanswered, busy and
failed calls are free. Plans are listed at [callout.jp](https://callout.jp).

## Good to know

- Calls are real. The agent is told to confirm the number and the request with
  you before the first call in a session.
- Booking, reservation, appointment and order calls need your phone number,
  because businesses ask for it. Give a number in the destination's country if
  you have one.
- Documentation: <https://callout.jp/mcp>. Privacy:
  <https://callout.jp/privacy-en>. Terms: <https://callout.jp/terms-en>.
