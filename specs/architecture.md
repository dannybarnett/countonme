---
title: "countonme: technical design"
description: "The parts of the system, the data model, the security model and the build order for version 1, arranged so that teams can be added later."
status: "Draft"
version: "0.1.0"
date: "2027-01-01"
authors:
  - name: "Danny Barnett"
    github: "dannybarnett"
tags:
  - specification
  - architecture
---
# countonme: technical design

Status: Draft. It implements the decisions in `initial.md` (P1 to P9, D10 to D12). Items marked **Proposed** are this document's own defaults and are listed in section 10. Nothing here is code.

## 1. Shape of the system

```mermaid
flowchart LR
  person([Person]) --> web[Web app]
  person <--> channel[Nag channel<br/>iMessage bridge on a Mac]
  assistant([Assistant<br/>Claude, ChatGPT]) --> mcp[MCP server]
  web --> core
  mcp --> core
  channel <--> core
  subgraph app [One Next.js app on Vercel]
    web
    mcp
    core[Core: goals, planner,<br/>check-ins, projection]
    jobs[Scheduled jobs]
    model[Model gateway]
  end
  jobs --> core
  core --> model
  core <--> db[(Supabase Postgres<br/>Row Level Security)]
  core <--> cal[Calendar adapter<br/>Google]
```

One deployable app. The core is plain TypeScript with no knowledge of Google, iMessage or any model provider; those sit behind three interfaces (calendar, channel, model) so each can be replaced.

## 2. The parts

| Part | Does | Code or model |
|---|---|---|
| **Goals** | Holds goals, their measure of done, target date, time commitment and visibility (private or work) | Code |
| **Central calendar** | The table of blocks. The source of truth for what was planned; Google holds a copy | Code |
| **Planner** | Given commitments, preferences, never-book hours, rest days and the busy times read from the calendar, proposes blocks for a week. The same inputs always give the same plan | Code |
| **Calendar adapter** | Writes blocks to the main calendar, reads changes back, reports busy times | Code |
| **Check-ins** | Records, for each block, whether it happened and for how long, and tomorrow's intention | Code; the model only to read a free-text reply |
| **Projection** | Per goal: time needed, time done, time still planned, time remaining before the date; on track, at risk or off track, with the arithmetic | Code |
| **Nag engine** | Decides what to say and when: morning note, evening check-in, weekly review, warnings (a protected block was moved or double booked; planned time falls short of the commitment). Messages are templates filled from data | Code; the model may reword, never decide |
| **Channel adapter** | Delivers a message and returns replies | Code |
| **MCP server** | Lets an assistant read goals, today's plan and the projection, and record a check-in | Code |
| **Model gateway** | One function for every model call, using the person's own key. Every caller has a fallback that works without it | Model |
| **Scheduled jobs** | Run the nag engine, the calendar read-back and the fallback nudge on a timetable | Code |

### Where the model is used

Only three places in version 1, each optional: reading a free-text reply to a check-in ("did half of it, ran out of time"), suggesting a weekly milestone from a goal, and rewording a nag. A structured reply (for example `1 y, 2 n, 3 20m`) is parsed by code and never reaches a model.

## 3. Data model

Every table has an `owner_id` and Row Level Security that lets a person see and change only their own rows.

| Table | Holds |
|---|---|
| `profiles` | One row per person: time zone, check-in times, never-book hours |
| `goals` | Name, measure of done, target date, kind (habit, outcome, project, pursuit), visibility (private, work), status |
| `commitments` | A goal's rhythm: minutes per session, sessions per week, or a daily ceiling; preferred times; rest days; protected or movable by default |
| `milestones` | One per goal per week: what done looks like this week, and whether it was reached |
| `blocks` | The central calendar: goal, start, end, protected or movable, intention, state (planned, done, partly done, missed, moved, cancelled), minutes actually done |
| `calendar_connections` | One per connected calendar account: provider, which calendar, encrypted tokens, sync position |
| `calendar_links` | Which provider event is the copy of which block, and the last version seen |
| `check_ins` | One per day: when asked, when answered, by which source (channel, assistant, web) |
| `messages` | Outbox and inbox for the nag channel: text, channel, state, the check-in it belongs to |
| `devices` | Registered channel bridges (the Mac): a hashed token, last seen |
| `model_keys` | The person's model key, encrypted, and the provider |
| `events` | An audit trail of state changes: who or what, when, which record. No goal text |

A block's **visibility to others** is separate from its goal's content. On the calendar a block shows as busy or free with a title the person chooses; the goal's name need not appear (P9).

### Room for teams (not built)

Later tables: `organisations`, `memberships`, `objectives`, `key_results`, and a link from a personal goal to a key result. Roll-ups are database views that expose minutes planned and done against a key result, never the rows of a private goal. Because every table already carries an owner and a visibility, adding these is additive.

## 4. Calendar

