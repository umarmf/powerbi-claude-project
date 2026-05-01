# Power BI Project — AI-Assisted Dashboard Development

This repository showcases a Power BI dashboard development workflow using the PBIP (Power BI Project) format for source-controlled development, combined with AI-assisted coding (Claude Code) for rapid iteration.

## Project Overview

**Goal:** Deliver scalable Power BI dashboards based on standardized data marts built on transformed data from multiple sources.

**Tech Stack:**
- **BI Tool:** Power BI (using PBIP format for source-controlled development)
- **Data Warehouse:** Databricks Lakehouse (GCP)
- **Data Sources:** GA4, Magento, Adjust, MoEngage, Excel files
- **On-Premises:** SQL Server

**Dashboards Built:**
- **Executive Business Performance Dashboard** — C-level KPIs, revenue targets, YoY comparisons
- **Customer Behavior / Retention / Churn & Funnel Dashboard** — User funnels, cohort analysis, churn metrics
- **Product & Category Performance Dashboard** — Brand/category breakdowns, stock counts, cross-filtering

## Repository Structure

```
powerbi-project/
├── src/                    # Power BI projects (.pbip format)
│   └── *.SemanticModel/    # Data models, queries, TMDL definitions
├── docs/                   # Requirements, KPI definitions, analysis
├── scripts/                # Automation scripts (Python, Node.js)
├── plans/                  # Implementation plans for AI agents
├── AGENTS.md              # Project context & learnings
└── src/AGENTS.md          # Technical PBIP editing rules
```

For detailed project background and milestones, see [AGENTS.md](AGENTS.md). For technical PBIP editing rules, see [src/AGENTS.md](src/AGENTS.md).

---

## Working with Coding Assistants on PBIP Files

Power BI projects in this repository use the **PBIP format** (Power BI Project), which enables source-controlled development of semantic models and reports. When working with AI coding assistants like Claude Code on PBIP files, follow these guidelines:

### When to Use Power BI Desktop vs. AI Assistant

| Task | Recommended Approach |
|------|---------------------|
| **Complex semantic model changes** (relationships, measures, calculated columns) | **Power BI Desktop** - Visual interface with validation |
| **Creating/modifying report visuals** | **Power BI Desktop** - Direct visual manipulation |
| **Adding similar data sources** (e.g., multiple tables from same database) | **AI Assistant** - Mass operations after manual reference |
| **Applying similar transformations** (e.g., column selection across multiple tables) | **AI Assistant** - Mass operations after manual reference |
| **Filter standardization across pages** | **Power BI Desktop** - Copy/paste filters (Ctrl+C/Ctrl+V) |
| **Schema changes under heavy load** | **AI Assistant** - Batch edits via `unappliedChanges.json` |

### Best Practices for Mass Operations with AI

When using AI assistants for repetitive operations (like adding multiple similar tables or applying transformations):

1. **Do the first operation manually** in Power BI Desktop
   - This creates a working reference pattern in the PBIP files
   - Save the project to let Power BI write the changes

2. **Inspect what changed** in the code
   - Check `unappliedChanges.json` for new tables
   - Check `expressions.tmdl` for M query definitions
   - Check `tables/*.tmdl` for column definitions

3. **Tell the AI to use your manual change as a reference**
   - Point to the specific files and patterns
   - Be explicit about what should be replicated vs. what should vary

4. **Let AI replicate for similar entities**
   - The AI can now follow your proven pattern
   - Apply changes in batches, then verify in Power BI Desktop

**Example workflow:** "Add 5 PostgreSQL tables following the pattern I just created for `client_client` table. Use the same `queryGroupId`, same column selection approach, and similar M query structure."

### Technical Rules for AI Agents

For technical details on PBIP editing rules (table creation, column selection, TMDL structure, filters), see [src/AGENTS.md](src/AGENTS.md). Key topics covered:

