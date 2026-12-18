# Snipe Anything app icon

A **metallic "Sa" monogram** (dark brushed-metal "S", green lowercase "a") with the **Snipe
scope emblem** — a bolted ring containing a targeting reticle — set below. Raster masters in
`logo-assets-export`; the SVGs here are vector-traced from the raster masters.

The interface follows the suite palette (`theme.rs`): warm near-black and paper backgrounds,
deep accent `#1659c4` (`theme::BRAND`) for filled controls so white text on them passes
WCAG AA, bright accent `#2d81ff` for hover, light accent `#74aaff` for blue text on dark
surfaces. Headings and text are Figtree.

## Provenance

The owner's original artwork for the Snipe suite. License: see `LICENSE.txt`. The previous
raven icon (the Crafting Apps' shared mark, owned by the upstream team and used under
upstream brand terms — which required forks to supply their own icon) survives only in the
`snipe-anything-nightly-*` files pending a re-render against the new masters.

## Files

- `snipe-anything.svg`: canonical master (raster-embedded interim).
- `snipe-anything-small.svg`: smaller variant; also the hicolor scalable icon.
- `snipe-anything-1024.png`: 1024 px render.
- `snipe-anything-macos-512.png`: art at ~83% of a 512 transparent canvas for macOS.
- `snipe-anything.icns`: macOS bundle icon.
- `snipe-anything.ico`: Windows icon (16, 20, 24, 32, 40, 48, 64, 128, 256), embedded in
  the `.exe` by `apps/snipe-anything/build.rs`.
- `hicolor/<size>/apps/com.snipebrowser.snipe-anything.png` (16–512) and
  `hicolor/scalable/apps/com.snipebrowser.snipe-anything.svg`: Linux icon theme.
- `trace.py`: the old raven-to-SVG tracer; kept for when a vector trace of the new art exists.
- `packaging/icons.sh`: makes the derived files from the SVG. The app draws the SVG itself at
  the exact pixel size (title bar, welcome screen); the window icon is the 256 px PNG.

## Regenerate

Replace `snipe-anything.svg` (and `snipe-anything-small.svg`), then run `packaging/icons.sh`.

## Nightly channel

The nightly derivatives (`snipe-anything-nightly-*`) still carry the pre-rebrand raven
artwork and need a re-render against the new masters.
