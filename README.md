# quotecard

A tiny command-line **quote-image generator**. Turn a line of text into a clean,
ready-to-post image — no design app, no templates to open.

By default it renders three text-only styles on a warm cream background:

- `shadows` — thin handwriting (Shadows Into Light)
- `caveat` — soft slanted handwriting (Caveat)
- `cormorant` — elegant serif (Cormorant)

A signature line and a corner handle are optional (both off by default).

## Requirements

- [ImageMagick](https://imagemagick.org/) (`magick` on your `PATH`)
- Python 3 (standard library only)

## Install

```bash
git clone https://github.com/<your-name>/quotecard.git
cd quotecard
chmod +x quotecard
```

Fonts are bundled in `fonts/`, so there is nothing else to download.

## Quick start

```bash
# one quote -> the three default styles + a contact sheet (square)
./quotecard make "The sea keeps what the heart cannot." --square

# one style only
./quotecard make "The sea keeps what the heart cannot." --square -s caveat

# see every style
./quotecard preview "The sea keeps what the heart cannot."
```

Output goes to `quote-cards/` as `<slug>--<style>.png`.

## Commands

| Command | What it does |
|---|---|
| `./quotecard list` | list all styles |
| `./quotecard make "TEXT"` | render one quote |
| `./quotecard preview "TEXT"` | render every style + contact sheet |
| `./quotecard batch FILE` | render many quotes from a `.txt` or `.json` |

## Options

| Option | Meaning |
|---|---|
| `--square` | 1080×1080 (default is 1080×1350 portrait) |
| `-s shadows,caveat,cormorant` | pick styles (comma list) |
| `-o FOLDER` | output folder (default `quote-cards`) |
| `--sig "- your name"` | signature line (default: none) |
| `--handle "@you"` | corner handle (default: none) |
| `--name slug` | custom filename |
| `--sheet` | also build a contact sheet |

Pick styles with: `all` (the three defaults), `text` (every text style), or `everything`.

## Multi-line quotes

Keep real line breaks inside the quotes — they are preserved:

```bash
./quotecard make "First line
second line
and a third." --square
```

Or pass a file (the whole file becomes one quote):

```bash
./quotecard make -f my-quote.txt --square
```

## Many quotes at once

`quotes.txt`, with a blank line between quotes:

```
First quote goes here.

Second quote goes here.
```

```bash
./quotecard batch quotes.txt --square
```

A `.json` list also works:

```json
["First quote.", {"text": "Second quote."}]
```

## Styles

`shadows`, `caveat`, `cormorant` (defaults), plus `hand`, `paper`, `minimal`,
`deep`, `night`, and `editorial`.

## Tweaking

- Cream colour: `style_plain_font(font, bg="#F4EDDD")` near the bottom of `quotecard`.
- Add a font: drop a `.ttf` in `fonts/` and register a style in `STYLES`.

## Fonts

Bundled fonts are from [Google Fonts](https://fonts.google.com/) and are licensed under the
[SIL Open Font License](https://openfontlicense.org/): Cormorant Garamond, Playfair Display,
EB Garamond, Great Vibes, Caveat, Shadows Into Light, and Lato.
