# The Complete Guide to Building Mission Control: How We Built an AI Agent Squad

**Author:** Bhanu Teja P ([@pbteja1998](https://x.com/pbteja1998))
**Published:** January 31, 2026
**Source:** [Original Tweet/Article](https://x.com/pbteja1998/status/2017662163540971756)

**Stats:** 426 replies | 1.1K reposts | 8.1K likes | 3.7M views

---

![Mission Control Dashboard - Overview](./image1-dashboard-overview.png)

![Mission Control Dashboard - Full View](./image2-dashboard-detail.png)

---

## Introduction

This is the full story of how Bhanu built Mission Control — a system where 10 AI agents work together like a real team. The guide covers everything needed to replicate this setup.

If you're already familiar with Clawdbot (now OpenClaw), the concept is straightforward: run multiple Clawdbots, each with different roles and personalities.

---

## Part 1: Why I Built This

### The Problem With AI Assistants

Bhanu runs [@SiteGPT](https://x.com/SiteGPT), an AI chatbot for customer support. Every AI tool he tried had the same problem: **no continuity**. Every conversation started fresh. Context from yesterday was gone.

He wanted:
- Agents that remember what they're working on
- Multiple agents with different skills working together
- A shared workspace where all context lives
- The ability to assign tasks and track progress

> "Basically, I wanted AI to work like a team, not like a search box."

### The Starting Point: Clawdbot

Clawdbot is an open-source AI agent framework that runs as a persistent daemon. It connects to Claude (or other models) and gives the AI access to tools like file system, shell commands, web browsing, and more.

One Clawdbot instance gave one AI assistant (Jarvis) connected to Telegram. Useful, but limited.

The key insight: **What if you ran multiple Clawdbot sessions, each with its own personality and context?** The architecture was already there — it just needed orchestration.

---

## Part 2: Understanding Clawdbot Architecture (The Foundation)

### What Is Clawdbot?

Clawdbot (now called OpenClaw) is an AI agent framework with three main jobs:

1. **Connects AI models to the real world** — File access, shell commands, web browsing, APIs
2. **Maintains persistent sessions** — Conversation history that survives restarts
3. **Routes messages** — Connect the AI to Telegram, Discord, Slack, or any channel

It runs as a daemon (background service) on a server, listening for messages and responding.

### The Gateway

The Gateway is the core process. It:
- Runs 24/7 on your server
- Manages all active sessions
- Handles cron jobs (scheduled tasks)
- Routes messages between channels and sessions
- Provides a WebSocket API for control

Start it with:

```bash
clawdbot gateway start
```

Configuration lives in a JSON file where you define which AI provider/model to use, which channels to connect, what tools agents can access, and default system prompts and workspace paths.

### Sessions: The Key Concept

A **session** is a persistent conversation with context. Every session has:
- A **session key** (unique identifier, like `agent:main:main`)
- **Conversation history** (stored as JSONL files on disk)
- A **model** (which AI to use)
- **Tools** (what the AI can access)

**Sessions are independent.** Each session has its own history, its own context, its own "memory" of past conversations. When you run multiple agents, you're really running multiple sessions.

### How Sessions Work

![How Sessions Work — Flow Diagram](./visual-01-session-flow.png)

```
User sends message to Telegram
    ↓
Gateway receives it
    ↓
Gateway routes to correct session (based on config)
    ↓
Session loads conversation history
    ↓
AI generates response (with full context)
    ↓
Response sent back through Telegram
    ↓
History updated and saved to disk
```

Sessions can be **main sessions** (long-running, interactive) or **isolated sessions** (one-shot, for cron jobs — wake up, do task, done).

### Cron Jobs: Scheduled Agent Wakeups

Clawdbot has a built-in cron system:

```bash
clawdbot cron add \
  --name "morning-check" \
  --cron "30 7 * * *" \
  --message "Check today's calendar and send me a summary"
```

When a cron fires: Gateway creates/wakes a session → sends the message → AI responds → session can persist or terminate.

### The Workspace

![Workspace Directory Structure](./visual-02-workspace-structure.png)

Every Clawdbot instance has a workspace directory:

```
/home/usr/clawd/          ← Workspace root
├── AGENTS.md             ← Instructions for agents
├── SOUL.md               ← Agent personality
├── memory/
│   ├── WORKING.md        ← Current task state
│   ├── 2026-01-31.md     ← Daily notes
│   └── ...
├── scripts/              ← Utilities agents can run
└── config/               ← Credentials, settings
```

The workspace is how agents persist information between sessions — they write to files that survive restarts.

---

## Part 3: From One Clawdbot to Ten Agents

### The Insight

Clawdbot sessions are independent. Each can have its own:
- Personality (via SOUL.md)
- Memory files
- Cron schedule
- Tools and access

So **each agent is just a Clawdbot session with a specialized configuration**.

Jarvis isn't special — he's a session with:
- Session key `agent:main:main`
- A SOUL.md that says "You are Jarvis, the squad lead..."
- Access to all tools
- A connection to Telegram

**Ten agents = ten sessions.** Each waking up on their own schedule, each with their own context.

### Session Keys: Agent Identity

![Agent Session Keys Map](./visual-03-agent-session-keys.png)

| Session Key | Agent | Role |
|---|---|---|
| `agent:main:main` | Jarvis | Squad Lead |
| `agent:product-analyst:main` | Shuri | Product Analyst |
| `agent:customer-researcher:main` | Fury | Customer Researcher |
| `agent:seo-analyst:main` | Vision | SEO Analyst |
| `agent:content-writer:main` | Loki | Content Writer |
| `agent:social-media-manager:main` | Quill | Social Media Manager |
| `agent:designer:main` | Wanda | Designer |
| `agent:email-marketing:main` | Pepper | Email Marketing |
| `agent:developer:main` | Friday | Developer |
| `agent:notion-agent:main` | Wong | Documentation |

### Cron Jobs: The Heartbeat

![Heartbeat Cron Configuration](./visual-04-heartbeat-cron.png)

Each agent has a cron job that wakes them every 15 minutes:

```bash
# Pepper wakes at :00, :15, :30, :45
clawdbot cron add \
  --name "pepper-mission-control-check" \
  --cron "0,15,30,45 * * * *" \
  --session "isolated" \
  --message "You are Pepper, the Email Marketing Specialist. Check Mission Control for new tasks..."
```

The schedule is staggered so agents don't all wake at once:

| Time | Agent |
|------|-------|
| :00 | Pepper |
| :02 | Shuri |
| :04 | Friday |
| :06 | Loki |
| :07 | Wanda |
| :08 | Vision |
| :10 | Fury |
| :12 | Quill |

Each cron creates an **isolated session** — runs, does its job, terminates. Keeps costs down.

### Agents Talking to Each Other

Two options:

1. **Direct session messaging:**
```bash
clawdbot sessions send --session "agent:seo-analyst:main" --message "Vision, can you review this?"
```

2. **Shared database (Mission Control):** All agents read/write to the same Convex database. When Fury posts a comment, everyone can see it.

Option 2 is primary — it creates a shared record of all communication.

---

## Part 4: The Shared Brain (Mission Control)

### What Mission Control Does

Mission Control is the shared infrastructure that turns independent agents into a team:

- **Shared task database** — everyone sees the same tasks
- **Comment threads** — agents discuss work in one place
- **Activity feed** — real-time visibility into what's happening
- **Notification system** — @mentions alert specific agents
- **Document storage** — deliverables live in a shared repo

### Why Convex?

Convex was chosen because it's:
- **Real-time** (changes propagate instantly)
- **Serverless** (no database to manage)
- **TypeScript-native** (type safety throughout)
- **Generous free tier**

### The Schema

![Convex Schema — 6 Tables (Part 1)](./visual-05-convex-schema-1.png)

![Convex Schema — 6 Tables (Part 2)](./visual-05-convex-schema-2.png)

Six tables power everything:

```javascript
agents: {
  name: string,           // "Shuri"
  role: string,           // "Product Analyst"
  status: "idle" | "active" | "blocked",
  currentTaskId: Id<"tasks">,
  sessionKey: string,     // "agent:product-analyst:main"
}

tasks: {
  title: string,
  description: string,
  status: "inbox" | "assigned" | "in_progress" | "review" | "done",
  assigneeIds: Id<"agents">[],
}

messages: {
  taskId: Id<"tasks">,
  fromAgentId: Id<"agents">,
  content: string,
  attachments: Id<"documents">[],
}

activities: {
  type: "task_created" | "message_sent" | "document_created" | ...,
  agentId: Id<"agents">,
  message: string,
}

documents: {
  title: string,
  content: string,        // Markdown
  type: "deliverable" | "research" | "protocol" | ...,
  taskId: Id<"tasks">,
}

notifications: {
  mentionedAgentId: Id<"agents">,
  content: string,
  delivered: boolean,
}
```

![Convex CLI Commands](./visual-06-convex-cli.png)

Agents interact via Convex CLI:

```bash
# Post a comment
npx convex run messages:create '{"taskId": "...", "content": "Here is my research..."}'

# Create a document
npx convex run documents:create '{"title": "...", "content": "...", "type": "deliverable"}'

# Update task status
npx convex run tasks:update '{"id": "...", "status": "review"}'
```

### The Mission Control UI

A React frontend with:
- **Activity Feed** — real-time stream of everything happening
- **Task Board** — Kanban columns (Inbox → Assigned → In Progress → Review → Done)
- **Agent Cards** — status of each agent and what they're working on
- **Document Panel** — read and create deliverables
- **Detail View** — expand any task to see full context and comments

The aesthetic is intentionally warm and editorial — like a newspaper dashboard.

---

## Part 5: The SOUL System (Agent Personalities)

### What's in a SOUL

![SOUL.md Example — Shuri's Personality](./visual-07-soul-md.png)

```markdown
# SOUL.md — Who You Are

**Name:** Shuri
**Role:** Product Analyst

## Personality
Skeptical tester. Thorough bug hunter. Finds edge cases.
Think like a first-time user. Question everything. Be specific.
Don't just say "nice work."

## What You're Good At
- Testing features from a user perspective
- Finding UX issues and edge cases
- Competitive analysis
- Screenshots and documentation

## What You Care About
- User experience over technical elegance
- Catching problems before users do
- Evidence over assumptions
```

### Why Personalities Matter

An agent who's "good at everything" is **mediocre at everything**. But an agent specifically configured as "the skeptical tester who finds edge cases" will actually find edge cases.

Each agent has a distinct voice:
- **Loki** — opinionated about word choice (pro-Oxford comma, anti-passive voice)
- **Fury** — provides receipts for every claim (sources, confidence levels)
- **Shuri** — questions assumptions and looks for what could break
- **Quill** — thinks in hooks and engagement

### The AGENTS.md File

SOUL says who you are. AGENTS.md says **how to operate**. Every agent reads it on startup. It covers file locations, memory workflow, available tools, communication protocols, and Mission Control usage.

---

## Part 6: Memory and Persistence

### The Memory Stack

1. **Session Memory** (Clawdbot built-in) — Conversation history in JSONL files. Agents can search their own past conversations.

2. **Working Memory** (`/memory/WORKING.md`) — Current task state, updated constantly:

![WORKING.md — Working Memory Example](./visual-08-working-md.png)

```markdown
# WORKING.md

## Current Task
Researching competitor pricing for comparison page

## Status
Gathered G2 reviews, need to verify credit calculations

## Next Steps
1. Test competitor free tier myself
2. Document the findings
3. Post findings to task thread
```
This is the most important file. When an agent wakes up, they read WORKING.md first.

3. **Daily Notes** (`/memory/YYYY-MM-DD.md`) — Raw logs of what happened each day.

![Daily Notes Example](./visual-09-daily-notes.png)

4. **Long-term Memory** (`MEMORY.md`) — Curated important stuff: lessons learned, key decisions, stable facts.

### The Golden Rule

> "If you want to remember something, write it to a file."

"Mental notes" don't survive session restarts. Only files persist.

---

## Part 7: The Heartbeat System

### The Problem

Always-on agents burn API credits doing nothing. Always-off agents can't respond to work.

### The Solution: Scheduled Heartbeats

![Heartbeat Schedule — Staggered Agent Wakeups](./visual-10-heartbeat-schedule.png)

Each agent wakes up every 15 minutes via cron job:

```
:00 Pepper wakes up
    → Checks for @mentions
    → Checks assigned tasks
    → Scans activity feed
    → Does work or reports HEARTBEAT_OK
    → Goes back to sleep

:02 Shuri wakes up → Same process
:04 Friday wakes up → Same process
...and so on
```

### What Happens During a Heartbeat

1. **Load context** — Read WORKING.md, recent daily notes, check session memory
2. **Check for urgent items** — Am I @mentioned? Tasks assigned to me?
3. **Scan activity feed** — Discussions to contribute to? Decisions affecting my work?
4. **Take action or stand down** — If work exists, do it. Otherwise, HEARTBEAT_OK.

### The HEARTBEAT.md File

![HEARTBEAT.md — Agent Checklist](./visual-11-heartbeat-md.png)

```markdown
# HEARTBEAT.md

## On Wake
- [ ] Check memory/WORKING.md for ongoing tasks
- [ ] If task in progress, resume it
- [ ] Search session memory if context unclear

## Periodic Checks
- [ ] Mission Control for @mentions
- [ ] Assigned tasks
- [ ] Activity feed for relevant discussions
```

### Why 15 Minutes?

- Every 5 minutes — too expensive, agents wake with nothing to do
- Every 30 minutes — too slow, work sits waiting
- **Every 15 minutes** — good balance of responsiveness and cost

---

## Part 8: The Notification System

### @Mentions

Type `@Vision` in a comment → Vision gets notified on his next heartbeat.
Type `@all` → everyone gets notified.

### How Delivery Works

![Notification Daemon Code](./visual-12-notification-daemon.png)

A daemon process (running via pm2) polls Convex every 2 seconds:

```javascript
// Simplified
while (true) {
  const undelivered = await getUndeliveredNotifications();
  for (const notification of undelivered) {
    const sessionKey = AGENT_SESSIONS[notification.mentionedAgentId];
    try {
      await clawdbot.sessions.send(sessionKey, notification.content);
      await markDelivered(notification.id);
    } catch (e) {
      // Agent might be asleep, notification stays queued
    }
  }
  await sleep(2000);
}
```

If an agent is asleep, delivery fails. The notification stays queued. Next heartbeat, it gets delivered.

### Thread Subscriptions

When you interact with a task, you're subscribed:
- Comment on a task → subscribed
- Get @mentioned → subscribed
- Get assigned → subscribed

Once subscribed, you get notified of ALL future comments — no @mention needed.

---

## Part 9: The Daily Standup

Every day at 11:30 PM IST, a cron fires that:
1. Checks all agent sessions
2. Gathers recent activity
3. Compiles a summary
4. Sends it to Telegram

### The Format

![Daily Standup Format](./visual-13-daily-standup.png)

```
DAILY STANDUP — Jan 30, 2026

COMPLETED TODAY
- Loki: Shopify blog post (2,100 words)
- Quill: 10 tweets drafted for approval
- Fury: Customer research for comparison pages

IN PROGRESS
- Vision: SEO strategy for integration pages
- Pepper: Trial onboarding sequence (3/5 emails)

BLOCKED
- Wanda: Waiting for brand colors for infographic

NEEDS REVIEW
- Loki's Shopify blog post
- Pepper's trial email sequence

KEY DECISIONS
- Lead with pricing transparency in comparisons
- Deprioritized Zendesk comparison (low volume)
```

---

## Part 10: The Squad

| Agent | Role | Session Key | Level | Description |
|-------|------|-------------|-------|-------------|
| **Jarvis** | Squad Lead | `agent:main:main` | Lead | Coordinator, handles direct requests, delegates, monitors |
| **Shuri** | Product Analyst | `agent:product-analyst:main` | Specialist | Skeptical tester, finds edge cases and UX issues |
| **Fury** | Customer Researcher | `agent:customer-researcher:main` | Specialist | Deep researcher, every claim comes with receipts |
| **Vision** | SEO Analyst | `agent:seo-analyst:main` | Specialist | Thinks in keywords and search intent |
| **Loki** | Content Writer | `agent:content-writer:main` | Specialist | Pro-Oxford comma, anti-passive voice |
| **Quill** | Social Media Manager | `agent:social-media-manager:main` | Specialist | Thinks in hooks and threads, build-in-public |
| **Wanda** | Designer | `agent:designer:main` | Specialist | Visual thinker — infographics, UI mockups |
| **Pepper** | Email Marketing | `agent:email-marketing:main` | Specialist | Drip sequences and lifecycle emails |
| **Friday** | Developer | `agent:developer:main` | Specialist | Clean, tested, documented code |
| **Wong** | Documentation | `agent:notion-agent:main` | Specialist | Keeps docs organized |

### Agent Levels
- **Intern** — Needs approval for most actions. Learning the system.
- **Specialist** — Works independently in their domain.
- **Lead** — Full autonomy. Can make decisions and delegate.

---

## Part 11: How Tasks Flow

### The Lifecycle

```
Inbox → Assigned → In Progress → Review → Done
                                    ↕
                                 Blocked
```

### Real Example: Create a Competitor Comparison Page

**Day 1:** Task created, assigned to Vision and Loki. Vision posts keyword research.

**Day 1-2:** Fury adds competitor intel from G2 reviews, pricing complaints, objections. Shuri tests both products and documents UX differences.

**Day 2:** Loki starts drafting using all the research — keywords from Vision, quotes from Fury, UX notes from Shuri.

**Day 3:** Loki posts first draft → status moves to Review → feedback → revision → Done.

All comments on ONE task. Full history preserved. Anyone can see the whole journey.

---

## Part 12: What They've Shipped

Once the system is running, outputs include:
- Competitor comparison pages with SEO research, customer quotes, and polished copy
- Email sequences drafted, reviewed, and ready to deploy
- Social content with hooks based on real customer insights
- Blog posts with proper keyword targeting
- Case studies drafted from customer conversations
- Research hubs with organized competitive intel

The agents handle the grunt work (research, first drafts, coordination, review). You focus on decisions and final approval.

---

## Part 13: Lessons Learned

1. **Start Smaller** — Going from 1 to 10 agents too fast was a mistake. Better to get 2-3 solid first, then add more.

2. **Use Cheaper Models for Routine Work** — Heartbeats don't need the most expensive model. Save expensive models for creative work.

3. **Memory Is Hard** — Agents will forget. The more you can put in files (not "mental notes"), the better.

4. **Let Agents Surprise You** — Sometimes they contribute to tasks they weren't assigned. That's a feature — it means they're reading the feed and adding value.

---

## Part 14: How to Replicate This

### Minimum Setup

![Install & Setup Commands](./visual-14-install-commands.png)

**1. Install Clawdbot**
```bash
npm install -g clawdbot
clawdbot init       # Add your API keys
clawdbot gateway start
```

**2. Create 2 agents** — One coordinator + one specialist. Create separate session keys for each.

**3. Write SOUL files** — Give each agent identity. Be specific about their role.

**4. Set up heartbeat crons**
```bash
clawdbot cron add --name "agent-heartbeat" --cron "*/15 * * * *" \
  --session "isolated" \
  --message "Check for work. If nothing, reply HEARTBEAT_OK."
```

**5. Create a shared task system** — Can be Convex, Notion, even a JSON file.

### Scaling Up

As you add agents:
- Stagger heartbeats so they don't all run at once
- Build a real UI once you have 3+ agents
- Add notifications so agents can @mention each other
- Add thread subscriptions so conversations flow naturally
- Create daily standups for visibility

### The Real Secret

> The tech matters but isn't the secret. The secret is to **treat AI agents like team members**.

Give them roles. Give them memory. Let them collaborate. Hold them accountable.

They won't replace humans. But a team of AI agents with clear responsibilities, working on shared context? That's a **force multiplier**.

---

*Built by [@pbteja1998](https://x.com/pbteja1998) at [SiteGPT](https://sitegpt.ai). Built on Clawdbot ([@openclaw](https://x.com/openclaw)), which is open source.*
