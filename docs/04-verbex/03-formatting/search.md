---
sidebar_position: 5
title: Search
---

# Search

The **Search** card is a composite card with two groups: **Search box** and **Matches**. The search runs in the viewer's browser only. What the viewer types is not saved with the report and is lost when the page reloads.

## Search box

| Property | Description | Default |
|----------|-------------|---------|
| **Show search box** | Displays the box on the visual | On |
| **Search box location** | *Top* or *Bottom* of the visual | Top |
| **Show on hover** | On: the box floats over the table and appears when the pointer is over the visual. When the theme picker is shown, the box floats just below it (over the table header), so the themes stay clickable. Off: the box is always visible and takes its own space | On |
| **Default behavior** | Behavior when the report opens: *Highlight*, *Dim*, *Select* or *Filter* (see below) | Highlight |
| **Preset search (regex)** *(fx)* | Regular expression applied when the report opens, e.g. a brand name. It can come from a measure through fx. When the preset changes, it replaces whatever the viewer typed | *(empty)* |
| **Placeholder** | Hint text of the empty box | Search verbatims… |
| **Size** | Size of the typed text | 12 |
| **Font color** | Color of the typed text | #333333 |
| **Background** | Background of the box | #FFFFFF |

## Matches

| Property | Description | Default |
|----------|-------------|---------|
| **Keyword style** | *Bold*, *Colored pill*, or *Bold + colored pill* | Bold + colored pill |
| **Pill color** *(fx)* | Background of the pill | #FFE066 |
| **Keyword font color** *(fx)* | Text color of the marked keywords | #252423 |
| **Dimmed opacity (%)** *(fx)* | Opacity of the verbatims without a match, in *Dim* behavior | 30 |

## Behaviors

The box ends with four buttons, so viewers can switch behavior on the fly. Only one is active at a time. If you change *Default behavior* in the Format pane, the viewer's choice is reset.

| Icon | Behavior | Effect |
|------|----------|--------|
| 💡 Light bulb | **Highlight** | Every verbatim stays listed. The matching keywords are marked |
| ◐ Half circle | **Dim** | Same as Highlight, and the verbatims without a match fade |
| ➤ Arrow | **Select** | The matching verbatims are **selected**, which cross-filters the other visuals of the page. Clearing the search clears the selection |
| ⛛ Funnel | **Filter** | Only the matching verbatims are listed, with their keywords marked. The footer shows `matching / total` |

The keywords are marked in every behavior. The search works on the verbatims left by the [picker and header filters](./classification.md#picker-and-header-filters).

A fifth button, **?**, opens a help window that explains the icons and gives a few regular-expression tips.

## Regular expressions

The typed text is a **regular expression**, matched anywhere in the verbatim, ignoring case. With [several Verbatim fields](./verbatims.md#fields), a verbatim matches when one of its fields shown matches.

| Pattern | Matches |
|---------|---------|
| `price\|tariff` | "price" **or** "tariff" |
| `\bservice\b` | the whole word "service" only, not "services" |
| `deliver(y\|ed)` | "delivery" or "delivered" |
| `^thanks` | verbatims starting with "thanks" |
| `colou?r` | "color" or "colour" (`?` makes the previous letter optional) |
| `too.*expensive` | "too", then anything, then "expensive" |

An incomplete pattern, such as an unclosed parenthesis while typing, is searched as plain text, so no error is shown.
