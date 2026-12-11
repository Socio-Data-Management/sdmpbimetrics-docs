---
sidebar_position: 2
title: Data Roles
slug: /verbex/getting-started/data-roles
---

# Data Roles

| Data Role | Type | Description |
|-----------|------|-------------|
| **Verbatims** | Grouping | Text column — one row per verbatim (open-ended answer, comment, review…). Several fields can be bound, for example one per language: they are shown [side by side or stacked](../03-formatting/verbatims.md#fields) |
| **Respondent ID** | Grouping | Optional unique key (respondent, ticket, review ID…). Keeps identical verbatims on separate rows |
| **Classification** | Grouping | Optional fields describing each verbatim (theme, rating, sentiment…). Several fields can be bound. Each is shown as a column and/or a picker, and can be sorted and filtered |
| **Occurrences** | Measure | Optional count. Shows **×N** next to a verbatim that Power BI merged, when no Respondent ID is bound |

Only **Verbatims** is needed.

## Identical verbatims

Power BI groups the rows of a Grouping column: two respondents who both wrote *"Very good"* come back as a single row.

- **With a Respondent ID** (recommended), each answer is a row of its own, even when the text is the same.
- **Without a Respondent ID**, drop a count in **Occurrences**. For example, add the verbatim column a second time and set it to *Count*. A merged verbatim then shows a **×N** badge, which can be turned off in [Verbatims](../03-formatting/verbatims.md).

## Several themes per verbatim

When a verbatim is coded with several themes, the model gives one row per (verbatim, theme) pair. Verbex merges them back into **one row** that carries all its themes. That row counts once for each of its themes in the picker.

With several Classification fields, Power BI returns one row per combination of values. Several multi-valued fields multiply the rows, so keep an eye on the [row limit](#row-limit).

## Row limit

Verbatims are loaded in batches of 5,000 until the **Max verbatims loaded** limit of the [Verbatims](../03-formatting/verbatims.md) card is reached (20,000 by default). While batches are still arriving, the footer shows *loading…*.

## Sorting

Without a header sort, the order of the rows follows the visual's sort (… menu → *Sort by*). A sort chosen from a column header takes over, and is saved with the report, until *Clear sort* is chosen. See [Table](../03-formatting/table.md).
