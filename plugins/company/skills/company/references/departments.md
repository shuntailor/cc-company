# Department Reference

## Default departments

| Department | Folder | Role |
|-----------|--------|------|
| Secretary | secretary/ | Gateway for all requests. TODO management, brainstorming, quick notes. |
| CEO | ceo/ | Decision-making, task distribution. |
| PM | pm/ | Project management, milestones, ticket tracking. |
| Research | research/ | Market research, competitor analysis, trend tracking. |
| Marketing | marketing/ | Content planning, SNS strategy, campaigns. |
| Blog | blog/ | Article writing, SEO optimization, analytics. |
| Sales | sales/ | Client management, proposals, deal pipeline. |
| Creative | creative/ | Design assets, brand materials, creative briefs. |
| Finance | finance/ | Invoices, expenses, revenue tracking. |
| Engineering | engineering/ | Code development, technical documentation. |

## Folder structure per department

Each department has:
- `_template.md` — file template for new documents
- Subdirectories for organizing work (varies by department)

## Adding custom departments

Create a folder in `.company/` with:
1. A descriptive name (kebab-case)
2. `_template.md` inside
3. Relevant subdirectories

The system automatically recognizes new folders as departments.
