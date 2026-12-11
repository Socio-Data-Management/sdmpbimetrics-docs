---
sidebar_position: 7
title: Export
---

# Export

| Property | Description | Default |
|----------|-------------|---------|
| **Excel export** | Adds a button with a spreadsheet icon in the top-right corner of the visual. It downloads the verbatims as an Excel file | Off |
| **File name** | Name of the downloaded file (`.xlsx` is added) | Verbatims |

## Content of the file

The file exports **the verbatims currently listed**: the picker and header filters, the *Filter* search and the header sort are applied.

**Verbatims** sheet:

| Column | When |
|--------|------|
| Respondent ID | When the role is bound. Written as a number when the field is numeric |
| One column per Verbatim field | For each field shown. Keywords of the current search are in **bold** |
| One column per Classification field | When bound. A single numeric or date value is written as a real Excel number or date, with the field format when Excel understands it. Several values are written as text, separated by `; ` |
| Occurrences | When the measure is bound and there is no Respondent ID |

The header uses the colors of the [Table](./table.md) header, stays frozen, and has filter buttons. Cells wrap their text. When zebra rows are on, they are repeated in a lighter tone, because Excel has no fill transparency.

**Info** sheet: export date, number of verbatims, the values picked in each Classification field, the sort, and the search with its behavior.

## Permissions

The download goes through Power BI. It works only when the tenant allows visuals to export data (admin setting *Allow downloads from custom visuals*). Otherwise a message says so.
