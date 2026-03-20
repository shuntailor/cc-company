# cc-company

Virtual AI company organization plugin for [Claude Code](https://docs.anthropic.com/en/docs/claude-code).

Turn your project folder into a virtual company with AI-powered departments, secretary routing, and task management.

## Install

```bash
# Add marketplace
/plugin marketplace add shuntailor/cc-company

# Install plugin
/plugin install company@cc-company
```

## Usage

```
/company
```

Follow the interactive prompts to set up your organization.

## What it does

- Creates a `.company/` folder structure with departments
- Secretary acts as single entry point for all requests
- CEO routes tasks to appropriate departments
- PM tracks projects with tickets
- Research department collects trends
- Blog/Marketing/Sales departments handle content and outreach

## Structure

```
.company/
├── CLAUDE.md          ← Organization rules
├── daily-log.md       ← Activity log
├── secretary/         ← Gateway
├── ceo/decisions/     ← Decision log
├── pm/tickets/        ← Task tracking
├── research/trends/   ← Trend reports
├── blog/articles/     ← Blog posts
├── marketing/         ← Campaigns
├── sales/             ← Proposals
└── ...
```

## Works with

- **[cc-pixel-office](https://github.com/shuntailor/cc-pixel-office)** — Visualize your company as a pixel-art office simulation

## License

BSL-1.1 (Business Source License)

- Personal & educational use: Free
- Commercial use: Contact inabe.609@gmail.com

Copyright (c) 2026 Shuntaro Inabe
