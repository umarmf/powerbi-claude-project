# PBIP Errors

This file tracks error messages encountered when working with Power BI Project (PBIP) files.

## Template for New Errors

```markdown
## Error N - YYYY-MM-DD

**Timestamp:** [ISO timestamp from error]

**Error Message:** [Full error message text]

**Notes:** [Optional: Context, root cause, workaround attempted]
```

## Error 1 - 2026-03-12

**Timestamp:** 2026-03-12T09:30:34.4032455Z

**Error Message:** Can't resolve schema '2.0.0' in 'bookmarks/3949358b410e0a5f68cc.bookmark.json'. This report was edited in a newer version of Power BI that isn't compatible with your current version. Please update to the latest version of Power BI Desktop and retry.

**Notes:** The PBIP file was created/edited in a newer version of Power BI Desktop than the one currently installed (October 2025 - Version 2.148.1226.0). The bookmark file uses schema version 2.0.0 which is not recognized.

