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
├── CLAUDE.md              ← Organization rules, goals, routing logic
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

## Step 6: Daily log (MANDATORY — no confirmation needed)

All significant actions are logged in `.company/daily-log.md`.
**NEVER ask permission to edit daily-log.md. Write directly without AskUserQuestion.**

Format:
```markdown
## YYYY-MM-DD

- [Blog] Article title — published/draft
- [Research] Research summary
- [Decision] Important decision
- [Update] Project update
```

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

### 7-4. CEO makes decisions with research context

After Research returns, CEO:

1. Reviews research findings
2. Makes strategic decisions for each task
3. Logs decisions in `ceo/decisions/YYYY-MM-DD-topic.md`:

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
4. **CEO** decides: Blog writes article, Marketing creates SNS content
5. **PM** creates 2 tickets → dispatches 2 agents in parallel:
   - Agent 1: Blog dept → writes article using research findings
   - Agent 2: Marketing dept → creates Instagram content plan
6. **PM** consolidates results → presents to user
7. **daily-log.md** updated automatically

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
  ↓
CEO (makes decisions with research context)
  ↓
PM (creates tickets, distributes)
  ↓
┌─────────────┬──────────────┬──────────────┐
Blog Agent    Marketing Agent Engineering Agent  ← parallel
└─────────────┴──────────────┴──────────────┘
  ↓
PM (consolidates results)
  ↓
User (receives summary)
  ↓
daily-log.md (auto-updated)
```

---

## Customization

Users can add departments anytime:
1. Create a new folder in `.company/`
2. Add `_template.md`
3. Run `/company` → Secretary will recognize new departments
4. CLAUDE.md auto-updates
