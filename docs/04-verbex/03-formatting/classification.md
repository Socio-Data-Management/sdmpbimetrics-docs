---
sidebar_position: 4
title: Classification
---

# Classification

Used only when at least one field is bound in **Classification**. You can bind several fields, for example *Theme*, *Rating* and *Sentiment*. Each one becomes a column after the verbatim and/or a line of the picker.

## Fields

The **Apply settings to** list chooses what you are setting:

- **All fields** sets the default of every field;
- a field name overrides those defaults for that field only.

| Property | Description | Default |
|----------|-------------|---------|
| **Show as column** | Shows the values of the field next to each verbatim | On |
| **Column width (%)** | Width of the column | 20 |
| **Show in picker** | Adds a line of clickable values above the table | On |
| **Selection** | *Single*: one value at a time. *Multiple*: each click adds or removes a value | Multiple |
| **Picker order** | *By number of verbatims*: most frequent first. *Natural order*: alphabetical for text, numerical for numbers and dates | By number of verbatims |
| **Sort from the header** | Clicking the column title offers sort options | On |
| **Filter from the header** | Clicking the column title offers a list of values to tick | On |
| **Alignment** | Left, center or right, inside the column. The column title follows the same alignment | Left |
| **Font** | Font of the column values | Segoe UI |
| **Font color** *(fx)* | Text color of the column values | #323130 |
| **Size** *(fx)* | Font size of the column values | 12 |

### Conditional formatting per field

With **fx** on *Font color* or *Size*, the rule is evaluated for each verbatim. For example, a rule on the *Sentiment* field can write *Negative* in red and *Positive* in green.

- A rule set on **one field** applies to that column only.
- A rule set on **All fields** applies to every column without a rule of its own.

A value picked in the picker or in a header filter keeps the active colors.

## Colors

| Property | Description | Default |
|----------|-------------|---------|
| **Theme background** *(fx)* | Background of the values, in the picker and in the columns | #EDEBE9 |
| **Theme font color** *(fx)* | Text color of the values in the picker. In the columns, *Font color* above is used | #323130 |
| **Active theme background** *(fx)* | Background of a picked value | #430452 |
| **Active theme font color** *(fx)* | Text color of a picked value | #FFFFFF |

The backgrounds are shared by all the fields.

## Picker and header filters

Each picker line lists the values of one field with their number of verbatims, after an **All** button that clears the choice. When several fields are in the picker, each line starts with the field name.

The header filter of a column and its picker line share the same choice: ticking a value in one also picks it in the other.

- Within one field, a verbatim is kept when it has **at least one** of the picked values.
- Across fields, a verbatim must match **every** field that has a choice. For example, *Rating* 1 or 2 **and** *Sentiment* Negative.

Verbatims with no value in a field are listed under **(Blank)**.

These choices narrow the table **inside the visual only**: the other visuals of the page are not filtered. To cross-filter the page, click the verbatims or use the *Select* search behavior. They are not saved with the report.

## Sort

Sorting follows the type of the field: numbers and dates numerically, text alphabetically (`2` before `10`). When a verbatim has several values in the sorted field, its smallest value is used in an ascending sort and its largest in a descending sort. Verbatims without a value come last.

The sort is **saved with the report**. The Verbatim and ID columns can be sorted too, see [Table](./table.md).

Numbers and dates are displayed with the format of the field in the model.
