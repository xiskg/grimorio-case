# Grimório — Design Engineering Case Study

**A tabletop RPG session and combat manager with a skeuomorphic interface —
parchment, leather, and gold.**

![Grimório combat view — interface recreation in the prototype theme](images/combat-view-recreation.png)

Grimório is a web app for in-person D&D tables. The game master creates tables
and invites players; each player builds a character with auto-filled inventory
and spells (type "longsword" and the data arrives ready, icon included); and on
their turn, a combat view puts attacks, spells, and hit points clearly at hand.
Devices stay in sync live around the physical table.

**Author:** [João de Almeida](https://dealmeida.me) — Design Engineer
**Status:** Working prototype. It exists and runs, but it is not yet everything
I want it to be — this case describes it honestly, including the limits.

> This is a public case study. The production source is not published here.

## The problem

Digital character tools are usually built like spreadsheets or video-game UIs.
At a physical table, what a player needs on their turn is narrow and urgent:
what can I do, what does it roll, how much health do I have. Everything else
is noise. Grimório is an exploration of the opposite approach: an interface
that feels like the objects already on the table — a grimoire — while behaving
like modern software underneath.

## What was built

- **Tables and invites.** The game master creates a table and invites players;
  each player owns their character.
- **Auto-filled character building.** Inventory and spells resolve from typed
  names into structured data with icons, instead of manual form-filling.
- **Combat view.** A focused turn screen: attacks, spells, and hit points,
  readable at arm's length in a dim room.
- **Live sync.** Changes propagate between devices in real time, so the table
  shares one state.
- **Skeuomorphic design system.** Parchment, leather, and gold surfaces built
  as a deliberate theme — typography, texture, and iconography carrying the
  fantasy without sacrificing legibility.

## Engineering

- **Stack:** Next.js (App Router, React Server Components and Server Actions),
  React, TypeScript, Tailwind CSS with a custom skeuomorphic theme.
- **Data:** Drizzle ORM over Postgres, with an embedded fallback for local
  development; seed data for reference content and a sample table.
- **Auth:** Auth.js with social sign-in.
- **Sync:** Server-Sent Events for live updates between devices.

## Honest limits

This is a prototype that proves the concept and the interface direction; it is
not a finished product. Combat flow polish, broader rules coverage, and
hardening for public multi-table use are still ahead. I keep it in the
portfolio because the design exploration — a themed interface that stays
usable under time pressure — is the point.

## What this project demonstrates

Interface design as world-building with engineering underneath: a strong
visual concept carried through a modern full-stack implementation, and the
judgment to describe a work in progress as exactly that.

## Elsewhere

- Portfolio: https://dealmeida.me
- LinkedIn: https://www.linkedin.com/in/jojoao/
- GitHub: https://github.com/xiskg
