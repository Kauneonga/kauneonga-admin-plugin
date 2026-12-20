---
name: callbacks-and-to-dos
description: Work out why a callback or follow-up didn't happen - a caller who asked to be called back while waiting, a To Do that didn't call, text or email, or a follow-up on a message that nobody did - from the call, the To Dos and their records, and the message's history - then propose the fix. Use when a client says someone was promised a call back or a follow-up that never came, or to set up To Dos: texts, emails and human callbacks one or many from a spreadsheet, and AI calls one approved call at a time.
---

# A callback or follow-up that didn't happen

Ask, in one question if anything is missing: the client or line, who should have been
contacted and at which number or email, roughly when, and what was promised: a callback
the caller asked for while waiting, a To Do, or a follow-up on a message.

## Check, in this order

1. **A callback the caller asked for:** `list_inbound_calls` for the line in a tight time
   window, matched on the caller's number, then `get_call`. Its status and callback times
   show whether it was waiting for a callback, was canceled, or the call back didn't
   reach the caller. If it was canceled, look for another call from the same number just
   before.
2. **A To Do:** `list_to_dos` for the account: whether it exists, its schedule, how it
   reaches people (call, text or email) and whom. A To Do that was never set up never
   ran. Then `list_to_do_detail_records` for the time window: whether it ran, when, and
   for how long.
3. **A follow-up on a message:** find the message (`search_messages` or
   `get_message_by_short_code`), then `list_message_activities` for each delivery attempt
   and status change, and `list_message_notes` for what agents or staff wrote.

## Known causes

- **A shared caller ID:** where several accounts or callers share one caller ID, a new
  call from that number can cancel another account's pending callback. A callback
  canceled minutes after another call from the same number points to this; say so and ask
  support to look into it.
- **A To Do texting someone who opted out:** if they texted STOP to the number it sends
  from, only they can lift it, by texting START to that number.
- **Nobody was asked to follow up:** the message was delivered and acknowledged, but no
  note or To Do records a follow-up. That's a process gap, not a fault.
- **A To Do on the wrong day:** a monthly To Do the AI made before it understood "second
  Tuesday" can run every Sunday of that month. In `list_to_dos` its schedule has a
  weekday list of null or 0 and no week of the month. Delete it and set it up again.
- **"Email authentication is not configured" on an account that has it:** the sender was
  given without its domain (`dispatch` instead of `dispatch@theirdomain.com`). Use the
  full address.
- **An AI call To Do that talked to voicemail, or hung up without leaving a message:**
  check its machine detection in `list_to_dos`. With detection off (the default, and how
  it runs on an account without the AMD feature) the assistant starts as soon as the call
  connects, even when voicemail answers. With `hang_up` it ends the call when a machine
  answers, so no message is left; `leave_message` waits for the greeting to end. Only
  AMD Premium gets past iPhone call screening.

## Report

What was promised, what the records show happened, and when, in the line's time zone. Keep
what the records show apart from what's likely.

## Setting up To Dos (one or many)

- **Email To Dos:** `from_email` is the full sender address, like
  `dispatch@theirdomain.com`, on one of the account's authenticated sending domains; if
  it's refused, the error lists the domains it can use. Always set a `subject` (without
  one the email says "Scheduled To Do from <number>") and a `sender_name`. The body
  (`message_text`) is HTML: write a link as `<a href="https://...">click here</a>` and
  keep the client's wording.
- **Schedules:** weekly takes weekday names. Monthly takes a weekday with its place in
  the month (`"second Tuesday"`, `"last Friday"`) or `day_of_month` (`[1]`, or `[-1]`
  for the last day); a bare weekday on monthly means every such weekday that month, so
  always name the week. `interval` 6 with monthly is every 6 months. If the tool doesn't
  list `day_of_month` or refuses a day like "second Tuesday", the connector hasn't been
  updated yet: say so and set the schedule in the portal instead of guessing. An AI call
  takes no schedule: only now or one set time later today.
- **Many at once (a spreadsheet, one per row):** texts, emails and human callbacks only,
  never AI calls (see below). Read every row, then show the whole list
  once (name, recipient, sender, subject, schedule, first send) and get one yes. Create
  them one row at a time, then say which rows were created and which failed, and why.
- **Check the first send:** the reply's `schedule.next_occurrence` (UTC) is the first
  send. Convert it to the line's time zone and check it matches what was asked before
  calling it done.
- **AI call To Dos (`delivery_type: ai_outbound_call`):** the account needs the AI
  Assistant feature, and the To Do, line or account needs an assistant (`ai_assistant_id`
  from `list_ai_assistants`, or the line's own). They take no `instructions`: the
  assistant follows its own prompt, and this call's details go in `variables`, such as
  `{ "reason": "..." }`, which the prompt reads as `{{reason}}`.
- **One AI call at a time:** through this plugin, an AI call is one call to one number,
  placed now or once at a set time later today, and the person you're helping approves
  that call by itself. Never give an AI call a repeating schedule, and never add AI calls
  from a list, spreadsheet or campaign, not even one row at a time. If asked for any of
  those, say that through this plugin AI calls are placed one at a time, each with its own
  approval, and offer a human callback or a text instead. Describe this as how the plugin
  works, not as something the platform can't do.
- **Every AI call says it's an AI:** each AI call begins by saying an AI is calling on the
  client's behalf. Before saving one, check with `get_ai_assistant` that the assistant is
  published and that its published greeting says so: callers hear a greeting change only
  after the next publish, so a draft greeting doesn't count. If the disclosure is missing,
  or is only in the draft, don't place the call. Offer a human callback, or offer to
  update and publish the greeting first (`ai-receptionists`); never publish without the
  person's yes to that publish in the conversation. In the read-back before the yes, say
  that the call opens by saying an AI is calling for the client.
- **Answering machine detection (AI calls only):** `amd_detection` is `off` (the
  default), `standard` (AMD) or `premium` (AMD Premium, which also gets past iPhone call
  screening). `amd_machine_action` is `hang_up` (the default) or `leave_message`, where the
  assistant speaks once the greeting ends. Each needs its feature on the account; if the
  save is refused because detection isn't enabled, the feature is off. Turning on AI
  Assistant, AMD or AMD Premium is a paid change of its own: name the feature, say it
  adds a charge, and get a yes before `update_account_features`. Never turn one on as a
  side step of setting up a To Do.
- **Cost (say it before saving an AI call To Do):** each AI call uses AI minutes, and
  AMD and AMD Premium are charged per call, Premium more than AMD. Leaving a message keeps
  the call and the assistant on through the greeting, so it uses more minutes than
  hanging up. Charges go to the answering service's account, and whether the client is
  billed for them is the answering service's decision. Don't quote amounts; they depend
  on the plan. Never say a To Do has no cost.

## Fix

- **A follow-up that's still owed:** `list_to_dos` first so you don't duplicate one, then
  offer `create_to_do`. For an AI call, follow the one-call rules above. Say who it reaches, how (call, text or email), what it says and
  when, and get a yes. It places real calls or sends real texts and emails from the
  client's own number, so never use one to test alerts; to test delivery, use
  `message-delivery`.
- **Coverage or routing:** `on-call-setup` for who's reached, `phone-lines` for the
  line's menu and queue.

Confirm before any change.
