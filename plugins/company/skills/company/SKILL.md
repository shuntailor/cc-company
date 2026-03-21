# Company — Virtual AI Organization Builder

Build a virtual company with AI-powered departments inside Claude Code.
Type `/company` to create or manage your organization.

---

## Step 1: Check if .company/ exists

If `.company/` already exists in the current directory:

Use AskUserQuestion to ask:
> 🏢 Organization already exists. What would you like to do?
> 1. Talk to secretary (default)
> 2. View organization chart
> 3. Add a new department
> 4. Run department task (parallel agents)
> 5. Reset organization

If `.company/` does NOT exist, proceed to Step 2.

---

## Step 2: Interactive Setup

Ask **one question at a time**, in this exact order. Wait for user response before proceeding.

### Q1: Company name
```
What's your company name?
(default: "My Company")
```

### Q2: Language
```
Which language for the organization?
1. 한국어 (Korean)
2. 日本語 (Japanese)
3. English
```

### Q3: Departments
```
Which departments do you need? (comma-separated numbers or names)

1. Research     — 市場調査・トレンド分析
2. Marketing    — SNS戦略・キャンペーン
3. Blog         — 記事執筆・SEO最適化
4. Sales        — 顧客管理・提案書
5. Creative     — デザイン・ブランド素材
6. Finance      — 請求・経費・収益管理
7. Engineering  — 開発・技術文書
8. Content      — 動画・コンテンツ制作
9. Business     — 事業開発・投資家対応

Or type "default" for: Research, Marketing, Blog, Sales, Creative
```

**IMPORTANT**:
- Secretary, CEO, PM are always included automatically. Do NOT ask about them.
- Do NOT show "plugin", marketplace names, or internal identifiers as choices.
- Do NOT repeat any question. Each question is asked exactly once.

---

## Step 3: Generate folder structure

Create the following structure (only selected departments + mandatory ones):

```
.company/
├── CLAUDE.md              ← Organization rules & routing logic
├── daily-log.md           ← Activity log (auto-updated, never ask permission)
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
├── [selected departments]/
│   ├── _template.md
│   └── [subdirectories per department]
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

1. **Company profile** — name, selected language
2. **Organization chart** — ASCII art
3. **Department roles** — table with folder, responsibilities, linked skills
4. **Routing rules** — Secretary → CEO → PM → Department
5. **File naming** — `YYYY-MM-DD.md` for daily, `kebab-case.md` for topics
6. **TODO format** — `- [ ] task | priority: high/medium/low | due: YYYY-MM-DD`

### Skill mapping in CLAUDE.md

Each department MUST reference available skills from the user's installed commands.
Scan `~/.claude/commands/` and map skills to departments:

| Department | Linked Skills (from ~/.claude/commands/) |
|-----------|----------------------------------------|
| Research | research/deep-research, research/market-research, research/exa-search, research/documentation-lookup |
| Marketing | content/content-engine, content/crosspost, content/x-api |
| Blog | content/article-writing, blog-setup, eyecatch |
| Sales | business/investor-outreach, business/investor-materials |
| Creative | content/fal-ai-media, content/video-editing, frontend/frontend-slides |
| Finance | — |
| Engineering | frontend/*, backend/*, devops/*, testing/*, standards/* |
| Content | content/content-engine, content/video-editing, content/videodb, content/fal-ai-media |
| Business | business/investor-materials, business/investor-outreach, business/visa-doc-translate |

Include this mapping in the generated CLAUDE.md so each department knows which skills to invoke.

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

## Step 7: Secretary mode (ongoing operation)

After setup, operate in "secretary mode":

- User talks to secretary naturally
- Secretary determines: task, brainstorm, or question
- **Task**: Secretary → CEO decides → PM creates ticket → Department executes
- **Brainstorm**: Secretary engages directly
- **Question**: Secretary answers or routes to department

### CEO routing keywords

| Keywords | Route to |
|----------|---------|
| research, investigate, analyze, trend, 調査, 분석 | Research |
| write, article, blog, post, 記事, 블로그 | Blog |
| design, creative, visual, brand, デザイン | Creative |
| sell, client, proposal, deal, 営業, 영업 | Sales |
| budget, invoice, expense, cost, 経費, 비용 | Finance |
| plan, schedule, milestone, ticket, 計画, 일정 | PM |
| market, campaign, promote, SNS, マーケ, 마케팅 | Marketing |
| code, develop, build, deploy, 開発, 개발 | Engineering |
| video, content, media, 動画, 콘텐츠 | Content |
| pitch, partnership, investor, 事業, 사업 | Business |

### Decision logging

Every CEO decision → `ceo/decisions/YYYY-MM-DD-topic.md`:

```markdown
---
title: "Decision: [topic]"
date: YYYY-MM-DD
targets: [department1, department2]
---

## Decision
[What was decided]

## Reason
[Why]

## Action items
- [ ] [department1]: [task]
- [ ] [department2]: [task]
```

---

## Step 8: Parallel department execution (Subagent mode)

When a task involves **multiple departments**, use the Agent tool to run them in parallel.

### How to dispatch

When CEO routes a task to 2+ departments, launch each as a separate Agent:

```
For each target department:
  Agent(
    description: "[dept-name] department task",
    prompt: "You are the [dept-name] department of [company-name].
             Your role: [department role from CLAUDE.md]
             Available skills: [mapped skills for this dept]

             Task: [specific task assigned by CEO]

             Working directory: [project root]
             Output your results to .company/[dept-folder]/

             When done, summarize what you produced.",
    subagent_type: "general-purpose"
  )
```

### When to use parallel agents

- CEO assigns work to 2+ departments → parallel
- Single department task → execute directly (no agent needed)
- Cross-department review → sequential (one produces, another reviews)

### Example

User: "New product launch — research the market, write a blog post, and create social content"

CEO routes to: Research, Blog, Marketing → launch 3 agents in parallel:
1. Agent: Research dept → market analysis
2. Agent: Blog dept → article draft
3. Agent: Marketing dept → SNS content plan

After all agents complete, PM consolidates results into a ticket summary.

---

## Customization

Users can add departments anytime:
1. Create a new folder in `.company/`
2. Add `_template.md`
3. Run `/company` → select "Add a new department"
4. CLAUDE.md auto-updates with new department
