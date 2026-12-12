# Cassian colour combinations

Added December 12, 2026 following [the Sanzo Wada short](https://www.youtube.com/watch?v=6HYAM6aQ1ns).

The reference is *A Dictionary of Color Combinations* by Sanzo Wada. [Publisher Seigensha](https://en.seigensha.com/books/978-4-86152-247-5/) describes a collection of 348 combinations. Use the book as a reference for considering colours together and evaluating them in context.

The following digital palettes are Cassian adaptations. They are not transcriptions of a numbered Wada palette or exact matches to printed CMYK colours.

## Primary palette

| Role | CSS token | Value | Application |
| --- | --- | --- | --- |
| Ground | `--black` | `hsl(45 4% 8%)` | Main page background |
| Surface | `--surface` | `hsl(45 4% 11%)` | Pedal section and download panel |
| Inset surface | `--panel` | `hsl(45 4% 14%)` | Installer notice |
| Main text | `--white` | `#EEEAE0` | Headings and prominent copy |
| Secondary text | `--muted` | `hsl(45 7% 73%)` | Body and secondary copy |
| Primary accent | `--amber` | `#DABB7E` | Download action, focus rings, headings' highlights |
| Button text | `--button-ink` | `#181710` | Text on brass buttons |
| Button hover | `--button-hover` | `#E4C78F` | Brass button hover state |

Graphite occupies most of the page, ivory carries the content, and brass identifies primary actions. This is the default combination for the website and the starting reference for Cassian marketing.

## Supporting practice palette

| Role | CSS token | Value | Application |
| --- | --- | --- | --- |
| Deep green ground | `--practice-surface` | `#182A27` | Band/Practice section |
| Soft green text | `--practice-text` | `#C0D3CB` | Body copy within that section |
| Celadon accent | `--practice-accent` | `#AECBBD` | Band/Practice eyebrow |
| Ivory | `--white` | `#EEEAE0` | Section and feature headings |

The supporting combination gives Band/Practice a distinct setting while preserving the common typography and primary brass action system. Colour supplements the visible section title; it does not carry state or meaning alone.

## Use in later design work

Choose one compatible combination for a given screen, ad or feature story. Assign background, copy and accent roles before adding individual colours. Review the palette with actual product artwork, not swatches alone. Preserve the primary download/action identity, and test the final foreground/background pairs for readability. Do not recolour the released amp/pedal artwork or imply an app theme that has not shipped.

Implementation lives in `homepage.css`. These rules affect the marketing homepage only. No runtime palette switcher, external font, library or theme dependency is introduced.

## Validation for this change

The preview was reviewed at desktop size and in 320, 390, 768 and 1440 CSS-pixel iframe viewports. No horizontal page overflow or button-text overflow was observed. Band/Practice foreground contrast against its deep-green surface measured 9.59:1 for body text, 12.49:1 for headings and 8.63:1 for the celadon eyebrow. These are targeted colour/readability checks, not a complete accessibility audit. CSS syntax and whitespace checks passed.

The only rendered change is in `homepage.css`; homepage HTML, product artwork, release links, content, interaction logic, provenance, Learn and ZeroTrace are unchanged. This is a website palette refinement, not a new Cassian application theme.
