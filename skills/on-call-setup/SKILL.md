---
name: on-call-setup
description: Build or change a client's on-call calendar - escalation levels and their timing, who is on call when, people and how they are reached, copying a level's schedule, and answering who is on call. Use when setting up a new client's on-call coverage or making changes for a client.
---

# On-call setup

Messages go through a line's escalation levels in order. Each level has shifts, and each
shift reaches a person through their delivery methods (call, text, email and others).
Changes here decide who gets paged on real calls.

## Who's on call

`list_phone_events_on_call` for the line, or `list_escalation_levels` and then
`list_calendar_events` for each level in turn, so backup levels aren't missed. Give
`list_calendar_events` its start and end in the line's local time with `use_phone_timezone`
set to true. Answer with names, levels and times, and name the time zone: the reply's
`meta.time_zone`, or "the line's local time" when the reply doesn't name one. A shift with
no `delivery_method_instructions` reaches no one: call it out.

**Who gets the line's messages right now:** `get_phone`'s `message_recipients`. That is
what delivery uses: the default level's current shifts and how each person is reached.
`list_phone_events_on_call` lists only shifts marked on call, so it can show no one
while someone still gets every message.

## Cover for a while

To send a line's messages to other people until a set time (testing before go-live, a
vacation), first list every level the line's messages can go to: the default level, plus
any level a call script branch sends messages to (`list_agent_scripts` and
`get_agent_script` for the line's active script; see `call-scripts`). On each of those
levels, give the stand-ins shifts that end at the handback time, and take the regular
person off only those covered times (skip whole days with `excluded_dates`;
for part of a day, change that one occurrence's times). The handback then happens on its
own. Show who gets the messages before and after with `message_recipients`, and say when
it switches back. `message_recipients` covers the
default level only, so for each other level read `list_calendar_events` for the covered
period too.

## A new calendar

Use `build_on_call_calendar` rather than building levels, people, delivery methods and
shifts one call at a time. Gather the levels and how long each waits, the people and how
each is reached, and the rotation. Show the result in plain words, then save it once
approved.

## Escalation levels

- `list_escalation_level_reference_data` first: the existing levels, suggested wait
  times and the line's default level.
- `create_escalation_level` or `update_escalation_level`. Read the level order back after.
- **Delete:** `list_escalation_level_dependents` first and tell the admin what depends on
  the level: shifts, people, other levels and scripts. Then `delete_escalation_level`
  only with explicit approval. The line's default level can't be deleted. If the level is
  still in use, change the script or routing first.
- `clone_phone_escalation_level` copies one level's shifts onto another level.
  `delete_escalation_level_events` removes every shift on a level and keeps the level.

## Shifts

`list_calendar_event_reference_data` for valid values, then `create_calendar_event`,
`update_calendar_event`, `copy_calendar_event`, `delete_calendar_event` or
`delete_calendar_events`. For a repeating shift, ask whether the change is for one
date or every date; never assume the series.

**Call order:** on a shared escalation level, calls go to people in each shift's Order
number on the calendar (`position`, lowest first). Shifts with no number go in the order
they were added. Texts, emails and app alerts go to everyone on the level at once, so
order only matters for calls. Editing a person's phone number or a shift doesn't change
their place. To change it, set the shift's Order number: `position` on
`update_calendar_event` (or on `create_calendar_event` for a new shift), after a yes. On a
repeating shift, that changes every date.

### One date of a repeating shift

"Move Saturday's shift to Dr. Patel" can mean this Saturday or every Saturday. Ask which
before changing anything, unless the person already said ("only this Saturday", "every
Saturday").

- **Only that date:** `create_calendar_event` with action `detach`. `parent_id` is the
  repeating shift, `original_start_date` is that date's start as the calendar shows it
  (for example `2026-11-21 08:00`), and `start_date`, `end_date`, `contact_id` and
  `delivery_method_ids` are what that date becomes. Leave `schedule` out. Every other
  date stays as it was.
- **Take one date off:** `update_calendar_event` with action `delete` and that date's
  start as `start_date`.
- **Every date:** `update_calendar_event` with action `update` on the repeating shift.
  Leave `schedule` out so it keeps repeating. If the tool says `schedule` is missing,
  send the shift's current `schedule` from `get_calendar_event`, unchanged. A repeating
  shift holds only its current and upcoming dates (past ones roll off), so this is also
  "from now on".
- **From a later date on** ("starting December 5"): changing every date would also change
  the dates before it. Say so and ask how to handle those dates; don't pick for them.

`update_calendar_event` on a repeating shift changes every date of it. Never send
`schedule` "null" to change one date: that stops the shift repeating and removes every
later date. Send it only when the person asks for the shift to stop repeating, together
with `stop_repeating` set to true.

## People and how they're reached

- `list_calendar_contact_reference_data`, `list_calendar_contacts`, then
  `create_calendar_contact` or `update_calendar_contact`.
- `list_delivery_method_reference_data`, `list_delivery_methods`, then
  `create_delivery_method`, `update_delivery_method` or `delete_delivery_method`. A
  delivery method belongs to the person, so a change applies on every shift they have.
  Make sure they keep at least one.
- Before `update_delivery_method` or `delete_delivery_method`, say in the chat the person,
  the method, and the old and new value. If more than one person or method could match,
  list them and ask which. The app's approval prompt may show only the tool's name.
- `merge_phone_calendar_contacts` for a person listed twice. It can't be undone here.
- `delete_calendar_contact` removes every shift that person has. Prefer ending their
  shifts unless the admin is sure.

Repeat every phone number back in full before saving it.