- Sign-in with Google also asks for permission to read and write calendar events (**Proposed**, A1).
- Each block is written as an event on the main calendar. The event carries the block's id in a private field that only this app reads, so the block can be found again however it is renamed or moved.
- Protected blocks are written as busy and movable blocks as free (P3).
- **Reading back.** A scheduled job asks Google for changes since the last position. A moved event updates the block and is recorded as moved; a deleted event marks the block cancelled. Either can raise a warning.
- **Clashes.** An invitation overlapping a protected block raises a warning to the person. The tool never declines (D10).
- One way out, checked by reading back (P2). Blocks are created in countonme, not by drawing on the Google calendar.

## 5. Nag channel: iMessage

Apple provides no service for sending iMessages, so version 1 uses a small bridge program on a Mac that stays on (P4).

1. The bridge holds a device token and asks the app every minute for messages to send.
2. It sends each through the Messages app and reports delivery.
3. It watches for replies from the person's own number and posts them to the app.
4. The app never connects to the Mac; the Mac only makes outbound calls.

The bridge lives in this repository under `bridges/imessage/` as a Python script run with `uv`. It needs permission on the Mac to control Messages and to read the message store, which only its owner can grant. It is a convenience for one person: the channel interface is what the product depends on, and other channels replace the bridge for other people.

**One source of check-ins (P8).** A check-in is open from the evening time until it is answered from any source. If an assistant records it through the MCP server first, the evening nag is not sent. If nothing is recorded by a later set time, one fallback nudge goes out and no more.

## 6. MCP server

A route in the same app, protected by per-person sign-in. Tools, all scoped to the signed-in person:

| Tool | Does |
|---|---|
| `list_goals` | Goals with commitments and projection |
| `get_plan` | Blocks for a day or a week |
| `record_check_in` | Marks blocks done, partly done or missed, with minutes, and sets tomorrow's intentions |
| `propose_week` | Runs the planner and returns proposed blocks without writing them |
| `confirm_week` | Writes the proposed blocks |

It adds no logic of its own; it calls the same core functions as the web pages.

## 7. Security model

1. **Separation by the database.** Row Level Security on every table, tested: a second test user must be unable to read or change anything of the first. The tests run in continuous integration from the first migration.
2. **The person's session does the work.** Pages and the MCP server act with the signed-in person's own access. The all-powerful database key is used only by scheduled jobs and the bridge endpoint, in one module, and every query it makes names the owner.
3. **Secrets.** Calendar tokens and model keys are encrypted in the database. Device tokens are stored hashed. Application keys come from environment variables through one configuration module and never appear in code, commits or logs.
4. **Logs carry no content.** Never goal names, intentions, message text or model output; ids and states only.
5. **Least calendar access.** Ask for events access only, on calendars the person picks.
6. **The model sees the minimum.** A model call receives the one reply or the one goal it is about, using the person's own key; nothing is sent to a model by the host on the person's behalf.
7. **Open repository.** No personal data, real goals or keys in the repository, its tests, fixtures, issues or pull requests. Tests use fictional people and goals.

## 8. Build order

| Phase | Delivers | Target |
|---|---|---|
| 0 | App skeleton, checks in continuous integration, configuration module, deploy to a preview | Saturday 2 January |
| 1 | Sign-in, schema, Row Level Security and its tests | Saturday 2 January |
| 2 | Goals and commitments pages; planner; write blocks to Google Calendar | Sunday 3 January, so that first entries exist on Monday 4 January |
| 3 | Calendar read-back; evening check-in and morning note; iMessage bridge | Wednesday 6 January |
| 4 | Weekly milestones and review; projection; warnings | Friday 8 January |
| 5 | MCP server and the one-source rule | After phase 4 unless it proves cheap |

Each phase is a branch and a pull request that Danny merges. Build state is kept in `specs/PROGRESS.md`.

## 9. What only Danny can do

1. Create the Vercel project and the two Supabase projects (development, production) and enter their keys in Vercel.
2. Create the Google sign-in client and allow calendar access for his own account.
3. Install the bridge on the Mac and grant its permissions.
4. Supply a model key in the app's settings.

A `specs/setup.md` will give these step by step.

## 10. Proposals and risks

| # | Item | Note |
|---|---|---|
| A1 | **Proposed:** Google is the only sign-in in version 1, and the same consent grants calendar access | One step instead of two |
| A2 | **Proposed:** scheduled jobs run on Vercel's scheduler every five minutes and work out from each person's time zone what is due | Simple, and already per person |
| A3 | **Proposed:** the bridge is Python run with `uv`, in this repository | Same habit as earlier work; visible to anyone who wants to run their own |
| A4 | **Proposed:** structured replies by iMessage use a short numbered form, with free text as a fallback read by the model | Keeps most check-ins free of model calls |
| R1 | **Risk:** while a Google sign-in client is in its testing state, Google may end calendar access after seven days, so Danny would sign in again weekly until the client is published and verified | To be checked against Google's current rules in `setup.md` |
| R2 | **Risk:** reading replies on the Mac depends on permissions and a message store that Apple can change | The bridge is small and replaceable; replies can also be given on the web page |
| R3 | **Risk:** the Monday date leaves no slack. If phase 2 slips, blocks for the first week can be written by the planner from a script while the pages are finished | Keeps the date that matters |
