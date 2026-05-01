---
name: Power BI Last X Deltas
description: >
  Add period-over-period "Last X" comparison measures and delta card visuals
  to a Power BI PBIR report. For each base measure, creates 3 DAX measures
  (Last X, %Change Color, %Change & Icon) and places a small card visual with
  conditional color formatting on the report page. Invoke when the user says
  "add last x", "period comparison", "delta cards", "change indicators",
  "trend arrows", "% change", "period over period", "add deltas", "delta
  visuals", or wants to show period-over-period changes with color-coded
  arrows on KPI cards. Also invoke when replicating a delta card visual
  across multiple measures.
---

# Power BI Last X Deltas

Add "Last X Previous Period" delta indicators to a PBIR report. Each base
measure gets 3 derivative DAX measures and a small card visual showing the
period-over-period change with a green/red color and an up/down arrow.

## Prerequisites

- A PBIR project with a semantic model (TMDL files) and report definition
- A date dimension table (e.g., `dim_date`, `Calendar`) linked to the fact tables
- The user must have already placed the base measures in a card visual on a page

## Workflow

### Phase 1: Discover

1. Read `{report}/definition/pages/pages.json` to list available pages.
2. Ask the user which page to add delta visuals to.
3. Scan that page's visuals for `cardVisual` or `card` types that contain measure projections.
4. List the measures found and ask the user which ones should get Last X treatment.
5. Detect the date table/column by reading existing measures that reference date filters (look for patterns like `'dim_date'[Date]` or `'Calendar'[Date]` in the measures TMDL). Confirm with the user if ambiguous.

### Phase 2: Create Measures

For each base measure, generate 3 derivative measures in TMDL format. Insert them into the measures table `.tmdl` file before the `column Column` or `partition` section.

**Parameters**: `{measure}` = base measure name, `{date_table}` = date table name, `{date_col}` = date column name.

#### Template 1: Last X

```tmdl
	measure '{measure} Last X' =

			VAR SelectedStartDate =
			    MIN ( '{date_table}'[{date_col}] )
			VAR SelectedEndDate =
			    MAX ( '{date_table}'[{date_col}] )
			VAR NumberOfDays =
			    DATEDIFF ( MIN ( '{date_table}'[{date_col}] ), MAX ( '{date_table}'[{date_col}] ), DAY ) + 1
			VAR PreviousStartDate = SelectedStartDate - NumberOfDays
			VAR PreviousEndDate = SelectedStartDate - 1
			RETURN
			    CALCULATE (
			        [{measure}],
			        FILTER (
			            ALL ( '{date_table}' ),
			            '{date_table}'[{date_col}] >= PreviousStartDate
			                && '{date_table}'[{date_col}] <= PreviousEndDate
			        )
			    )
		displayFolder: Last X Previous Period
		lineageTag: <generate-guid>
```

#### Template 2: %Change Color

Returns hex color string for conditional formatting. Green (`#53BB53`) for positive, red (`#D64550`) for negative.

```tmdl
	measure '{measure} %Last X Change Color' =

			VAR LastXValue = [{measure} Last X]
			VAR CurrentValue = [{measure}]
			VAR PercentageChange =
			    IF (
			        LastXValue = 0,
			        BLANK (),
			        DIVIDE ( CurrentValue - LastXValue, LastXValue )
			    )
			RETURN
			    IF (
			        ISBLANK ( PercentageChange ),
			        BLANK (),
			        IF ( PercentageChange < 0, "#D64550", "#53BB53" )
			    )
		displayFolder: Last X Previous Period
		lineageTag: <generate-guid>
```

#### Template 3: %Change & Icon

Returns formatted percentage string with a Unicode arrow (▲ up, ▼ down).

```tmdl
	measure '{measure} %Last X Change & Icon' =

			VAR LastXValue = [{measure} Last X]
			VAR CurrentValue = [{measure}]
			VAR PercentageChange =
			    IF (
			        LastXValue = 0,
			        BLANK (),
			        DIVIDE ( CurrentValue - LastXValue, LastXValue )
			    )
			RETURN
			    IF (
			        ISBLANK ( PercentageChange ),
			        BLANK (),
			        FORMAT ( PercentageChange, "0.0 %" ) & " "
			            & IF ( PercentageChange < 0, UNICHAR ( 9660 ), UNICHAR ( 9650 ) )
			    )
		displayFolder: Last X Previous Period
		lineageTag: <generate-guid>
```

