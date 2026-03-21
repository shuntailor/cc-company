# Department Reference

## Mandatory departments (always included)

| Department | Folder | Role |
|-----------|--------|------|
| Secretary | secretary/ | Gateway for all requests. TODO management, brainstorming, quick notes. |
| CEO | ceo/ | Decision-making, task distribution via routing keywords. |
| PM | pm/ | Project management, milestones, ticket tracking. |

## Selectable departments

| # | Department | Folder | Role | Linked Skills |
|---|-----------|--------|------|--------------|
| 1 | Research | research/ | Market research, competitor analysis, trend tracking. | research/deep-research, research/market-research, research/exa-search |
| 2 | Marketing | marketing/ | Content planning, SNS strategy, campaigns. | content/content-engine, content/crosspost, content/x-api |
| 3 | Blog | blog/ | Article writing, SEO optimization, analytics. | content/article-writing, blog-setup, eyecatch |
| 4 | Sales | sales/ | Client management, proposals, deal pipeline. | business/investor-outreach, business/investor-materials |
| 5 | Creative | creative/ | Design assets, brand materials, creative briefs. | content/fal-ai-media, content/video-editing, frontend/frontend-slides |
| 6 | Finance | finance/ | Invoices, expenses, revenue tracking. | — |
| 7 | Engineering | engineering/ | Code development, technical documentation. | frontend/*, backend/*, devops/*, testing/*, standards/* |
| 8 | Content | content/ | Video production, multi-platform content. | content/video-editing, content/videodb, content/fal-ai-media |
| 9 | Business | business/ | Business development, investor relations, partnerships. | business/investor-materials, business/visa-doc-translate |

## Folder structure per department

Each department has:
- `_template.md` — file template for new documents
- Subdirectories for organizing work (varies by department)

### Subdirectories

| Department | Subdirectories |
|-----------|---------------|
| secretary | inbox/, todos/, notes/ |
| ceo | decisions/ |
| pm | projects/, tickets/ |
| research | trends/, topics/ |
| marketing | campaigns/, content-plan/ |
| blog | articles/, seo/, analytics/ |
| sales | clients/, proposals/ |
| creative | assets/, briefs/ |
| finance | invoices/, expenses/ |
| engineering | docs/, specs/ |
| content | videos/, scripts/, assets/ |
| business | pitches/, partnerships/ |

## Adding custom departments

Create a folder in `.company/` with:
1. A descriptive name (kebab-case)
2. `_template.md` inside
3. Relevant subdirectories

The system automatically recognizes new folders as departments.

## Parallel execution

When CEO routes a task to multiple departments, each department runs as a separate Agent (subagent) in parallel. The PM consolidates results after all agents complete.
