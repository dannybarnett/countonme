---
title: "countonme: what it is and version 1"
description: "The product idea, the method behind it, and the scope of the first version, built for one person."
status: "Draft"
version: "0.3.0"
date: "2027-01-01"
authors:
  - name: "Danny Barnett"
    github: "dannybarnett"
tags:
  - specification
  - product
---
# countonme: what it is and version 1

Status: Draft. Nothing here is decided until Danny approves it by merging it. Decisions are recorded in section 6.

## 1. The idea

If you want to achieve something, you have to set aside time to do it, and you have to protect that time. "Your calendar doesn't lie." People who say they have no time for the important but not urgent work have usually not blocked time for it, so the time goes to meetings and distractions.

countonme is an accountability partner. It helps a person turn a goal of about three months into protected time on their calendar, and then holds them to it.

## 2. The method

Three cadences, each feeding the next.

| Cadence | Question | Output |
|---|---|---|
| Quarter | What will we accomplish in the next quarter? | A small set of goals, each with a measure of done, a target date and a time commitment (for example 30 minutes a day, six days a week) |
| Week | What will we do this week towards each goal? | A weekly milestone per goal, and the time blocks that pay for it |
| Day | What will we do tomorrow towards the weekly milestone? | Tomorrow's blocks, each with a stated intention |

Accountability is the partner asking, in a channel the person chose:

1. Does the time set aside on your calendar match your goals?
2. Did you do yesterday what you said you would do?
3. At this rate, will you reach the goal? A projection from time planned, time actually done and time remaining.

It nags. It is honest about the projection. It does not decide for the person.

## 3. Where this is going (not version 1)

Recorded so that version 1 does not block it. None of it is built now.

- **Individuals, free tier.** Bring your own model API key, which keeps the host's cost down and can keep a person's interactions private. Very limited free use where the host supplies the model or storage.
- **Teams, paid tier.** Goals cascade from Objectives and Key Results down to each person's daily time commitments. Time spent rolls up by person, team, department and division. Integrations with OKR tools, Jira and GitHub Projects. SOC 2 in time.
- **Open source.** Anyone can run it on their own infrastructure. A hosted service exists for those who would rather not.
- **A central calendar per person** inside the tool, federating out to the person's own calendars on several services. What is portable between services (labels, hashtags, colours) needs study.
- **Nag channels** chosen by the person: iMessage, WhatsApp, SMS, Slack, Discord and others.
- **Working with assistants.** People increasingly have a personal assistant already. countonme should work through it where one exists, so the person is not nagged from two sources.
- **Private and work goals on one platform**, with the person in control of what an employer can see.

## 4. Principles for the design

1. **Code before model calls.** Scheduling, arithmetic, projections and reminders are code. The model is used for conversation and judgement, and the product still works in a reduced way without it.
2. **Each person's data is separate from day one.** Every record belongs to one person, and the database enforces that, even while there is one user.
3. **Parts that can be swapped.** Calendar provider, nag channel and model provider each sit behind an interface.
4. **The person's own key.** Model calls use a key the person supplies.
5. **As much in the open as makes sense.** Specs, decisions and progress live in this repository with the code. Personal goals, market research and legal material do not.

## 5. Version 1: one person, one quarter

The first customer is Danny. Version 1 succeeds when he is planning Q1 2027 in it: first calendar entries by Monday 4 January 2027, the whole loop by the end of that week.

### In scope

| # | Capability | Notes |
|---|---|---|
| 1 | Enter quarterly goals | Name, measure of done, target date, time commitment (minutes per session, sessions per week, or a daily ceiling), preferred times |
| 2 | Plan the week | For each goal, a weekly milestone and the blocks that pay for it, proposed by the tool and adjusted by the person |
| 3 | Write blocks to Google Calendar | Each block is marked **protected** (shows as busy) or **movable** (shows as free). Blocks carry the goal so they can be found again |
| 4 | Read the calendar back | Detect blocks that were moved, deleted or double booked |
| 5 | Daily check-in | Evening: did today's blocks happen, and what is tomorrow's intention for each block. Answered by replying to the nag |
| 6 | Weekly review | Time planned against time done per goal, next week's milestone |
| 7 | Projection | Per goal: on track, at risk or off track, with the arithmetic shown |
| 8 | Nag by iMessage | Sent from a Mac that stays on. One channel in version 1, behind the channel interface |

### Out of scope for version 1

Sign-up by anyone else, teams, OKR cascade and roll-up, integrations with Jira or GitHub, other calendar services, other nag channels, billing, a hosted service, SOC 2.

### Kinds of goal the model must hold

The first user's goals are private, but they show the shapes the model needs:

- A habit with a fixed rhythm (so many minutes, so many days a week).
- An outcome by a date, where the time needed is an estimate that changes.
- A build project with a daily ceiling of hours, part of it done by unattended agents.
- A search or pursuit whose activities vary week to week.

## 6. Decisions

P1 to P9 were proposals in the first draft and were accepted by Danny on 1 January 2027, along with D10 to D12.

| # | Decision | Why |
|---|---|---|
| P1 | Decided 1 January 2027: Next.js on Vercel with Supabase (Postgres with Row Level Security), separate development and production projects | Same stack and habits as Danny's earlier project; Row Level Security gives principle 2 |
| P2 | Decided 1 January 2027: in version 1 the "central calendar" is the tool's own table of blocks, synced one way out to Google Calendar and checked by reading back | The smallest thing that keeps the central calendar idea without two-way sync |
| P3 | Decided 1 January 2027: blocks go on the person's main Google calendar, tagged so the tool can find them again; protected blocks show as busy and movable blocks as free | Protecting time means colleagues and booking tools see it as taken, and they look at the main calendar. A separate "countonme" calendar would be tidier but would not block invitations |
| P4 | Decided 1 January 2027: the iMessage sender is a small script on a Mac of Danny's that stays on that polls the app for messages to send and posts replies back | Apple offers no sending API; the Mac stays private and the app needs no inbound access to it |
| P5 | Decided 1 January 2027: check-in at 20:30 and a morning note at 07:00, New York time, both settings | A starting point |
| P6 | Decided 1 January 2027: the model, when used, is called with Danny's own key through a single provider interface | Principle 4 |
| P7 | Decided 1 January 2027: goals, the time budget and commitments are exposed through a Model Context Protocol (MCP) server, so an assistant the person already uses (Claude, ChatGPT and others) can read them and record check-ins | Meets people where they already talk to an assistant; not built in the first week unless it is cheap |
| P8 | Decided 1 January 2027: one source of check-ins. If an assistant runs the check-in it writes the result back and countonme stays silent, with a single fallback nudge if nothing is recorded by a set time | Avoids being nagged twice from two places |
| P9 | Decided 1 January 2027: private goals and work goals share one platform behind a strict privacy wall. The account belongs to the person; an employer can see that time is blocked but not why | A differentiator, and the reason the data model separates goal visibility from block visibility from the start. Version 1 starts with private goals |
| D10 | Decided 1 January 2027: when an invitation clashes with a protected block, the tool warns the person. It never declines for them | The person decides |
| D11 | Decided 1 January 2027: rest days per goal and hours that must never be booked are settings each person configures | Not a product rule |
| D12 | Decided 1 January 2027: demonstrations may use Danny's own goals. They are still data in his account and never content in this repository | He is customer zero |

## 7. Open questions

1. Which model provider does the first user's key belong to?
2. Does the assistant connector (P7) need to be in the first week, or can it follow the check-in loop?