**TMDL indentation rules**:
- `measure` declaration: 1 tab
- DAX body: 3 tabs (with blank line of 3 tabs after `=`)
- Continuation lines inside expressions: 3 tabs + 4 spaces
- Properties (`displayFolder`, `lineageTag`): 2 tabs
- Blank line between measures

**Batch creation**: Generate all measures using a Python/JS script to avoid manual errors. Generate a new GUID (`uuid.v4()`) for each measure's `lineageTag`.

### Phase 3: Create Visuals

For each measure, create a `card` visual folder under the page's `visuals/` directory.

#### Visual JSON template

Read `references/visual-template.json` for the full structure. Key properties:

- **visualType**: `"card"` (the classic single-value card, not `cardVisual`)
- **Value binding**: `"{measure} %Last X Change & Icon"` — shows the formatted change
- **Label color**: bound to `"{measure} %Last X Change Color"` via `objects.labels[0].properties.color.solid.color.expr.Measure` — this is the conditional formatting that makes the text green or red
- **Category label**: hidden (`show: false`)
- **Background**: hidden (`show: false`)
- **Visual header**: hidden (`show: false`)

Placeholders to replace per visual:
- `{visual_id}`: 20-char hex GUID (folder name and `name` field)
- `{measures_table}`: the entity name (e.g., `_Measures Table`)
- `{measure_name}`: the base measure name
- `{filter_id}`: 16-char hex random string
- `{z}`, `{tab_order}`: incrementing integers (start above existing visuals)
- `{x}`, `{y}`: calculated from parent card grid

#### Grid position calculation

If the delta cards sit alongside an existing multi-value card visual:

1. Read the parent card visual's position (`x`, `y`, `width`, `height`) and layout (`rowCount`, `columnCount`).
2. Determine each measure's grid cell from its projection order in the parent visual.
3. Calculate:
   - `cell_w = parent_width / column_count`
   - `cell_h = parent_height / row_count`
   - For a measure at grid position (col, row), the delta card `x` and `y` come from the user-placed template visual for the first measure. Derive `col_offset` and `row_offset` from that template, then:
     - `x = parent_x + col * cell_w + col_offset`
     - `y = parent_y + row * row_height + row_offset` (use template y for row 0, add `cell_h` per content row for row 1+)

**Important**: The user typically places the first delta card manually. Read its position to derive the offsets, then replicate for remaining measures. If no template exists yet, ask the user to place one first.

**Column calculation pitfall**: Use `int()` (floor division) — NOT `round()` — when computing which column a delta card belongs to. Delta cards sit mid-cell (roughly centered), so `round()` can map them to the wrong column. Example: if `cell_w=256` and a card at offset 142 from the parent, `round(142/256)=round(0.55)=1` (wrong, col 0), but `int(142/256)=0` (correct, col 0).

### Phase 4: Verify

After creating or updating all delta card visuals, **always** run a verification check:

1. Read the parent card visual's position and layout.
2. For each delta card, compute its grid column via `int((card_x - parent_x) / cell_w)` and row via y-position threshold.
3. Look up the expected measure name from the parent card's projection order at `row * column_count + col`.
4. Compare against the actual measure bound in the delta card's `queryState.Values.projections[0]`.
5. Report any mismatches. If found, fix immediately.

This prevents swapped measures (e.g., CPI bound where CTR should be) due to position-calculation errors.

## Execution Tips

- Use Python for generating GUIDs and batch-creating files — it handles JSON and TMDL indentation reliably.
- After creating measures and visuals, remind the user to open the `.pbix` in Power BI Desktop to verify compilation and positioning.
- The `displayFolder: Last X Previous Period` groups all derivative measures in one folder in the field pane.
- If measures already exist with a `Last X Previous Period` folder, skip Phase 2 for those measures (idempotent).

## Color Values

| State | Hex | Used in |
|-------|-----|---------|
| Positive change | `#53BB53` | Green text |
| Negative change | `#D64550` | Red text |
| Up arrow | `UNICHAR(9650)` | ▲ |
| Down arrow | `UNICHAR(9660)` | ▼ |
