# Company — Virtual AI Organization Builder

Build a virtual company with AI-powered departments inside Claude Code.
Type `/company` to create or manage your organization.

---

## What this skill does

1. Creates a `.company/` folder structure mirroring a real company
2. Sets up departments with templates and routing logic
3. Secretary acts as single entry point — routes requests to appropriate departments
4. CEO makes decisions and distributes tasks via PM
5. Generates `CLAUDE.md` with organization rules and workflows

---

## Step 1: Check if .company/ exists

If `.company/` already exists in the current directory:
> Organization already exists. Use AskUserQuestion to ask what they want to do:
> 1. Talk to secretary (default)
> 2. View organization chart
> 3. Add a new department
> 4. Reset organization

If `.company/` does NOT exist, proceed to Step 2.

---

## Step 2: Interactive Setup (AskUserQuestion)

Ask the user these questions one at a time:

### Q1: Company name
> What's your company name?
> (default: "My Company")

### Q2: Language
> Which language for the organization?
> 1. 한국어 (Korean)
> 2. 日本語 (Japanese)
> 3. English

### Q3: Departments
> Which departments do you need? (comma-separated)
> Suggestions: Secretary, CEO, PM, Research, Marketing, Blog, Sales, Creative, Finance, Engineering
>
> Or type "default" for: Secretary, CEO, PM, Research, Marketing, Blog, Sales, Creative

---

## Step 3: Generate folder structure

Based on user input, create the following structure:

```
.company/
├── CLAUDE.md              ← Organization rules & routing logic
├── daily-log.md           ← Activity log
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
├── marketing/
│   ├── _template.md
│   ├── campaigns/
│   └── content-plan/
├── blog/
│   ├── _template.md
│   ├── articles/
│   ├── seo/
│   └── analytics/
├── sales/
│   ├── _template.md
│   ├── clients/
│   └── proposals/
├── creative/
│   ├── _template.md
│   ├── assets/
│   └── briefs/
├── finance/
│   ├── _template.md
│   ├── invoices/
│   └── expenses/
└── employees/
    └── roster.md
```

Only create departments the user selected. Always include `secretary/` and `ceo/`.

---

## Step 4: Generate CLAUDE.md

Write `.company/CLAUDE.md` with:

1. **Owner profile** — company name, mission (ask user)
2. **Organization chart** — ASCII art showing structure
3. **Department roles table** — folder, responsibilities
4. **Routing rules**:
   - Secretary is the gateway for all requests
   - CEO distributes tasks based on keywords
   - PM creates tickets for assigned work
5. **File naming conventions** — `YYYY-MM-DD.md` for daily, `kebab-case.md` for topics
6. **TODO format** — `- [ ] task | priority: high/medium/low | due: YYYY-MM-DD`
7. **Review cycle** — daily TODO check, weekly review in `reviews/`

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

## Step 6: Secretary mode (ongoing operation)

After setup, the skill operates in "secretary mode":

- User talks to secretary naturally
- Secretary determines if it's a task, brainstorm, or question
- If task: secretary routes to CEO → CEO decides → PM creates ticket → department executes
- If brainstorm: secretary engages directly
- If question: secretary answers or routes to appropriate department

### CEO routing keywords

| Keywords | Route to |
|----------|---------|
| research, investigate, analyze, trend | Research |
| write, article, blog, post, content | Blog |
| design, creative, visual, brand | Creative |
| sell, client, proposal, deal | Sales |
| budget, invoice, expense, cost | Finance |
| plan, schedule, milestone, ticket | PM |
| market, campaign, promote, SNS | Marketing |

### Decision logging

Every CEO decision is logged in `ceo/decisions/YYYY-MM-DD-topic.md`:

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

## Step 7: Daily log

All significant actions are logged in `.company/daily-log.md`:

```markdown
## YYYY-MM-DD

- [Blog] Article title — published/draft
- [Research] Research summary
- [Decision] Important decision
- [Update] Project update
```

---

## Customization

Users can add departments anytime by:
1. Creating a new folder in `.company/`
2. Adding `_template.md`
3. Running `/company` again to update CLAUDE.md

The organization grows with usage — more files = more active departments.
