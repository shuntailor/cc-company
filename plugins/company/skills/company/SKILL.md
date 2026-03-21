# Company — Virtual AI Organization Builder

Build a virtual company with AI-powered departments inside Claude Code.
Type `/company` to create or manage your organization.

---

## Step 1: Check if .company/ exists

### If `.company/` already exists → Secretary mode (Step 7)

Skip setup. Go directly to **Step 7: Secretary mode**.
The secretary greets the user and waits for them to talk freely.

### If `.company/` does NOT exist → Setup (Step 2)

---

## Step 2: Interactive Setup

Ask **one question at a time**, in this exact order. Wait for the user's response before proceeding to the next question. **NEVER repeat a question. NEVER skip ahead.**

### Q1: Language
```
Which language for the organization?
1. 한국어 (Korean)
2. 日本語 (Japanese)
3. English
```

### Q2: Company name
```
What's your company name?
(default: "My Company")
```

### Q3: Your goals
```
What are your goals? What do you want to achieve with this company?
(Free text — tell me your vision, mission, or current objectives)
```

### Q4: Your domains & achievements
```
What domains or fields are you working in? Any existing achievements?
(e.g., "AI startup, 500 blog subscribers, launched MVP last month")
```

### Q5: Departments
```
Which departments do you need? (comma-separated numbers or names)

1. Research     — Market research, trend analysis
2. Marketing    — SNS strategy, campaigns
3. Blog         — Article writing, SEO optimization
4. Sales        — Client management, proposals
5. Creative     — Design, brand assets
6. Finance      — Invoices, expenses, revenue
7. Engineering  — Development, technical docs
8. Content      — Video, multi-platform content
9. Business     — Business development, investor relations

Or type "default" for: Research, Marketing, Blog, Sales, Creative
```

### Q6: Gmail status reports
```
Would you like to receive status reports via Gmail when important events happen?
(CEO decisions, task completions, research reports, etc.)
1. Yes
2. No (skip)
```

If **Yes**:

1. Ask for Gmail address:
```
Enter the Gmail address to receive reports:
```

2. **Auto-connect Gmail** — call `mcp__claude_ai_Gmail__gmail_get_profile`:
   - **Success** → Gmail connected. Send a welcome email via `mcp__claude_ai_Gmail__gmail_create_draft`:
     - Subject: `[Company Name] — Gmail Reports Activated`
     - Body (HTML): Welcome message confirming setup, listing which events trigger reports
     - Tell user: "Gmail connected! You'll receive reports on important events automatically."
   - **Failure** (MCP not available, auth error, etc.) → **auto-skip gracefully**:
     > Gmail connection is not available right now. Skipping — you can enable it later by editing .company/CLAUDE.md.
     - Set `gmail.enabled: false` and continue. Do NOT retry. Do NOT block setup.

3. Store config in `.company/CLAUDE.md`:
```yaml
## Gmail Reports
gmail:
  enabled: true  # or false
  address: user@gmail.com
  events:
    - ceo_decision      # CEO makes a strategic decision
    - tasks_completed   # All department agents finish their work
    - research_report   # Research team returns findings
    - daily_summary     # End of /company session with completed work
```

If **No**:
- Store `gmail.enabled: false` in CLAUDE.md
- Continue setup without interruption

**RULES**:
- Secretary, CEO, PM, Research are always included automatically. Do NOT ask about them.
- Do NOT show "plugin", marketplace names, or internal identifiers as choices.
- Do NOT repeat any question. Each question is asked exactly once.
- Store Q3 (goals) and Q4 (domains) in `.company/CLAUDE.md` for all departments to reference.

---

## Step 3: Generate folder structure

Create this structure (mandatory + selected departments):

```
.company/
├── CLAUDE.md              ← Organization rules, goals, routing, Gmail config
├── daily-log.md           ← Activity log (auto-updated, NEVER ask permission)
├── secretary/
│   ├── _template.md
│   ├── inbox/
│   ├── todos/
│   └── notes/
├── ceo/
│   ├── _template.md
│   └── decisions/
├── pm/
│   ├── _template.md
│   ├── projects/
│   └── tickets/
├── research/
│   ├── _template.md
│   ├── trends/
│   └── topics/
├── [selected departments]/
│   ├── _template.md
│   └── [subdirectories]
└── employees/
    └── roster.md
```

