# Flocci

**Products people choose. Systems industries depend on.**

One account, one credit wallet, and a connected suite of flagship AI products, daily Work Apps, and complete industry ERP and POS systems.

- **Live Platform:** [https://flocci.in](https://flocci.in)
- **Customer Guide & Docs:** [https://heyafsar.github.io/flocci/](https://heyafsar.github.io/flocci/)
- **Flocci Account & Plans:** [https://account.flocci.in/plans](https://account.flocci.in/plans) (Free to start: 1,000-credit Founders Gift per app + 500 free monthly credits)

![Cover](cover.png)

---

## A Day Inside Flocci

### Before Flocci: Ten Subscriptions, Zero Memory

At 9:00 AM, your team starts the day logging into six different tabs. Your product manager checks Jira for sprint blockers while your ops lead hunts through Confluence for last quarter's onboarding checklist. At 10:30 AM, HR opens a standalone ATS to screen resumes, exports a CSV to email a hiring manager, and schedules a Google Meet call where nobody agrees on who is taking notes. At 2:00 PM, a customer opens your support widget, gets a generic FAQ link because the bot cannot read your logged-in app or check their order, and sends an angry email instead. At 4:00 PM, you run a town-hall poll in Mentimeter, copy the results into a slide deck, and realize you are paying per-seat licenses for four tools your team barely opens twice a month.

Every vendor has its own login, its own billing cycle, and its own isolated database. Your tools do not know what happened five minutes ago in the tab next door.

### After Flocci: One Door, Shared Context, Zero Per-Seat Waste

At 9:00 AM, you sign in once through **Flocci Account** (`account.flocci.in`) and land in your organization workspace. Your **Projects** board (the Jira alternative) already links directly to the product spec in **Library** (the Notion and Confluence alternative) and the system architecture diagram in **Infinity** (the Mural alternative).

At 10:30 AM, **Flocci Talent Suite** screens incoming applicants from Gmail and surfaces the top candidates. When you schedule the interview in **Flocci Calendar**, **Flocci Donna** joins the Google Meet automatically, captures structured notes and action items, and routes follow-up tasks straight into **Projects** with your approval.

At 2:00 PM, a customer asks a billing question inside **Flocci Chat** on your site. Because Chat reads your rendered pages, verifies customer identity via HMAC, and runs custom API actions, it answers with live order status and hands off to a human operator in real time when needed.

At 4:00 PM, you launch a live Q&A and word cloud in **Flocci Pulse** using a 6-letter join PIN and your phone as a remote control. Every tool shares one credit wallet, so you never pay for idle per-seat licenses, and **Flocci Graph** connects your activity across the entire suite.

---

## Exhaustive Functional Guide

### 1. The Shared Platform Foundation

Every Flocci product is built on four shared pillars:

1. **One Flocci Account (`account.flocci.in`):**
   - Single Sign-On (SSO) with Google or email across all Flocci products.
   - **Two-Plane Persona Isolation:** Individual personal workspaces and organization workspaces stay strictly separated. Switching into an organization persona scopes your boards, surveys, docs, and credits to that organization without leaking into personal files.
   - **Two-Tier Sign-Out:** Signing out of one app signs you out of that app alone, or you can trigger a platform-wide sign-out across the entire ecosystem.
2. **One Shared Credit Wallet (`account.flocci.in/plans`):**
   - Free to start across every app.
   - Every user receives a **1,000-credit Founders Gift per app** plus **500 free monthly credits** through the shared credit wallet.
   - Transparent pay-as-you-go top-ups and recurring plans via PayU, with organization-level credit pooling when working inside a team workspace.
   - No forced per-seat subscriptions for tools you only use occasionally.
3. **Flocci Graph & Flocci Graph Search:**
   - Privacy-safe, structured activity events emitted across products (content created, tickets escalated, candidates screened, bookings confirmed, tasks completed).
   - **Cross-App Context Cues:** Research saved in Leads or Library can prefill briefs and audience definitions in Pulse, and confirmed commitments from Donna meetings can flow into Projects tasks.
   - **Graph Search:** Unified cross-app discovery that lets you locate people, projects, documents, and recent activity across your connected Flocci tools while respecting workspace permissions.
4. **Flocci Intelligence:**
   - Built-in AI capabilities out of the box with zero API keys to configure or manage.
   - Powers live poll and branching assessment authoring in Pulse, hybrid semantic retrieval and tool-calling in Chat, resume screening in Talent, outreach scripting in Leads, semantic memory in Recall, and meeting synthesis in Donna.

### 2. Three Product Families

#### Flagship Products (Standalone SaaS Powerhouses)
- **Flocci Pulse (`pulse.flocci.in`):** Nine engagement and feedback formats in one engine: Polls, Quizzes (MCQ), Word Clouds, Surveys, Forms, Petitions, Live Presentations (6-letter PIN, QR code, phone remote, canvas annotations, moderated Q&A), Experience Management (recurring XM waves, true eNPS, 0-100 sentiment scoring, verbatim clustering), and Persona Intelligence (multi-level branching assessments). Includes a built-in MCP server.
- **Flocci Chat (`chat.flocci.in`):** Embeddable AI customer support widget with three-way knowledge ingestion (sitemap/llms.txt crawl, passive rendered-DOM capture for SPAs, manual file uploads), HMAC-verified customer identity, live screen context (`setContext`), custom API actions, live web search with citations, and real-time human takeover at 0 credit cost.
- **Flocci Talent Suite:** Gmail-connected Applicant Tracking System (ATS) with AI resume screening, candidate pipelines, and structured hiring stages.
- **Flocci Leads:** India-first B2B prospecting, enrichment, call queues, and AI-assisted outreach scripting.
- **Flocci Recall:** Universal web and knowledge capture with semantic memory cards and instant retrieval.
- **Flocci Bento:** Visual grid and portfolio builder for creators and teams.
- **Flocci Donna:** AI meeting attendee for Google Meet that records structured notes, decisions, and follow-up commitments.

#### Connected Work Apps (Daily Team Operations)
- **Flocci Workspaces:** Unified team home connecting databases, docs, and cross-app workflows.
- **Flocci Library:** The Notion and Confluence alternative for structured team wikis, specs, and living documentation.
- **Flocci Projects:** The Jira alternative for issue tracking, sprints, boards, and saved execution plans.
- **Flocci Infinity:** The Mural alternative for infinite-canvas visual collaboration and diagramming.
- **Flocci Calendar:** Connected team scheduling linked to meetings and hiring workflows.
- **Flocci Notes:** Fast, connected personal and team notes.

#### Industry ERP & POS Systems (Full Operational Backbones)
- **Flocci ERP Core:** Core operational backbone for growing businesses (attendance, leave requests, payroll runs, operations).
- **Flocci Hotels Suite:** Property management, room boards, walk-in and online bookings, and hospitality operations.
- **Flocci Schools Suite:** School administration, timetable intelligence, attendance, and fee collection.
- **Flocci Garage ERP:** Automotive workshop job cards, service tracking, and billing.
- **Flocci Library ERP:** Institutional library catalog, member management, and circulation.
- **Flocci POS Suite (Mart POS, Meds POS, Restaurant POS):** Retail checkout, pharmacy batch safety, and restaurant floor/kitchen display flows.

---

## Flocci Ecosystem Architecture & Perspective

| Layer | Role in the Ecosystem | Customer Benefit |
| :--- | :--- | :--- |
| **Flocci Account (`account.flocci.in`)** | Central SSO, organization switcher, team roles, and persona isolation | Sign in once; personal and company work never collide |
| **Shared Credit Wallet** | Unified balance, Founders Gift (1,000 credits/app), 500 monthly free credits | Try any product immediately without a credit card or idle seat fees |
| **Flocci Graph** | Privacy-safe activity mesh, cross-app context cues, and Graph Search | Tools share context without exposing raw private content or requiring webhooks |
| **Flocci Intelligence** | Shared AI authoring, semantic retrieval, screening, and synthesis | AI works across every app with zero external API keys |

---

## Competitor Comparison

| Capability | Flocci Ecosystem | Fragmented SaaS Stack (Atlassian + Notion + Intercom + Mentimeter + Zoho) |
| :--- | :--- | :--- |
| **Identity & Access** | One Flocci Account with clean personal vs. organization isolation | Separate logins, separate 2FA, manual user provisioning per vendor |
| **Pricing Model** | Shared Credit Wallet (1,000 Founders Gift/app + 500/mo free) | Stacked per-seat monthly subscriptions across 6 to 10 vendors |
| **Cross-App Context** | Native Flocci Graph cues and Graph Search across products | Brittle third-party webhooks, Zapier glue, or manual copy-paste |
| **AI Availability** | Built-in Flocci Intelligence across all apps, zero BYO keys | Expensive per-seat AI add-ons charged separately by every vendor |
| **Work Apps + Flagship + ERP** | Unified studio covering daily work, customer-facing SaaS, and industry ERPs | Disconnected point solutions that never share a data model |

---

## Showcase

![Showcase](hero.png)

---

## Get Started

- Explore the ecosystem: [https://flocci.in](https://flocci.in)
- Create your free Flocci Account & view plans: [https://account.flocci.in/plans](https://account.flocci.in/plans)
- Read the live docs site: [https://heyafsar.github.io/flocci/](https://heyafsar.github.io/flocci/)
- Contact: `afsar@flocci.in` | Flocci Technologies, Ranchi, Jharkhand, India
