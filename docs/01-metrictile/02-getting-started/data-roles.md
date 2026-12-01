---
sidebar_position: 3
title: Data Roles
slug: /metrictile/getting-started/data-roles
---

# Data Roles

The MetricTile visual accepts seven data roles — one **Grouping** and six **Measures**. Only **Value** is mandatory; the others enrich the tile when present.

| Data Role | Type | Description |
|-----------|------|-------------|
| **Category** | Grouping | Optional grouping column (e.g. `Planet.Label`). Provides row context for measures and serves as a default label when no Label measure is bound. |
| **Value** | Measure | The numeric value displayed in the center of the tile |
| **Label** | Measure | The descriptive label (overrides the Category value; itself overridden by the static **Text** of the Category Label card when filled in). With several rows, the values are joined with " - " |
| **Series Color** | Measure | A hex color code (e.g. `#FF0000`) — overrides the shape **From** color and disables gradient |
| **Logo** | Measure | A base64-encoded image rendered inside the tile. Accepts several measures, and one image per Category row: all of them are laid out in a grid (see [Logo](../formatting/logo#several-logos)) |
| **Logo (active)** | Measure | A second base64-encoded image, shown while a [Button Mode](../formatting/button-mode) button is in its On position |
| **Tooltips** | Measure | Extra measures shown only in the tooltip when hovering the tile |

:::info Single-row visual
The MetricTile is designed to display a **single value**. The dataView is read with `value.max = 1`, `label.max = 1`, etc. Aggregate your data so each visual instance returns one row per role. The only exception is the **Logo** roles, which can carry several measures and several Category rows (up to 20) to show several images — see [Logo](#logo).
:::

## Category

The **Category** data role is the only **Grouping** role on the visual. It provides row context for the measures (so they evaluate in the current filter + category) and acts as a **default label** when no Label measure is bound.

Bind a column — typically a dimension key like `Planet.Label` or `Product.Name` — and the visual will read its first value as the tile label.

## Value

Drag any measure into **Value**. The visual respects the **format string** of the underlying measure (currency symbol, percentage, decimals…) but you can override formatting from the **Value** formatting card (display units, decimal places).

## Label

The **Label** data role lets you build a dynamic descriptive label from DAX. For example:

```dax
TileLabel = "Sales — " & SELECTEDVALUE('Calendar'[Year])
```

The label text is resolved with the following priority (first non-empty wins):

1. **Label** measure (dynamic, highest priority)
2. **Category** value (from the Grouping role)
3. **Text** field in the **Category Label** formatting card (static)
4. Name of the bound **Value** measure (last-resort fallback)

## Series Color

![Data-driven styling — Series Color and Logo measures drive the fill and the image of each tile](../../images/01-metrictile-data-driven.png)

Use a measure that returns a **hex color string** to drive the tile color from your data model. Common patterns:

```dax
StatusColor =
VAR pct = DIVIDE([Actual], [Target])
RETURN
SWITCH(
    TRUE(),
    pct >= 1,    "#2E8B57",   // green
    pct >= 0.8,  "#DAA520",   // amber
                 "#B22222"    // red
)
```

When **Series Color** is bound, the gradient direction is forced to *None* and both **From** and **To** colors are overridden by the data value.

:::warning Hex format only
Colors must be valid hex codes (`#RGB` or `#RRGGBB`). Color names like `red` and `rgb(...)` notations are not supported.
:::

## Logo

The **Logo** data role accepts **base64-encoded images**. If the value does not start with `data:`, the visual automatically prepends `data:image/png;base64,`.

The logo appears as an `<image>` element layered behind the value/label text. Its size and position are controlled by the **Logo** formatting card, and it can be **dragged** in edit mode just like the text blocks.

### Several logos

To show several images in the tile, either:

- drop **several measures** in the **Logo** well (one image per measure), or
- bind a **Category** that has several rows, with one Logo measure (one image per row — e.g. a filtered list of brands).

Both can be combined; images are collected measure by measure, then row by row. The logos are laid out on a grid (side by side for two, a triangle for three, a square for four…), with an optional separator between them. Dragging is disabled in that case. Columns, separators and sizing are described in the [Logo card](../formatting/logo#several-logos).

:::tip Image size
Keep your base64 logos small (under 5 KB, typically 32×32 to 64×64 px). Large images bloat the data model and slow down Power BI.
:::

### Logo (active)

**Logo (active)** is a second image, used when the tile acts as a [two-position button](../formatting/button-mode): **Logo** is shown while the button is Off, **Logo (active)** while it is On.

Either role may be left empty — a single logo is then used in both positions. Outside Button Mode, only **Logo** is used. **Logo (active)** accepts several images too, and is shown in place of the **Logo** set while the button is On.

## Color & logo resolution priority

1. **Conditional formatting (fx)** — rules set in the formatting cards
2. **Series Color / Logo data roles** — values from your data model
3. **Static values** — colors and settings entered in the formatting pane
