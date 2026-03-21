# Department Reference

## Mandatory departments (always included)

| Department | Folder | Role | Has CLAUDE.md |
|-----------|--------|------|:---:|
| Secretary | secretary/ | Gateway for all requests. Listens, organizes, routes to CEO. | Yes |
| CEO | ceo/ | Strategic decisions. Always sends to Research first. | Yes |
| PM | pm/ | Task distribution. Creates tickets, dispatches agent teams. | Yes |
| Research | research/ | Intelligence gathering before CEO decisions. | Yes |

## Selectable departments

| # | Department | Folder | Role | Linked Skills |
|---|-----------|--------|------|--------------|
| 1 | Research | research/ | Market research, competitor analysis, trend tracking. | research/deep-research, research/market-research, research/exa-search |
| 2 | Marketing | marketing/ | SNS strategy, campaigns, content distribution. | content/content-engine, content/crosspost, content/x-api |
| 3 | Sales | sales/ | Client management, proposals, deal pipeline. | business/investor-outreach, business/investor-materials |
| 4 | Creative | creative/ | Design assets, brand materials, creative briefs. | content/fal-ai-media, content/video-editing, frontend/frontend-slides |
| 5 | Finance | finance/ | Invoices, expenses, revenue tracking. | — |
| 6 | Engineering | engineering/ | Code development, technical documentation. | frontend/*, backend/*, devops/*, testing/*, standards/* |
| 7 | Content | content/ | Video production, multi-platform content. | content/video-editing, content/videodb, content/fal-ai-media |
| 8 | Business | business/ | Business development, investor relations, partnerships. | business/investor-materials, business/visa-doc-translate |

## Department file structure

Each department has:
- `CLAUDE.md` — Department role, available skills, output rules, quality standards
- `_template.md` — File template for new documents
- Subdirectories for organizing work

### Why each department has CLAUDE.md

When PM dispatches an agent team, the agent reads its department's CLAUDE.md to understand:
- What its role and responsibilities are
- Which skills it can use
- Where and how to save output
- Quality standards to follow

This makes each agent team self-contained and autonomous.

### Subdirectories

| Department | Subdirectories |
|-----------|---------------|
| secretary | inbox/, todos/, notes/ |
| ceo | decisions/ |
| pm | projects/, tickets/ |
| research | trends/, topics/ |
| marketing | campaigns/, content-plan/ |
| sales | clients/, proposals/ |
| creative | assets/, briefs/ |
| finance | invoices/, expenses/ |
| engineering | docs/, specs/ |
| content | videos/, scripts/, assets/ |
| business | pitches/, partnerships/ |

## Adding custom departments

Create a folder in `.company/` with:
1. `CLAUDE.md` — role, available skills, output format
2. `_template.md` — file template
3. Relevant subdirectories

The system automatically recognizes new folders as departments.

## Agent team execution

When PM routes a task to multiple departments, each department runs as a separate **agent team** in parallel. Each team reads its own CLAUDE.md for autonomous operation. PM consolidates results after all teams complete.
