---
sidebar_position: 1
title: Overview
slug: /verbex/introduction/overview
---

# SDM Verbex

The **SDM Verbex** (*verbatim explorer*) is a custom Power BI visual for reading open-ended answers. It lists the verbatims in a scrollable table with multi-line cells. Viewers can narrow the list by theme and search it with regular expressions. The matching keywords are marked inside each verbatim.

## Key Features

| Feature | Description |
|---------|-------------|
| **Multi-line verbatim table** | Verbatims from 2 to several thousand characters, wrapped on as many lines as needed, scrolled vertically. Rows are added to the page as you scroll, so tens of thousands of verbatims stay smooth |
| **Progressive loading** | Verbatims are fetched from Power BI in batches of 5,000 up to a configurable limit (20,000 by default) — see [Verbatims](../03-formatting/verbatims.md) |
| **Classification** | One or more optional fields (theme, rating, sentiment…), each shown as a column and/or as a **picker** (single or multiple choice) that narrows the list inside the visual. Columns can be sorted and filtered from their header — see [Classification](../03-formatting/classification.md) |
| **Duplicates** | With a **Respondent ID**, identical answers stay on separate rows. Without one, an **Occurrences** measure shows how many times a merged answer was given (×N) — see [Data Roles](../02-getting-started/data-roles.md) |
| **Regex search** | A search box (shown on hover or always) with four behaviors the viewer can switch: *Highlight*, *Dim*, *Select* (cross-filter the page) and *Filter* — see [Search](../03-formatting/search.md) |
| **Preset search** | A regular expression set in the Format pane (or by a measure with fx) applied when the report opens, e.g. to mark a brand name |
| **Keyword marking** | Matches shown in bold, on a colored pill, or both |
| **Zebra rows** | Every other row on a light background, with its own color and transparency — see [Table](../03-formatting/table.md) |
| **Report interactivity** | Click a verbatim to cross-filter the page, Ctrl + click to add to the selection, right-click for the Power BI menu |
| **Localization** | Format pane, search help and export localized in 10 languages |
| **Licensing & watermark** | Free / Pro plans, watermark removed with a valid key |

## Interactivity

| Gesture | What happens |
|---------|--------------|
| **Click a verbatim** | Selects it and cross-filters the other visuals on the page. The other rows fade to the [Selection](../03-formatting/selection.md) opacity, and the selected row gets an accent bar on its left |
| **Ctrl / ⌘ + click** | Adds the verbatim to the selection |
| **Click an empty area** | Clears the selection |
| **Click a theme** in the picker | Narrows the list to that theme. This stays inside the visual: other visuals are not filtered |
| **Right-click a verbatim** | Standard Power BI context menu |

Selections and the context menu respect the report's *Edit interactions* settings. The theme picker and the search text are not saved with the report.

## Editions

| Feature | Free | Pro |
|---------|------|-----|
| All features | Yes | Yes |
| Watermark | Shown | Hidden |
| Support | Community | Email |

## When to use it

- Reading the open-ended answers of a survey next to the charts that summarize them
- Checking how a theme (codification) is worded by respondents
- Finding every mention of a brand, a product or a competitor in reviews or tickets
