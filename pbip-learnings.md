# PBIP Learnings

This document captures learnings about working with Power BI Project (PBIP) files.

## Quick Reference: Measure Syntax

### ✅ Correct Syntax

**Implemented measure (with expression):**
```tmdl
measure 'Measure Name' = [expression]
    displayFolder: Folder Name
    lineageTag: [unique-id]
```

**Placeholder measure (without expression):**
```tmdl
measure 'Measure Name'
    displayFolder: Folder Name
    lineageTag: [unique-id]
```

### ❌ Common Mistake

**Incorrect:** Do NOT use `=` for placeholder measures
```tmdl
measure 'Measure Name' = displayFolder: Folder Name  # WRONG!
```

**Rule:** If a measure has an expression, use `=`. If it's a placeholder (no expression), omit the `=`.

## PBIP File Structure

A PBIP (Power BI Project) is a folder-based representation of a Power BI report that enables version control and collaboration.

### Key Components

- **SemanticModel**: Contains the data model definitions including tables, measures, and relationships
  - Location: `src/project.SemanticModel/definition/tables/`
  - File format: `.tmdl` (Tabular Model Definition Language)

- **Report**: Contains visual definitions and page layouts
  - Location: `src/project.Report/definition/pages/`
  - File format: `.json`

## Measures Table (.tmdl)

### Syntax

**Implemented measure (with expression):**
```tmdl
measure 'Measure Name' = [expression]
    displayFolder: Folder Name
    lineageTag: [unique-id]
```

**Placeholder measure (without expression):**
```tmdl
measure 'Measure Name'
    displayFolder: Folder Name
    lineageTag: [unique-id]
```

**Key difference:** Placeholder measures do NOT have `=` after the measure name. The measure name stands alone on the first line, followed by properties on subsequent lines.

### Display Folders

Display folders organize measures in the Power BI interface. Common patterns:
- Group by business domain (e.g., "Revenue & Order Metrics", "Customer Metrics")
- Group by data source (e.g., "HubSpot", "Ads Platform")
- Group by functionality (e.g., "Budget", "Funnel Metrics")

### Measure Properties

- `formatString`: Controls number formatting (e.g., `#,0`, `0.00`, `0.00%`)
- `displayFolder`: Organizes measures in the UI
- `lineageTag`: Unique identifier for tracking (required for implemented measures)
- `PBI_FormatHint`: Additional Power BI formatting hints

## Visual JSON Structure

### Measure References

Each visual has three places where measure names are referenced:

1. **Property** (in the query projections):
```json
"Property": "Measure Name"
```

2. **queryRef** (internal Power BI reference):
```json
"queryRef": "_Measures Table.Measure Name"
```

3. **nativeQueryRef** (the actual measure name):
```json
"nativeQueryRef": "Measure Name"
```

### Image Metadata References

Visuals also have image metadata references that must be updated:
```json
"selector": {
  "metadata": "_Measures Table.Measure Name"
}
```

### Sort Definition

The sort definition also references measures:
```json
{
  "field": {
    "Measure": {
      "Expression": {
        "SourceRef": {
          "Entity": "_Measures Table"
        }
      },
      "Property": "Sort Measure Name"
    }
  }
}
```

## Common Patterns

### KPI Selection Table

The KPI Selection table is a calculated table that defines which measures from the Measures table should be displayed as KPIs, along with their display order.

**Location:** `reference-src/reference-project.SemanticModel/definition/tables/KPI Selection.tmdl`

**Structure:**
```tmdl
partition 'KPI Selection' = calculated
    mode: import
    source =
        {
            ("KPI Display Name", NAMEOF('_Measures Table'[Measure Name]), order_number),
            ...
        }
```

**Key points:**
- Each row represents a KPI with three values: display name, measure reference, and sort order
- The `NAMEOF()` function ensures referential integrity
- Order numbers determine the display sequence (0 = first)
- This table is used to drive KPI selectors and dropdowns in reports

**Example:**
```tmdl
("Gross Revenue", NAMEOF('_Measures Table'[Gross Revenue]), 0),
("Net Revenue", NAMEOF('_Measures Table'[Net Revenue]), 1),
("Total Orders", NAMEOF('_Measures Table'[Total Orders]), 2)
```

### Adding Placeholder Measures

