# valtquote

Generate clean **quote cards for Substack Notes** (or anywhere) from the command line.
No templates to open, no design app — one command turns a line of text into a ready-to-post image.

By default it produces three text-only styles on a warm cream background, each ending with a signature:

- `shadows` — thin handwriting (Shadows Into Light)
- `caveat` — soft slanted handwriting (Caveat)
- `cormorant` — elegant serif (Cormorant)

Signature defaults to `- valt` and the corner handle to `@valtaoiz`; both are changeable.

## Requirements

- [ImageMagick](https://imagemagick.org/) (`magick` on your `PATH`)
- Python 3 (standard library only)

## Install

```bash
git clone https://github.com/<your-name>/valtquote.git
cd valtquote
chmod +x valtquote
```

Fonts are bundled in `fonts/`, so there is nothing else to download.

## Quick start

```bash
# one quote -> the three default styles + a contact sheet (square)
./valtquote make "The sea keeps what the heart cannot." --square

# one style only
./valtquote make "The sea keeps what the heart cannot." --square -s caveat

# see every style
./valtquote preview "The sea keeps what the heart cannot."
```

Output goes to `quote-cards/` as `<slug>--<style>.png`.

## Commands

| Command | What it does |
|---|---|
| `./valtquote list` | list all styles |
| `./valtquote make "TEXT"` | render one quote |
| `./valtquote preview "TEXT"` | render every style + contact sheet |
| `./valtquote batch FILE` | render many quotes from a `.txt` or `.json` |

## Options

| Option | Meaning |
|---|---|
| `--square` | 1080×1080 (default is 1080×1350 portrait) |
| `-s shadows,caveat,cormorant` | pick styles (comma list) |
| `-o FOLDER` | output folder (default `quote-cards`) |
| `--sig "- valt"` | signature line |
| `--handle "@you"` | corner handle |
| `--name slug` | custom filename |
| `--sheet` | also build a contact sheet |

Pick styles with: `all` (the three defaults), `text` (every text style), or `everything`.

## Multi-line quotes

Keep real line breaks inside the quotes — they are preserved:

```bash
./valtquote make "First line
second line
and a third." --square
```

Or pass a file (the whole file becomes one quote):

```bash
./valtquote make -f my-quote.txt --square
```

## Many quotes at once

`quotes.txt`, with a blank line between quotes:

```
Everyone is cradled in the universal hands of nature.

Even dust has a love story.
```

```bash
./valtquote batch quotes.txt --square
```

A `.json` list also works:

```json
["First quote.", {"text": "Second quote."}]
```

## All styles

`shadows`, `caveat`, `cormorant` (defaults), plus `hand`, `paper`, `minimal`, `deep`,
`night`, `editorial`, and `photo`.

The `photo` style needs an `assets/octopus.jpg`; if it is missing, it falls back to `deep`.

## Posting to Substack Notes

1. Open Substack -> **Notes** -> new note.
2. Attach the generated `.png` (1080×1080 is ideal).
3. Optionally paste the quote as the note text.
4. Post.

## Tweaking

- Cream colour: `style_plain_font(font, bg="#F4EDDD")` near the bottom of `valtquote`.
- Add a font: drop a `.ttf` in `fonts/` and register a style in `STYLES`.

## Fonts

Bundled fonts are from [Google Fonts](https://fonts.google.com/) and are licensed under the
[SIL Open Font License](https://openfontlicense.org/): Cormorant Garamond, Playfair Display,
EB Garamond, Great Vibes, Caveat, Shadows Into Light, and Lato.
