---
name: callout
description: Place a real outbound phone call with Callout's AI voice agent, in Japanese or English, and read back the outcome, summary and transcript. Use when the user asks you to phone a business or person, for example to ask a question, make or change a booking, or check an order, at a number in Japan, the United States or Canada.
---

# Placing phone calls with Callout

Callout dials a real phone number, holds the conversation with an AI voice
agent, and returns what happened. The tools come from the `callout` MCP (Model
Context Protocol) server that this plugin adds.

## Before you call

A call is real and cannot be undone: it reaches a person outside this session
and is billed to the user's Callout account.

- Place a call only when the user asked for that call. Do not call to "check"
  something the user did not ask you to check.
- Before the first call in a session, tell the user the number you will dial
  and what the agent will say, and wait for a yes.
- The tools need the user to be signed in to Callout. If a tool call is refused
  for lack of sign-in, tell the user to open `/plugin`, expand callout and
  choose Sign in. If they have no account, they can create one at
  https://app.callout.jp/signup.

## What a call needs

| Argument | What to give |
|---|---|
| `to` | The number in E.164 format: `+`, country code, number, no spaces. Japan (`+81...`), United States or Canada (`+1...`) only. Drop the leading 0 of a Japanese number: 03-1234-5678 becomes `+81312345678`. |
| `objective` | What the call should ask or arrange, in plain language, with every detail the other side will need: names, dates, times, party size, order numbers. |
| `language` | `ja` or `en`. Leave it out to use the destination's language (Japanese for `+81`, English for `+1`). |
| `max_duration_seconds` | Leave it out for the default of 240 seconds (4 minutes, 1 credit). Set up to 480 seconds (8 minutes) for complex matters; the second credit is charged only if the call runs past 4 minutes. |

Write the objective in the user's language; the agent speaks the call's
language.

### Bookings need a callback number

A call that makes, changes or checks a booking, reservation, appointment or
order must include the customer's phone number, because businesses ask for it.
Put it in the objective, for example `Callback number: +81 90 1234 5678`.

- Without one the call is refused with `CALLBACK_NUMBER_NEEDED`, before
  anything is charged. Ask the user for their number and try again. Set
  `skip_callback_number` to true only if the user chose to go ahead without
  one.
- A contact number from another country than the destination's is refused with
  `FOREIGN_CONTACT_NUMBER`, because many businesses cannot call or text
  overseas numbers. Ask the user for a local number. Set
  `allow_foreign_contact_number` to true only if they have none.

A call that only asks a question needs no customer details.

## The steps

1. `callout_create_call` starts the call and returns a `call_id` at once. The
   call runs in the background.
2. `callout_wait_for_call_completion` with that `call_id` returns when the
   phone starts ringing, when the call is answered and when it has ended. While
   `terminal` is false, tell the user in a few words where the call is and wait
   again; `terminal` true means it has ended. Calls last up to 4 minutes, or 8
   minutes when extended.
3. `callout_get_call_result` gives the structured result. Read `outcome`,
   `summary` and `next_recommended_action`.
4. `callout_get_transcript` gives what was said, when the user wants the
   wording or the summary leaves a question open.

`callout_get_call_status` reports where a call is without waiting.

## Reading the result

| `outcome` | Meaning | What to do |
|---|---|---|
| `ok` | Someone answered and the conversation took place. | Read `summary`: "ok" does not mean the request succeeded. |
| `needs_human` | The other side will only deal with the user, or the user must decide something. | Tell the user what is needed. |
| `needs_website` | They said it must be done online. | Tell the user; offer to help on the website. |
| `voicemail`, `voicemail_no_message` | An answering machine picked up, and a message was or was not left. | Offer to call again later. |
| `no_answer`, `busy` | Nobody picked up, or the line was engaged. Not charged. | Offer to call again later. |
| `failed`, `fax`, `unknown` | The call did not go through, or reached a fax machine. | Report it; check the number with the user. |

`result_data.missingDetails` lists what the other side needed that the agent
could not give. Ask the user for those before calling again.
`result_data.unclearPhrases` quotes what could not be made out.

## Reporting back

Tell the user the outcome first, then what was agreed or learned, then what is
still open. Quote times, prices and names as the transcript has them. Do not
call again on your own after a failed or unanswered call: ask first.
