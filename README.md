# Marketing Command Center: website

This repository hosts the **Marketing Command Center** as a ready-made website.
The whole app, design and code included, is in **one file: `index.html`**. There are no folders and no build step.

## What it is

A marketing workspace that takes a campaign from market signal to sourced pipeline:

| Area | What you can do |
|---|---|
| **Overview** | Campaign performance, pipeline by service line, insights, upcoming milestones, recommended actions |
| **Market Intelligence** | Sourced research library, source watchlist, what's buzzing or losing momentum, competitors, events, weekly report |
| **ABM Intelligence** | Rank target accounts and build account plans (unverified facts are labelled) |
| **Innovation Lab** | Capture and score new marketing ideas |
| **Campaigns** | Turn one form into a 25-section campaign plan |
| **Content Studio** | Draft 15 content types with brand-voice checks |
| **Marketing Email & Forms** | Build emails (A/B subjects, previews) and forms (embed code) |
| **Workflows** | 10 specified marketing automations |
| **Contacts, Lists, Lead Scoring, Deals** | HubSpot-style CRM views with MQL and SQL rules |
| **Project Manager** | Task plans with owners and dates, export for Wrike |
| **Revenue Analytics** | ROI, cost per lead, funnel and campaign comparison |
| **Settings** | Brand voice, workspace reset, backup and restore |

## How it's hosted

The site runs on **Vercel**, connected to this repository.

- Vercel settings: **Framework Preset = Other**, Root Directory empty, and Build, Output and Install commands **empty / off**.
- Every time `index.html` changes in this repository, Vercel republishes the site automatically within about a minute.

## How to update the app

1. Get the new `index.html` file. Make sure it is named exactly `index.html`.
2. In this repository: **Add file → Upload files**, drag in `index.html`, then **Commit changes**.
3. Wait about a minute, then open the site and hard-refresh (**Ctrl+Shift+R**, or **Cmd+Shift+R** on Mac).

Your data is not affected by updates.

## Where your data is saved

- Everything you enter is saved **in your own web browser**, on your own computer. Nothing is stored on Vercel or in this repository.
- Each person who opens the link has their **own separate copy**. Colleagues don't see each other's data.
- A different browser, a different computer, or clearing browser history starts empty.
- **Back up weekly:** Settings → Workspace & admin → **Download backup** (shown as a copy box). Use **Restore** to bring data back.

## First steps for a new user

1. **Settings → Brand voice:** check the company name, tagline and company facts.
2. **Overview → Start fresh:** clear the sample data and start with your own.
3. **Market Intelligence → Source watchlist:** edit the suggested sources and assign owners.
4. **Settings → Workspace & admin → Download backup:** do this regularly.

## What this website version does not do

- **No AI writing:** drafts come from structured templates and need a person's review.
- **No live connections:** HubSpot, Bullhorn and Wrike are not connected. Exports are available instead.
- **No live web search:** research is added by hand through the source watchlist.
- **No shared team workspace:** sharing needs the server version.

These need the **server version** of the app, hosted by IT with company sign-in. The full source code, documentation and setup guide are kept separately in the `marketing-command-center` repository.

## Sample data

Until you choose **Start fresh**, the app shows clearly labelled **sample data**: demo campaigns, fictional contacts at `example.com` and synthetic figures. It is not real business data.
