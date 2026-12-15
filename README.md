# PaletteProof

**Proof your filament palette before you print.**

Live demo: https://dreamberry-ibrahim.github.io/paletteproof/

PaletteProof is a single-page, browser-only tool for multi-color printing on toolchanger machines such as the Snapmaker U1. You give it up to four design colors and the list of spools you actually own; it tells you which spool belongs in each toolhead slot, how far each match is from the design color, and whether the chosen colors will still read as different colors once printed next to each other.

## What it does

- **Nearest-spool matching with CIEDE2000 (ΔE00)** in CIELAB — perceptual color difference, not RGB distance. Each design color gets its best and second-best spool with a plain-language verdict (indistinguishable / close / visibly different / different color).
- **Collapse warnings** — pairs of chosen spools that are too close (ΔE < 8) and would lose detail against each other, plus low-contrast pairs that are weak for text and fine lines (WCAG contrast ratio).
- **Color-vision simulation** — protanopia, deuteranopia and tritanopia rows for the chosen spools, with warnings when a pair only separates for typical vision. A red/green signal palette is the classic trap; try the built-in sample.
- **Image palette extraction** — drop in artwork or a photo and PaletteProof extracts up to four distinct dominant colors locally (the image never leaves your browser).
- **Proof sheet** — a printable one-pager (or downloadable SVG swatch card / JSON / CSV) listing T0–T3 slots ordered by estimated coverage, to keep with the spools.
- **Editable filament library** — one spool per line (`name, #hex, material`). The starter colors are generic examples; replace them with readings from your own printed swatches.

## Why

Multi-color prints fail quietly: the teal you picked is not the teal on the spool, two pastels merge into one, or red/green details vanish for a color-blind viewer. Slicers show the colors you *asked* for, not the colors you *own*. PaletteProof closes that gap before filament and hours are committed — and it ends with a physical step: print one small chip per slot and compare it with the proof sheet in daylight.

## Honest limits

- Built and tested **only in a web browser**. It has **not** been tested on a Snapmaker U1 or any other printer, and its author does not own a U1 yet — that is exactly what the Innovation Fund hardware sponsorship application is for.
- Screen hex is an approximation of printed plastic. Material, temperature, layer height, translucency and lighting all shift the result. ΔE here is a *ranking* of your spools, not a color guarantee.
- It does not read slicer/3MF files yet, and coverage percentages are user estimates.

## Roadmap if sponsored with a U1

1. Print a measured swatch library on the U1 (PLA/PETG, matte/gloss) and publish the hex readings so the starter library becomes measured data instead of examples.
2. Generate a printable 4-chip proof plate (STL/3MF) directly from the proof sheet, one chip per toolhead.
3. Read filament colors from a 3MF/Orca project file and write the slot assignment back.
4. Community spool library: measured colors submitted with printer/material/settings, each labeled with how it was measured.

## Run it

Open `index.html` in any modern browser, or use the live demo above. No build step, no dependencies, no account, no uploads, no tracking.

Built-in checks on the page verify the color math (ΔE00 of a color with itself = 0; black/white contrast = 21).

## AI disclosure

This project — code, text and design — was created with AI assistance, and that is disclosed wherever it is submitted. Example filament colors are generic placeholders, not measurements of any brand.

## License

MIT — see `LICENSE`.
