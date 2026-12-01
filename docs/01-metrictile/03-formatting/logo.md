---
sidebar_position: 7
title: Logo
---
import useBaseUrl from '@docusaurus/useBaseUrl';

# Logo

The **Logo** card controls the size and position of the image(s) bound to the **Logo** data role — one image, or several laid out on a grid.

<video autoPlay loop muted playsInline style={{ maxWidth: "100%", border: "1px solid #ccc", borderRadius: "4px" }}>
  <source src={useBaseUrl("/videos/03-Logo.webm")} type="video/webm" />
</video>

![Logo card — Width, Height, X and Y](../../images/01-metrictile-logo-panel.png)

![Logo examples — 40 px default behind the value, 120 px, small top-left logo, width 150 with automatic height, logo above the value, logo to the right of the value](../../images/01-metrictile-logo.png)

## Properties

| Property | Description | Default |
|----------|-------------|---------|
| **Width (px)** | Logo width in pixels (0–500). **0** = follow the height at the image's own aspect ratio | 40 |
| **Height (px)** | Logo height in pixels (0–500). **0** = follow the width at the image's own aspect ratio | 40 |
| **X (%)** | Horizontal center position (0 = left, 100 = right) | 50 |
| **Y (%)** | Vertical center position (0 = top, 100 = bottom) | 50 |

## Several logos

Bind **several measures** to the **Logo** role, and/or give the visual a **Category** with several rows (up to 20), and every image is shown in the tile: one logo per measure and per category row. With two logos they sit side by side, with three they form a triangle, with four a square, and so on. The whole group is scaled down to stay inside the tile and is never enlarged beyond the Width / Height set above, which become the **maximum size of each logo**.

| Property | Description | Default |
|----------|-------------|---------|
| **Multi logos column layout** | **Automatic**: the number of columns that lets the logos stay as large as possible in the tile (six 120×60 logos in a tall narrow tile stack in one column, and move to two columns of three when the tile is widened). **Maximum columns**: fixed rows of at most N logos | Automatic |
| **Maximum columns** | Shown with *Maximum columns*. 3 logos on 2 columns = 2 above and 1 centered below; 7 logos on 2 columns = 3 rows of 2 plus 1 centered | 2 |
| **Separator** | Draws a separator between neighbouring logos of a row | Off |
| **Separator style** | Slash, backslash or vertical line | Slash |
| **Separate rows** | Also draws a horizontal rule between rows. With a single column the rules are always drawn, as a slash would make no sense there | Off |
| **Separator color / width** | Color and thickness of the separators | #808080 / 2 |

These settings are **always available**, even when the tile currently shows a single logo (or none): the number of logos can change with report filters (ties, for instance), so you can configure the grid once for every case.

X and Y still place the **center of the group**, which is kept inside the tile. With several logos, **dragging is disabled**: the visual owns the layout.

## Forcing one dimension, or both

Width and Height are independent, and a **0** means *derive me from the other one*:

| Width | Height | Result |
|-------|--------|--------|
| 40 | 40 | Exactly 40×40 — the image is stretched to fit, aspect ratio ignored |
| 40 | 0 | 40 px wide, height computed from the image's proportions |
| 0 | 40 | 40 px tall, width computed from the image's proportions |
| 0 | 0 | The image's own natural size |

The proportional modes need the image's intrinsic dimensions, which the visual measures once per image and caches. On the very first render of a new image the logo is drawn as a 40 px square, then redrawn at the correct ratio as soon as the measurement lands — a flicker you may notice when swapping images while authoring.

:::note SVG logos
An SVG without an intrinsic size reports no natural dimensions. Such an image keeps the 40 px square fallback in the proportional modes — give it an explicit Width **and** Height instead.
:::

## Drag positioning

With a single logo, the position is **always custom** — there is no auto-alignment for the logo. In **edit mode** you can drag the logo anywhere inside the tile:

1. Click and drag the logo
2. The new X/Y is persisted via `persistProperties`
3. Subsequent renders use the saved position

With [several logos](#several-logos) there is no drag: the visual owns the layout, and X / Y move the center of the whole group.

## Visibility

The logo is rendered as an SVG `<image>` element layered **behind** the value and label text blocks. It only appears when:

1. The **Logo** or **Logo (active)** data role is bound to one or more measures, **and**
2. The measure returns a non-empty value (a base64 string or a `data:image/...;base64,...` URI)

If the value does not start with `data:`, the visual automatically prepends `data:image/png;base64,`.

## Two-position logos

When the tile is used as a [Button Mode](./button-mode) button, **Logo** is shown while the button is Off and **Logo (active)** while it is On. This card sizes and positions both — they share the same box, so the two images stay in place as the button flips.

## Sizing tips

- For **icon-style logos** (brand marks, status icons), 32×32 to 64×64 px is usually enough
- Leave one dimension at **0** rather than matching the two by hand: the image then keeps its proportions whatever you replace it with
- With several logos, the **Width / Height** are a **maximum per logo**: set them to the largest size you want when the tile is big, and the visual shrinks the group when it is not
- Keep base64 source images small (under 5 KB) to avoid bloating the data model

See [Data Roles → Logo](../getting-started/data-roles#logo) for guidance on preparing base64 images.