- **New tables:** Use `unappliedChanges.json` (don't include `lineageTag`)
- **Column selection:** Match TMDL definitions to M query output exactly
- **Load behavior changes:** Must use `unappliedChanges.json`
- **Combined tables:** Use `Table.Combine()` for cross-schema analysis
- **Report filters:** Cross-page synchronization via `syncGroup.groupName`

---

## Project Scripts Location

**All automation scripts must be placed in the `scripts/` directory.**

- ✅ Python scripts (`.py`): `scripts/`
- ✅ Node.js scripts (`.cjs`, `.js`): `scripts/`
- ✅ Any other utility scripts: `scripts/`

**When creating or running scripts:**
1. Always create new scripts in `scripts/` directory
2. Run scripts from workspace root: `node scripts/script-name.cjs` or `python scripts/script-name.py`
3. Never create scripts in the workspace root

---

## Power BI Desktop Troubleshooting

### Applying Schema Changes Under Heavy Load

If applying changes frequently fails or is very slow due to model/data load:

**Single schema change:**
1. Close **Transform Data / Power Query Editor**
2. Use **Refresh ▸ Schema** to apply schema changes with minimal load
3. Then use **Refresh All** to refresh the data

**Multiple tables/columns via AI assistant:**
1. Add the first table/column (update `unappliedChanges.json` / TMDL)
2. Open Power BI Desktop and verify it appears as expected
3. Close Power BI Desktop (**do not apply schema changes yet**)
4. Repeat steps 1-3 for each additional table/column
5. After all additions are done, open Power BI Desktop
6. Use **Refresh ▸ Schema** once to apply all pending schema changes
7. Finally, use **Refresh All** to refresh the data

**Key principle:** Finish all structural additions first, then apply schema changes and refresh data in one batch.

---

## When the AI Assistant Struggles

If the AI assistant keeps looping on the same change or repeatedly implements it incorrectly:

### Manual Reference Pattern Workflow

1. **Manually implement the change** for one representative table/column directly in Power BI Desktop
2. Save the PBIP project and let Power BI write back to the project files
3. **Inspect what changed** in the code:
   - Check `unappliedChanges.json`
   - Check `expressions.tmdl`
   - Check `model.tmdl`
   - Check `tables/*.tmdl` for that table
4. **Tell the AI assistant explicitly**:
   - That you made this manual change
   - That it should use this table/column as a **reference pattern**
   - Be specific about which file to look at

### Make Prompts More Explicit

If the AI still struggles after providing a reference, make prompts more explicit:

**Example for adding a new table:**
- "Add a new query object in `src/[Project Name].SemanticModel/.pbi/unappliedChanges.json`"
- "Do **not** include a `lineageTag` for the new table (Power BI generates this automatically)"
- "Reuse `queryGroupId` from [specify which existing table/group]"
- "Set `navigationStepName` to `\"Navigation\"`"
- "Provide the M query as a `text` array with these exact lines: ..."
- "Set `isDirectQuery: false`, `loadAsTableDisabled: false`, `resultType: \"Table\"`, `isHidden: false`"

**Key insight:** The more concrete and file-specific your instructions, the easier it is for the AI to generate correct edits.

---

## Filter Standardization Best Practices

### When to Use Power BI Desktop

**Use Power BI Desktop when:**
- Doing standard filter standardization tasks
- Working interactively
- Making small-scale changes

**Process:**
1. Navigate to page with source filter
2. Copy filter visual (Ctrl+C)
3. Navigate to target page(s)
4. Paste filter visual (Ctrl+V)
5. Power BI automatically handles IDs and synchronization

**Advantages:**
- Simpler and less error-prone
- Visual confirmation of changes
- No manual file editing

### Scope Consideration

- Review **ALL pages** in the report when standardizing filters
- Don't limit yourself to explicitly mentioned pages
- Consider pages that might benefit from consistent filters

### Preserve Page-Specific Filters

Identify unique filters that serve specific page purposes. Only replace standard/shared filters.

**Example:** Buyer Name/Number and Owner Name/Number filters should be preserved on their respective pages.

---

## Plans Folder

When in Plan, Spec, or Ask mode - write implementation plan in a .md file to the `plans/` folder. Then when switching to Agent mode, execute based on the recently created implementation plan.

If the plans folder doesn't exist, create it.

---

## Documentation Structure

- **[AGENTS.md](AGENTS.md)** - Project background, team assignments, milestones
- **[src/AGENTS.md](src/AGENTS.md)** - Technical PBIP editing rules for AI agents (column selection, table creation, filters, etc.)
- **[README.md](README.md)** - This file - user-facing troubleshooting and workflows (Power BI Desktop issues, when AI struggles, etc.)
- **[docs/](docs/)** - Project documentation, requirements, meeting notes
- **[scripts/](scripts/)** - Automation scripts

---

## Common Issues and Solutions

### Issue: Power BI Desktop won't load PBIP project

**Possible causes:**
1. TMDL indentation errors - Check for missing colons or improper indentation
2. Invalid boolean values - Ensure `true`/`false` (lowercase), not `"true"` or `"false"`
3. Orphaned relationships - Clean up `relationships.tmdl`
4. Orphaned query errors - Remove from `expressions.tmdl` and `model.tmdl`

### Issue: LocalDateTable keeps regenerating

**Cause:** Column definitions in TMDL don't match what M query loads.

**Solution:** See [src/AGENTS.md - Column Selection](src/AGENTS.md#column-selection-with-tableselectcolumns) for detailed implementation steps.

### Issue: "Table not found" errors

**Cause:** PostgreSQL `Item` parameter doesn't exactly match database table name.

**Solution:**
- Verify `Item="table_name"` matches database exactly
- Example: `Item="client_client"` ✅, `Item="clientclient"` ❌
- The variable name can differ, but `Item` must be exact

---

## Getting Started with AI Assistant

When working with the AI assistant on Power BI tasks:

1. **Be specific about files** - Include full paths
2. **Reference existing patterns** - Point to working examples
3. **Use explicit instructions** - Describe exactly what should change
4. **Verify after changes** - Test in Power BI Desktop
5. **Report issues clearly** - Include error messages and what you expected

The AI assistant has access to:
- Technical rules in `src/AGENTS.md` (column selection, table creation, filters, etc.)
- This README for troubleshooting workflows
- Your project files and structure

If the AI struggles with technical implementation, use the [Manual Reference Pattern Workflow](#when-the-ai-assistant-struggles) to show it a working example.