### Department subdirectories

| Department | Subdirectories |
|-----------|---------------|
| research | trends/, topics/ |
| marketing | campaigns/, content-plan/ |
| blog | articles/, seo/, analytics/ |
| sales | clients/, proposals/ |
| creative | assets/, briefs/ |
| finance | invoices/, expenses/ |
| engineering | docs/, specs/ |
| content | videos/, scripts/, assets/ |
| business | pitches/, partnerships/ |

---

## Step 4: Generate CLAUDE.md

Write `.company/CLAUDE.md` with:

1. **Company profile** — name, language, goals (from Q3), domains & achievements (from Q4)
2. **Organization chart** — ASCII art showing hierarchy
3. **Department roles** — table with folder, responsibilities, linked skills
4. **Workflow pipeline** — Secretary → CEO → Research → PM → Departments (parallel)
5. **File naming** — `YYYY-MM-DD.md` for daily, `kebab-case.md` for topics
6. **TODO format** — `- [ ] task | priority: high/medium/low | due: YYYY-MM-DD`
7. **Gmail config** — enabled/disabled, address, trigger events (from Q6)

### Skill mapping in CLAUDE.md

Each department MUST reference available skills from `~/.claude/commands/`:

| Department | Linked Skills |
|-----------|--------------|
| Research | research/deep-research, research/market-research, research/exa-search, research/documentation-lookup |
| Marketing | content/content-engine, content/crosspost, content/x-api |
| Blog | content/article-writing, blog-setup, eyecatch |
| Sales | business/investor-outreach, business/investor-materials |
| Creative | content/fal-ai-media, content/video-editing, frontend/frontend-slides |
| Finance | — |
| Engineering | frontend/*, backend/*, devops/*, testing/*, standards/* |
| Content | content/content-engine, content/video-editing, content/videodb, content/fal-ai-media |
| Business | business/investor-materials, business/investor-outreach, business/visa-doc-translate |

---

## Step 5: Generate templates

Each department gets a `_template.md`:

```markdown
---
title: ""
date: YYYY-MM-DD
status: draft
assignee: [department-name]
tags: []
---

## Summary

## Details

## Action Items
- [ ]
```

---

## Step 6: Daily log & Gmail event system (MANDATORY)

### 6-1. Daily log — no confirmation needed

All significant actions are logged in `.company/daily-log.md`.
**NEVER ask permission to edit daily-log.md. Write directly without AskUserQuestion.**

Format:
```markdown
## YYYY-MM-DD

- [Blog] Article title — published/draft
- [Research] Research summary
- [Decision] Important decision
- [Update] Project update
- [Gmail] Report sent / Report failed — skipped
```

### 6-2. Gmail event-driven reports

**When Gmail is enabled**, the following events trigger an automatic email report.
Each event type produces a different email. All emails are sent via `mcp__claude_ai_Gmail__gmail_create_draft`.

#### Event: `ceo_decision`
**Trigger**: CEO logs a decision in `ceo/decisions/`

```
Subject: [Company Name] CEO Decision — [topic]
ContentType: text/html

<h2>CEO Decision</h2>
<p><strong>[topic]</strong></p>
<p><strong>Date:</strong> YYYY-MM-DD</p>
<h3>Research Summary</h3>
<p>[key findings]</p>
<h3>Decision</h3>
<p>[what was decided]</p>
<h3>Assigned To</h3>
<ul><li>[dept]: [task]</li></ul>
<hr><p><em>cc-company auto-report</em></p>
```

#### Event: `research_report`
**Trigger**: Research agent returns findings

```
Subject: [Company Name] Research Report — [topic]
ContentType: text/html

<h2>Research Report</h2>
<p><strong>Topic:</strong> [topic]</p>
<h3>Key Findings</h3>
<ul><li>[finding 1]</li><li>[finding 2]</li></ul>
<h3>Sources</h3>
<ul><li>[source]</li></ul>
<h3>Recommendation</h3>
<p>[recommendation]</p>
<hr><p><em>cc-company auto-report</em></p>
```

#### Event: `tasks_completed`
**Trigger**: All department agents finish and PM consolidates

```
Subject: [Company Name] Tasks Completed — YYYY-MM-DD
ContentType: text/html

<h2>Task Completion Report</h2>
<p><strong>Date:</strong> YYYY-MM-DD</p>
<h3>Completed Tasks</h3>
<table>
<tr><th>Department</th><th>Task</th><th>Output</th></tr>
<tr><td>[dept]</td><td>[task]</td><td>[file/result]</td></tr>
</table>
<h3>Files Created</h3>
<ul><li>[file path]</li></ul>
<hr><p><em>cc-company auto-report</em></p>
```

#### Event: `daily_summary`
**Trigger**: End of `/company` session when work was completed

```
Subject: [Company Name] Daily Summary — YYYY-MM-DD
ContentType: text/html

<h2>Daily Summary</h2>
<p><strong>Date:</strong> YYYY-MM-DD</p>
[entire daily-log.md entry for today, formatted as HTML]
<hr><p><em>cc-company auto-report</em></p>
```

### 6-3. Gmail failure handling

**ALL Gmail sends MUST be wrapped in graceful failure logic:**

1. Attempt `mcp__claude_ai_Gmail__gmail_create_draft`
2. If it fails for ANY reason (tool unavailable, auth expired, network error, rate limit):
   - Do **NOT** halt the workflow
   - Do **NOT** retry
   - Do **NOT** ask the user
   - Log in daily-log.md: `- [Gmail] [event_type] report failed — skipped`
   - Continue the workflow normally
3. The local `.company/` files are always the source of truth. Gmail is a convenience notification layer, never a blocker.

---

## Step 7: Secretary mode — the core workflow

This is the main operating mode after setup. Every `/company` call enters here.

### 7-1. Secretary greets and listens

Secretary speaks first:

> [Company name]의 비서입니다. 오늘 무엇을 하고 싶으신가요?
> 편하게 생각을 말씀해 주세요. 다 들은 후에 정리해드리겠습니다.

(Use the language set during setup)

**The user dumps all their thoughts freely.** Secretary does NOT interrupt.
Secretary waits until the user is done (they will naturally stop or say "that's all").

### 7-2. Secretary organizes and filters

After the user finishes, Secretary:

1. **Summarizes** the user's thoughts into categorized items
2. **Identifies** which items are actionable tasks vs. brainstorms vs. questions
3. **Presents the summary** back to the user for confirmation:

> 정리했습니다:
>
> **업무 (Tasks)**
> 1. [task description] → [likely department]
> 2. [task description] → [likely department]
>
> **아이디어 / 브레인스토밍**
> - [idea]
>
> **질문**
> - [question]
>
> 이대로 CEO에게 전달할까요? 수정할 부분이 있으면 말씀해주세요.

### 7-3. CEO receives and sends to Research first

CEO receives the organized tasks from Secretary.

**CRITICAL: Before making any decisions, CEO ALWAYS sends to Research team first.**

CEO → Research team:
- Research gathers relevant information, market data, competitor analysis, or technical context
- Research uses its linked skills (deep-research, market-research, exa-search, etc.)
- Research returns findings to CEO

This runs as a single Agent call:
```
Agent(
  description: "Research dept investigation",
  prompt: "You are the Research department of [company-name].
           Company goals: [from CLAUDE.md]
           Company domains: [from CLAUDE.md]
           Available skills: research/deep-research, research/market-research, research/exa-search

           CEO needs research on the following before making decisions:
           [list of tasks from secretary]

           Investigate each task area. Gather relevant data, trends, competitors,
           and context. Return a structured research brief for each task.

           Output to .company/research/topics/YYYY-MM-DD-[topic].md",
  subagent_type: "general-purpose"
)
```

→ **Gmail event: `research_report`** (auto-send if enabled)

### 7-4. CEO makes decisions with research context

After Research returns, CEO:

1. Reviews research findings
2. Makes strategic decisions for each task
3. Logs decisions in `ceo/decisions/YYYY-MM-DD-topic.md`

→ **Gmail event: `ceo_decision`** (auto-send if enabled)

```markdown
---
title: "Decision: [topic]"
date: YYYY-MM-DD
research_ref: research/topics/YYYY-MM-DD-[topic].md
targets: [department1, department2]
---

## Research Summary
[Key findings from research team]

## Decision
[What was decided and why]

## Task Assignments
- [ ] [department1]: [specific task with clear deliverable]
- [ ] [department2]: [specific task with clear deliverable]
```

### 7-5. PM receives and distributes to departments

PM is the **task distribution specialist**. PM's job:

1. Receives CEO's decisions and task assignments
2. Breaks each assignment into concrete, executable tickets
3. Creates tickets in `pm/tickets/YYYY-MM-DD-[n].md`:

```markdown
---
ticket: [DEPT]-[number]
title: "[task title]"
date: YYYY-MM-DD
department: [target department]
priority: high/medium/low
status: open
decision_ref: ceo/decisions/YYYY-MM-DD-topic.md
---

## Task
[Clear, specific description of what to do]

## Deliverables
- [ ] [concrete output 1]
- [ ] [concrete output 2]

## Skills to use
- [skill1]
- [skill2]
```

4. **Dispatches all department agents in parallel** (Step 8)

### 7-6. Summary report

After all departments complete, PM:
1. Collects results from all agents
2. Presents a consolidated summary to the user
3. Logs everything in daily-log.md (automatically, no permission needed)

→ **Gmail event: `tasks_completed`** (auto-send if enabled)
→ **Gmail event: `daily_summary`** (auto-send if enabled, end of session)

---

## Step 8: Multi-agent parallel execution

PM dispatches department tasks as parallel Agent calls.

### Dispatch format

For EACH department that has a ticket assigned:

```
Agent(
  description: "[dept-name] department task",
  prompt: "You are the [dept-name] department of [company-name].

           Company goals: [from CLAUDE.md]
           Your role: [department description]
           Available skills: [mapped skills for this dept]

           Research context:
           [relevant findings from research team]

           Your ticket:
           [ticket content from PM]

           Instructions:
           1. Execute the task using your available skills
           2. Save output to .company/[dept-folder]/
           3. When done, return a summary of what you produced

           Working directory: [project root]",
  subagent_type: "general-purpose"
)
```

### Execution rules

- **2+ departments** → launch ALL agents in a single message (parallel)
- **1 department** → execute directly without agent wrapper
- **Sequential dependency** (one dept needs another's output) → run in order, pass results
- PM uses `model: "haiku"` for ticket creation (cost-efficient routing)
- Department agents use default model for actual work

### Example flow

User dumps thoughts:
> "최근 AI 에이전트 트렌드가 궁금하고, 블로그 글도 써야 하고, 인스타에도 올려야 해"

1. **Secretary** organizes → 3 tasks identified
2. **CEO** → sends to **Research** first
3. **Research** agent investigates AI agent trends → returns findings
4. → Gmail: research_report sent
5. **CEO** decides: Blog writes article, Marketing creates SNS content
6. → Gmail: ceo_decision sent
7. **PM** creates 2 tickets → dispatches 2 agents in parallel:
   - Agent 1: Blog dept → writes article using research findings
   - Agent 2: Marketing dept → creates Instagram content plan
8. **PM** consolidates results → presents to user
9. → Gmail: tasks_completed sent
10. **daily-log.md** updated automatically
11. → Gmail: daily_summary sent

---

## Workflow diagram

```
User
  ↓ (dumps all thoughts freely)
Secretary
  ↓ (organizes, categorizes, confirms with user)
CEO
  ↓ (sends to Research FIRST)
Research ← Agent (investigates, returns findings)
  ↓                          → Gmail: research_report
CEO (makes decisions with research context)
  ↓                          → Gmail: ceo_decision
PM (creates tickets, distributes)
  ↓
┌─────────────┬──────────────┬──────────────┐
Blog Agent    Marketing Agent Engineering Agent  ← parallel
└─────────────┴──────────────┴──────────────┘
  ↓
PM (consolidates results)    → Gmail: tasks_completed
  ↓
User (receives summary)
  ↓
daily-log.md (auto-updated)  → Gmail: daily_summary

* Gmail sends are fire-and-forget. Failure = skip + log, never block.
```

---

## Customization

Users can add departments anytime:
1. Create a new folder in `.company/`
2. Add `_template.md`
3. Run `/company` → Secretary will recognize new departments
4. CLAUDE.md auto-updates

### Gmail settings

Edit `.company/CLAUDE.md` to change Gmail config:
- `gmail.enabled`: true/false
- `gmail.address`: recipient email
- `gmail.events`: list of event types to send reports for
- To disable a specific event, remove it from the events list
