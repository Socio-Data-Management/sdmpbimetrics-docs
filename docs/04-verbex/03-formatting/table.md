---
sidebar_position: 3
title: Table
---

# Table

The **Table** card is a composite card with four groups.

## Header

The header stays visible while you scroll. Column titles are the names of the bound fields. A title with a **▾** opens a menu to sort the column, and for [Classification](./classification.md) columns to filter it. A ▲ / ▼ arrow shows the sorted column, a funnel shows a filtered one.

The sort is **saved with the report**. Choosing *Clear sort* goes back to the order of the data.

| Property | Description | Default |
|----------|-------------|---------|
| **Show header** | Displays the header row | On |
| **Size** *(fx)* | Header font size | 12 |
| **Font color** *(fx)* | Header text color | #252423 |
| **Background** *(fx)* | Header background | #F3F2F1 |
| **Sort Verbatim / ID from the header** | Clicking a Verbatim title offers *A → Z*, *Z → A*, *Shortest first* and *Longest first* (for each field when [several Verbatim fields](./verbatims.md#fields) are stacked). Clicking the Respondent ID title sorts by ID | On |

## Rows

| Property | Description | Default |
|----------|-------------|---------|
| **Padding (px)** | Space above and below the text of each row | 6 |
| **Separator line** | Thin line between rows | On |
| **Separator color** *(fx)* | Color of that line | #E1DFDD |

## Zebra

| Property | Description | Default |
|----------|-------------|---------|
| **Zebra rows** | Every other row gets a light background | On |
| **Zebra color** *(fx)* | Background color of those rows. A pastel color works best | #C7DDF5 |
| **Transparency (%)** *(fx)* | 0 = the color as chosen, 100 = invisible | 60 |

The alternation follows the rows **as displayed**: it stays regular when a filter or the *Filter* search hides some verbatims.

## Footer

| Property | Description | Default |
|----------|-------------|---------|
| **Show count** | A line under the table with the number of verbatims shown, e.g. `125 / 4,560 verbatims` while a *Filter* search is active | On |