When adding placeholder measures for executive dashboards:
1. Add measure definition to `_Measures Table.tmdl` using the correct syntax:
   ```tmdl
   measure 'Measure Name'
       displayFolder: Folder Name
       lineageTag: [unique-id]
   ```
   **Important:** Do NOT use `=` after the measure name for placeholders
2. Update visual.json to reference the new measure
3. Update all three reference types (Property, queryRef, nativeQueryRef)
4. Update image metadata references
5. Update sort definition if needed

### Updating Measure References

When replacing measures in visuals:
1. Update the projections array with new measure names
2. Update all image metadata references
3. Verify the count of references matches (projections, images, sort)
4. Test in Power BI Desktop to ensure no errors

## File Paths

**Always work with files in the `src/` directory:**
- Measures Table: `src/project.SemanticModel/definition/tables/_Measures Table.tmdl`
- Visual definitions: `src/project.Report/definition/pages/{page_name}/visuals/{visual_id}/visual.json`
- KPI Selection table: `src/project.SemanticModel/definition/tables/KPI Selection.tmdl`

**Reference folder (read-only):**
- `reference-src/` - Contains reference implementations, do not modify

## Date: 2026-03-12

### Critical Learning: TMDL Multi-line Expression Format ⚠️

**Error encountered:** TMDL Format Error - "Unexpected line type: Other!" at line 879 in `_Measures Table.tmdl`

**Root cause:** Multi-line DAX expressions must be wrapped in triple backticks (```) in TMDL format.

**Correct syntax for multi-line expressions:**
```tmdl
measure 'RM Spend' = ```

    VAR CurrentChannelSpend =
        CALCULATE(
            [Ad Spend AED],
            REMOVEFILTERS(salesforce_users[name])
        )
    RETURN
        CurrentLeads * WeightedCPL

    ```
    displayFolder: Folder Name
    lineageTag: [unique-id]
```

**Correct syntax for single-line expressions with comments:**
```tmdl
measure 'iOS Revenue' = BLANK() // NOT DOABLE: Requires Adjust OS data integration
    displayFolder: Platform & Geographic
    lineageTag: [unique-id]
```

**Incorrect syntax (causes parsing error):**
```tmdl
measure 'iOS Revenue' = // NOT DOABLE: Requires Adjust OS data integration
    BLANK()
    displayFolder: Platform & Geographic
```

**Rules:**
1. Multi-line DAX expressions: Wrap with ``` at start and end (after `=` and before properties)
2. Single-line expressions: Expression must be on same line as `measure` keyword
3. Comments: Must come AFTER the expression, not between `=` and expression
4. Always match the format used by existing measures in the file (reference `RM Spend` for multi-line pattern)

**Date:** 2026-03-12

### Initial Implementation
- Added 22 placeholder KPI measures for executive dashboard
- Updated visual.json to reference new KPIs
- Moved all unused measures to "Unused Measures" display folder
- Updated KPI Selection table to reference executive dashboard KPIs
- Learned about PBIP structure and measure reference patterns

### Critical Learning: Always Modify Files in `src/` Folder ⚠️

**Mistake made:** Modified KPI Selection table in `reference-src/` folder instead of `src/` folder
- Modified: `reference-src/reference-project.SemanticModel/definition/tables/KPI Selection.tmdl` (wrong folder)
- Should have modified: `src/project.SemanticModel/definition/tables/KPI Selection.tmdl`

**Rule:** Always verify file paths are in `src/` directory before making PBIP-related changes. The `reference-src/` folder is for reference only.

### Critical Learning: Placeholder Measure Syntax ⚠️

**Mistake made:** Initially used incorrect syntax for placeholder measures:
```tmdl
measure ROAS = displayFolder: Marketing Performance
    lineageTag: cca5407d-4323-4db7-a4da-813a7dbaa1af
```

**Correct syntax:** Placeholder measures should NOT have `=` after the measure name:
```tmdl
measure ROAS
    displayFolder: Marketing Performance
    lineageTag: cca5407d-4323-4db7-a4da-813a7dbaa1af
```

**Rule:** If a measure has an expression, use `measure Name = expression`. If it's a placeholder (no expression), use `measure Name` on its own line, followed by properties.

**Example comparison:**
- With expression: `measure Clicks = sum(fact_ads_platform[clicks])`
- Without expression: `measure Clicks`
