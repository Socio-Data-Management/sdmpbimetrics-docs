---
sidebar_position: 1
title: Words
---

# Words

The **Words** card cleans the text of the **Words** column before anything is counted.

![Words panel — case, combine duplicates and minimum length](../../images/03-wordcloud-words-panel.png)

![Words settings at work — UPPERCASE and minimum length 3 in the middle, Capitalize on the right](../../images/03-wordcloud-filtering.png)

## Properties

| Property | Description | Default |
|----------|-------------|---------|
| **Case** | *As-is*, *lowercase*, *UPPERCASE* or *Capitalize* (first letter upper, the rest lower) | As-is |
| **Combine duplicates by** | How **Value** is combined when the same word appears on several rows: *Sum*, *Count* (number of rows) or *Average* | Sum |
| **Minimum length** | Words shorter than this number of characters are dropped | 1 |
| **Word format** (fx) | Template for the displayed text — see [Word format](#word-format). Empty = the word as is | *(empty)* |

## Word format

**Word format** rewrites the text drawn for each word. Every `{Field name}` in the template is replaced by that field's value **for the word's row**, formatted with the field's Power BI format string (percentages, decimals, currency, dates…). The field can come from **any well**: Words, Value, Base, Comparison, Comparison Base, Series Color or Tooltips — a measure placed in **Tooltips** only for this purpose works too.

Example, with a Words column named `word_Verbatim` and a percentage measure `pct_occur` in Tooltips:

| Template | Word | pct_occur | Displayed |
|----------|------|-----------|-----------|
| `...{word_Verbatim}({pct_occur})` | Qualité | 0.18 (format %) | `...Qualité(18%)` |

- A field is found by its **display name** (as shown in the well, renamed or not), its **query name** (`Table.Column`, with or without the table) or its **role name** (`{words}`, `{value}`, `{base}`, `{comparison}`, `{comparisonBase}`, `{seriesColor}`). Matching ignores case.
- `{Value}` gives the word's **combined** value (after [Combine duplicates by](#properties)); the other fields give the value of the first merged row. `{Words}` gives the word after [Case](#properties).
- An unknown name stays as typed (`{Typo}`), which makes mistakes easy to spot.
- The template is applied **after** case, minimum length, stop words and merging — those still work on the bare word — and **before** the layout, so the sizes take the full text into account. The [live search](./filtering#live-search) matches the displayed text.
- With **fx** (*Field value*), a text measure can provide a different template per word.
- The tooltip still shows the bare word on its first line.

## Why Case and Combine duplicates go together

Normalizing the case makes `Price`, `price` and `PRICE` the same text. The rows are then merged into a single word:

- **Value**, **Base**, **Comparison** and **Comparison Base** are **summed** over the merged rows (for *Sum* and, once converted, *Average*);
- with **Count** the word's value becomes the number of rows merged; with **Average**, the sum divided by that number;
- the first row's selection identity, Series Color and tooltip are kept.

## Order of processing

1. Case and trimming
2. [Minimum length](#properties) and [stop words](./filtering#limits)
3. Merging of duplicates
4. [Minimum value](./filtering#limits)
5. [Significance tests](./significance) — on the **whole** remaining set, so a word's flag does not change when you change Max words
6. [Max words](./filtering#limits): the words with the largest values are kept
7. [Word format](#word-format): the displayed text is built, then laid out
