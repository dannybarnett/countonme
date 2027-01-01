---
title: "Setup: accounts and settings, step by step"
description: "What Danny sets up by hand, in order: Vercel, Supabase, the Google sign-in client, the model key and the Mac bridge. Nothing here is done by code."
status: "Draft"
version: "0.1.0"
date: "2027-01-01"
authors:
  - name: "Danny Barnett"
    github: "dannybarnett"
tags:
  - setup
  - accounts
  - runbook
---
# Setup

Console screens change, so each step says what must be true at the end, not which button to press. Where a step produces a secret, it goes into Vercel's environment variables or a local `.env.local` file and nowhere else: not into chat, not into git, not into a pull request.

Part 1 is needed before the first preview (Saturday 2 January 2027). Part 2 is needed before blocks can reach the calendar (Sunday 3 January). Part 3 is needed for iMessage (by Wednesday 6 January).

## How the pieces fit

- **GitHub** holds the code and the specs. Merging a pull request into `main` is what deploys.
- **Vercel** builds and runs the app. Every push to `main` makes a production deployment; every pull request gets a preview at a temporary address.
- **Supabase** holds the database and sign-in. One Supabase project per environment: development now, production later.
- **Google Cloud** holds the sign-in client that lets the app sign a person in and, with their consent, read and write their calendar events.

## Part 1: to start building

### 1. Vercel project

1. Sign in to Vercel with the GitHub account that owns `dannybarnett/countonme`.
2. Wait until the app skeleton (phase 0) has been merged; before that there is nothing to build.
3. Import the repository as a new project named `countonme`. Accept the detected framework (Next.js) and leave the root directory as the repository root.
4. Note the project's permanent address (of the form `<project-name>.vercel.app`).

True at the end: a push to `main` produces a deployment you can open.

### 2. Supabase project for development

1. Create one project (for example `countonme-dev`) in a United States east region. Store the database password in your password manager.
2. From the project's API keys page, note three values: the project address, the **publishable** key and a **secret** key. Use the new style keys, not the older anon and service role keys.
3. Do not create tables by hand. The migrations create them, so that every environment is identical.
4. In Authentication, in the address settings, set the site address to the Vercel permanent address and add these allowed return addresses: `http://localhost:3000/**` and the Vercel permanent address followed by `/**`.

True at the end: you hold the three values.

A production project (`countonme-prod`) follows the same steps later, before anyone else is invited. For the first week Danny's own data lives in the development project (**Proposed**, S1); it is moved across when production exists.

### 3. Environment variables, first set

In the Vercel project, for Production, Preview and Development alike:

| Name | Value | Sensitive |
|---|---|---|
| `NEXT_PUBLIC_SUPABASE_URL` | The project address | No |
| `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY` | The publishable key | No |
| `SUPABASE_SECRET_KEY` | The secret key | Yes |
| `CRON_SECRET` | A long random string you generate | Yes |
| `TOKEN_ENCRYPTION_KEY` | A second long random string, used to encrypt calendar tokens and model keys | Yes |

The names are **Proposed** (S2) and become final when phase 0 adds `.env.example`.

True at the end: the five variables exist in all three sets.

## Part 2: before blocks reach the calendar

### 4. Google Cloud project and sign-in client

1. In the Google Cloud console, create a project named `countonme`.
2. Turn on the **Google Calendar API** for it.
3. Configure the consent screen (Google Auth Platform): app name `countonme`, your support email, and the audience as described under "Audience and the seven day rule" below.
4. Add these scopes: `openid`, `email`, `profile`, and `https://www.googleapis.com/auth/calendar.events`. The last is what Google calls a sensitive scope.
5. Create an OAuth client of type **Web application**. Its one authorised redirect address is the Supabase callback: the Supabase project address followed by `/auth/v1/callback`.
6. Note the client id and the client secret.

True at the end: you hold a client id and secret, and the Calendar API is on.

### Audience and the seven day rule

Confirmed against Google's guidance on 1 January 2027 ([Manage App Audience](https://support.google.com/cloud/answer/15549945), [Sensitive scope verification](https://developers.google.com/identity/protocols/oauth2/production-readiness/sensitive-scope-verification)): while an app's audience is **External** and its publishing status is **Testing**, and it asks for more than name, email and profile, Google ends each person's grant after seven days. The calendar scope is more than that, so in Testing the app would lose calendar access weekly until Danny signed in again.

There are two ways to avoid it. Use the first that applies.

1. **Internal audience.** If the Google account is part of a Google Workspace organisation, set the audience to Internal. There is no seven day limit and no verification, and only accounts in that organisation can sign in. This suits version 1 if Danny's calendar is on a Workspace account.
2. **External, published without verification.** Set the audience to External, add your own account, then move the publishing status to **In production** without submitting for verification. Grants no longer end after seven days. Signing in shows Google's "unverified app" warning, which you accept, and Google caps an unverified app at 100 people. That is enough for version 1.

Verification by Google is needed before the product is offered to others. It takes weeks and needs a privacy policy and a published home page, so it is recorded here as future work and not attempted now.

True at the end: the audience is Internal, or External and In production.

### 5. Google as a sign-in provider in Supabase

1. In the Supabase project, under Authentication, turn on the Google provider and enter the client id and client secret from step 4.
2. Leave every other provider off (architecture proposal A1).

True at the end: signing in on a preview offers Google, shows the calendar consent, and returns you to the app.

### 6. Model key

Create a key at the model provider you choose, with a monthly spending limit set at the provider. It is entered in the app's own settings page once that exists, where it is stored encrypted. It does not go into Vercel.

True at the end: you hold a key with a spending limit.

## Part 3: the iMessage bridge

The bridge is a small program in `bridges/imessage/` that runs on a Mac that stays on. It arrives in phase 3; these steps are recorded now so the Mac can be made ready.

1. The Mac is signed in to Messages with an Apple Account that can send an iMessage to your phone. Sending from the same account you read on works, but the nag then appears as a note to yourself; a second Apple Account gives a proper conversation (**Proposed**, S3: start with your own account and change if it reads badly).
2. The Mac does not sleep, and Messages stays open.
3. `uv` is installed.
4. When the bridge first runs, macOS asks for two permissions for the program that runs it (Terminal, or whichever you use): to control Messages, and Full Disk Access so it can read replies. Only you can grant them.
5. In the app's settings, register the Mac as a device. The app shows a device token once; it goes into a file on the Mac that the bridge reads, and nowhere else.

True at the end: a test message sent from the app's settings page arrives on your phone, and your reply appears in the app.

## What to tell Claude when a part is done

Say which numbered step is finished and the permanent address if it is new. Never paste a key, a secret or a token into chat; say only that it is entered.

## Proposals in this document

| # | Proposal | Why |
|---|---|---|
| S1 | **Proposed:** for the first week, Danny's own data lives in the development Supabase project | One project to set up before Monday; moved when production exists |
| S2 | **Proposed:** the variable names in step 3 | Final when `.env.example` lands |
| S3 | **Proposed:** the bridge sends from Danny's own Apple Account to begin with | No second account to create before the idea is proven |
