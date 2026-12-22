<p align="center"><img src="images/01-cover.webp" alt="Team coordination chat with an AI arbiter: a contradiction between two channels is flagged in red, with both sentences quoted" width="100%"></p>

# AI team coordination platform that detects contradictions in chat

A real-time team chat where an **AI arbiter** reads every message, **tracks the decisions** and **flags contradictions** between channels: two dates, two quantities, two people for the same task. The person in charge settles it in one click, and the plan comes out as a **PDF document**.

I built it for a client, from the database to the phone screens: **FastAPI, WebSocket, React, PostgreSQL with pgvector, Claude API**.

[The problem](#the-problem-it-solves) · [How it works](#how-it-works) · [Features](#features) · [Architecture](#architecture) · [What was hard](#what-was-hard) · [Questions](#questions) · [Work with me](#work-with-me) · [En français](#en-français)

> This repository shows the project in pictures. The source code belongs to the client and is not published. The interface is the real one; the project's name, the people and the messages shown were replaced for this page.

## The problem it solves

An activity is planned in several conversations at once. Logistics books the truck for Thursday. The stage crew starts on Friday, "when the stage arrives". Both are sure of themselves, and neither reads the other channel.

<img src="images/02-contradiction.webp" alt="Contradiction detection between two chat channels: Thursday 14 May in logistics, Friday 15 May in power and stage" width="100%">

## How it works

<img src="images/03-how-it-works.webp" alt="Six steps from chat to written plan: brief, talk, extract, compare, decide, document" width="100%">

## Features

**Contradiction detection across channels.** Each alert shows the options, the exact words, who wrote them and where. When it is settled, the card turns green for everyone.

<img src="images/04-decided.webp" alt="A contradiction resolved in one click by the leader in charge" width="100%">

**Automatic decision tracking.** Dates, times, people, transport, materials, budget and places are extracted from the messages. If somebody corrects a message, the old decision is withdrawn and the new wording is read again.

<img src="images/05-decisions.webp" alt="List of decisions extracted from chat messages by the AI, sorted by kind" width="100%">

**Summaries.** One per channel, one for the whole activity, with what is still to be settled.

<img src="images/06-summary.webp" alt="AI summary of a team activity with its open contradictions" width="100%">

**A briefing for the AI.** Who, what, where, when and why, given once by the leader.

<img src="images/07-briefing.webp" alt="Five question briefing that gives the AI arbiter its context" width="100%">

**Search and journal.** Full text and meaning-based search over messages and decisions, and a history of every change.

<img src="images/08-search.webp" alt="Search over team messages and decisions, and the journal of recent changes" width="100%">

**Made for the phone too.** The whole application works at 360 pixels wide.

<img src="images/09-phone.webp" alt="The coordination platform on four phone screens" width="100%">

**Roles and backups.** Administrators, activity leaders, channel leaders, participants and read-only observers, private channels, and a backup who can decide when a leader stays silent.

<img src="images/10-roles.webp" alt="Choosing the leader and the backup leader of a channel" width="100%">

**PDF documents.** Required information is checked first. If something is missing, the platform says what, and nothing is generated.

<img src="images/12-documents.webp" alt="Coordination documents generated as PDF from the team conversation" width="100%">

Also included: file and image attachments, a forum, message editing for five minutes, and a password change at first sign-in.

## Architecture

<img src="images/11-architecture.webp" alt="Architecture: React browser app, FastAPI with WebSocket, PostgreSQL with pgvector, file storage, Claude arbiter and PDF generation" width="100%">

| Part | Technology | Role |
|---|---|---|
| Interface | React, TypeScript, Vite, Tailwind CSS | Chat, alerts, decisions, administration |
| API | FastAPI, WebSocket, JWT | Accounts, roles, channels, live messages |
| Data | PostgreSQL, pgvector, Alembic | Messages, decisions, journal, search |
| Files | Server disk, access checked by the API | Photos, documents, generated PDFs |
| AI arbiter | Claude API, embeddings computed on the server | Reads messages, finds related decisions, judges conflicts |
| Documents | WeasyPrint | PDF in two languages |
| Server | Nginx, systemd, TLS | Runs on the client's own server |

## What was hard

- **False alarms.** The arbiter compared the date of a site visit with the date of the event itself. It stopped inventing conflicts once each decision carried the event it belongs to.
- **Missing context.** The part that judged conflicts received only two short summaries. Giving it the original sentences, their authors, the channel and the briefing was what brought its alerts back to the point.
- **Edited messages.** Correcting a message must also remove what the AI had understood from the old one, alerts included.
- **Unpredictable checks.** Asking the AI whether a field was missing gave different answers on the same chat. That check is now ordinary code.
- **The phone.** Two fixed columns left no room for the message box. The layout was rebuilt and measured on phones, tablets and computers.

The platform went through more than twenty rounds of feedback with the client's testers.

## Questions

**Does the AI decide?** No. It shows the conflict and the options. A person chooses.

**Does it only work for events?** No. It suits any activity planned by several teams: logistics, construction, field operations, office moves.

**Can the code be seen?** No, it belongs to the client. I can explain the design in a call.

**Is there a version for exported WhatsApp or Slack chats?** [Everagree](https://github.com/GeneralTradingSarl/everagree) is a separate product I wrote from scratch for that.

## Work with me

If you need a real-time application, or an AI feature that has to be trusted by people who are not engineers, write to me on [LinkedIn](https://www.linkedin.com/in/ismaelladjohounlou) or [Upwork](https://www.upwork.com/freelancers/~01498331f7c7800fc0).

Ismaël Ladjohounlou, freelance AI and full-stack engineer, working remotely in English and French.

## En français

Plateforme de coordination d'équipe en temps réel, construite pour un client. Un **arbitre IA** lit chaque message, relève les décisions (dates, heures, personnes, transport, matériel, budget) et **signale les contradictions** entre les canaux, avec les phrases exactes et leurs auteurs. Le responsable tranche en un clic, puis le plan sort en **PDF**.

Technologies : FastAPI, WebSocket, React, PostgreSQL avec pgvector, API Claude. Le code appartient au client et n'est pas publié. L'interface est la vraie ; le nom du projet, les personnes et les messages montrés ont été remplacés.
