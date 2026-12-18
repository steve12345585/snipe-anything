# Branding assets still needed — Snipe Anything

Working list of everything the rebrand can't finish without new art, a running app, or an
upstream-side decision. Companion to the same documents in SnipeVector and SnipePhoto.

## Done in this pass

- `assets/app-icon/` regenerated from `SNIPEANYTHING-icon.png`: `snipe-anything.svg`,
  `snipe-anything-small.svg`, `snipe-anything-1024.png`, `snipe-anything-macos-512.png`,
  `snipe-anything.ico`, `snipe-anything.icns`, full hicolor set under
  `com.snipebrowser.snipe-anything`.
- `docs/brand/snipe-anything-wordmark.png` + `snipe-anything-icon.png` from the Craft exports.
- `docs/brand/LICENSE-brand.txt` rewritten for the Snipe marks (Snipe Group Limited).
- `NOTICE` brand clause rewritten; upstream ArtCraft marks removed from the tree (see POTATO
  deletion note below).
- `assets/app-icon/LICENSE.txt` + `README.md` rewritten for the new art (the old raven was the
  suite-shared mark under upstream brand terms — replaced, not relicensed).
- Portable mode reuses an existing `CraftAnythingData` dir beside the executable.
- Deps: craft-libs `3276492` → snipe-sync `c1041947`, egui `399fc6e` → `c4550042` (the rev
  snipe-libs uses; mismatched egui revs split the type universe), winit already `3fd7ae6`.
- No native document format — nothing to dual-register.

## Needs a running app (multipass)

- **UI screenshots**: docs/marketing images still show the Craft Anything UI — re-capture
  after a build runs.
- **Nightly icons**: `snipe-anything-nightly-*` still carry the raven art — re-render.
- **True vector masters**: `snipe-anything.svg`/`-small.svg` embed the raster original; a real
  trace is the long-term fix (`trace.py` exists for it).
- **`apps/`**, **`crates/`** Ghidra bridge: `SnipeAnythingBridge.java` /
  `SnipeAnythingFastAnalysis.java` renamed — Ghidra extension packaging may embed its own
  build file names; verify on first build.

## Upstream-config items to decide

- `sonar-project.properties`: still `storytold_*` project + `storytold` org — needs a Snipe
  SonarCloud project or removal.
- `discord.gg/vs3eh5YhX` links remain (README×11 languages, metainfo, WiX): upstream's
  community invite, kept because no Snipe Discord exists.
- `Snipe-i18n` TSV naming: check whether this app embeds `craft-anything.tsv` (rename belongs
  to an i18n pass; keep both names during transition).
- `crates/ui-egui/src/i18n/*/core.tsv`: embedded translations were swept — translated strings
  now say "Snipe Anything"/"Snipe" where they said the upstream names. Deliberate, but
  non-English quality is upstream's and unreviewed.

## Deliberately preserved

- `Craft Anything`/`ArtCraft` strings in `LICENSE-MIT`, `NOTICE` copyright line,
  `ATTRIBUTION.md` provenance, `CONTRIBUTORS.md`, `SECURITY.md` contact targets that are
  upstream's responsibility, `docs/brand/LICENSE-brand.txt` replaced only after marks landed.
- `vendor/` subtrees untouched except renamed `CRAFT_ANYTHING.md` marker docs.
- Code comments citing upstream issue/PR numbers.

## POTATO deletions

- `docs/brand/artcraft-*` (4 SVG files): upstream trademark files, deleted with user
  authorization after `snipe-anything-wordmark.png`/`snipe-anything-icon.png` were placed.
  Recoverable from git history.
