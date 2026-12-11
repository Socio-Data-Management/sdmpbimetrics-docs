---
sidebar_position: 1
title: Verbatims
---

# Verbatims

## General

| Property | Description | Default |
|----------|-------------|---------|
| **Max verbatims loaded** | Verbatims are fetched from Power BI in batches of 5,000 until this limit is reached | 20000 |
| **Several Verbatim fields** | With several fields in **Verbatims**: *Side by side columns* (one column each) or *Stacked in one column* (the texts one below the other in the same cell) | Side by side columns |
| **Show occurrences (×N)** | Shows the [Occurrences](../02-getting-started/data-roles.md#identical-verbatims) measure as a ×N badge on merged verbatims (only when no Respondent ID is bound and N > 1) | On |
| **Show Respondent ID column** | Shows the ID before the verbatim (only when Respondent ID is bound) | Off |
| **ID column width (%)** | Width of that column | 12 |
| **No-result message** | Text shown when no verbatim is left (empty data, theme or search with no match) | No verbatim |

## Fields

You can bind several fields in **Verbatims**, for example the same answer in French and in English. The **Apply settings to** list chooses what you are setting:

- **All fields** sets the default of every field;
- a field name overrides those defaults for that field only.

| Property | Description | Default |
|----------|-------------|---------|
| **Show** | Shows the field. At least one field stays shown | On |
| **Column width (%)** | Width of the column in the *Side by side columns* layout. `0`: the column shares the remaining space. With one column or in the *Stacked* layout, the verbatim column always takes the remaining space | 0 |
| **Font** *(field only)* | Font of the field | Font of the [Text](./text.md) card |
| **Font color** *(field only, fx)* | Text color of the field | Color of the Text card |
| **Size** *(field only, fx)* | Font size of the field | Size of the Text card |

As long as the font, color or size of a field is not set, the field follows the [Text](./text.md) card. With **fx**, the rule is evaluated for each verbatim.

With several fields:

- the [search](./search.md) looks in every field shown, and the keywords are marked in each one;
- each field can be [sorted](./table.md) from its header: A → Z, Z → A, shortest or longest. In the *Stacked* layout, the menu of the column lists these options for each field;
- the ×N badge is shown on the first field;
- the [Excel export](./export.md) writes one column per field shown.

Without a Respondent ID, two rows are the same verbatim when all their texts are the same.
