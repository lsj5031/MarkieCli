# Changelog

All notable changes to MarkieCli will be documented in this file.

## [0.6.4] - 2026-12-14

### Documentation

- Rewrite the README to open with what the tool gives you: a Markdown file becomes a picture or a PDF in one command, with no browser, Node.js or Python.
- Put `cargo install markie` first in the install section, before the prebuilt archives and the installer script.
- Add a comparison with `mermaid-cli` covering install size, machine requirements and render times, and note the diagram types `markie` does not support yet.

### Packaging

- Bump the crate to 0.6.4 and pin the README installer example to 0.6.4. No renderer code changed in this release.

## [0.6.3] - 2026-12-09

### Packaging

- Exclude generated demo images, the gallery page, explain SVGs and smoke baselines from the published crate. The crate source drops from about 11 MB of assets to 3.4 MB, so `cargo install markie` downloads less.

### Verification

- `cargo package -p markie --list` lists 107 files, including `src/bin/mermaid.rs` and every theme. No renderer code changed in this release.

## [0.6.2] - 2026-10-20

### Fixed

- Keep flowchart edge labels attached to their connectors: reserve measured label space, search along the route for collision-free positions, and detour the connector when needed instead of leaving its label detached.

### Documentation and verification

- Refresh the README and reviewed SVG/PNG/PDF demos and smoke baseline for the additional label spacing.
- Pass 151 unit tests, formatting, Clippy, native export smoke checks, and demo synchronization checks. The new regression checks connector distance and collision clearance in all four flow directions and fails with the previous implementation.

## [0.6.1] - 2026-10-20

### Changed

- Start embedded document diagrams at a 16px base font and reject layouts that would shrink any diagram text below 10px. Diagnostics identify the source line and suggest a minimum document width; PNG resolution scaling does not bypass this limit.
- Wrap long flowchart node labels at measured word or Unicode grapheme boundaries, preserving explicit line breaks and sizing circles and diamonds to contain multiline text.

### Fixed

- Strengthen theme-aware diagram strokes and secondary labels for readable light and dark exports, including hollow ER markers on the diagram canvas.
- Separate flowchart return and parallel routes from self-loops, spread loop attachments, and keep labels clear of nodes, other labels, and group borders.
- Reserve visible space between state transition labels and paint them above routes so later connectors cannot cover their text, including inside composite states.

### Documentation and verification

- Document diagram wrapping, minimum text size, and overflow handling in the README.
- Refresh reviewed SVG/PNG/PDF demos and smoke baselines under DejaVu font isolation.
- Pass 150 unit tests, formatting, Clippy, and native SVG/PNG/PDF smoke checks with explicit narrow-document rejection coverage.

## [0.6.0] - 2026-10-19

### Added

- Preserve emphasis, links, inline code, and supported inline HTML styling in table cells; label GitHub-style alerts.
- Support common Mermaid flowchart chains, grouped edges and semicolon-separated statements; implicit sequence participants and inline activation; class multiplicities, implicit classes and static/abstract member markers.

### Fixed

- Fix native macOS prose spacing and bold text across PNG/PDF by aligning font selection and optical sizing with text measurement.
- Exclude unusable fonts and semantic last-resort fonts from shared measurement/export fallback, preventing CJK code failures while preserving Apple Color Emoji.
- Preserve mixed combining accents, CJK, joined Arabic, and ZWJ emoji in monospace exports using measured word spans without altering source text.
- Preserve document content and bounds across tables, lists, math, and embedded diagrams; correct Mermaid relationship semantics, branch labels, and layout bounds.
- Keep local images within the input document's directory after resolving symlinks. Unsupported or unavailable images retain alt text and diagnostics.
- Reject unsupported Mermaid families and nested flowchart subgraphs explicitly, and sanitize unsupported inline HTML color expressions.

### Documentation and verification

- Rewrite the README around installation, both CLIs, supported input, fonts, and known limitations.
- Document the native Markdown/Mermaid support boundary and repeatable visual review workflow.
- Complete a fresh 569-story audit: 546 verified, 23 intentionally unsupported, and zero failures. Native verification passed on Linux, Apple Silicon macOS, and x86_64 Windows; Intel Mac visual verification remains outstanding.
- Retain reviewed demo/smoke SVG baselines and pin CI to Rust 1.97.1. Existing low-contrast theme colors remain a known limitation.

## [0.5.0] - 2026-08-15

### Features

- **Basic inline HTML styling** — inline `<span style="color/background/font-size/text-decoration">`, `<font color>`, `<sup>`, `<sub>`, `<u>`, and `<mark>` tags now style their content instead of being dropped. Colors accept hex, `rgb()/rgba()/hsl()`, and CSS named values; values are sanitized so they can never inject markup into the SVG.
- **Theme-aware `<mark>` highlight** — the default mark highlight is classic yellow on light themes and a dark olive-amber on dark themes, where pure yellow left light text at ~1:1 contrast. Verified contrast is ≥3:1 against text on all demo themes (Dracula 9.1:1, Nord 7.2:1, Catppuccin 6.7:1, Solarized Dark 3.1:1).
- **Continuous highlights and underlines across spaces** — `<mark>a b</mark>` and `<u>a b</u>` no longer leave a gap where the space is; background rects and underline segments now span whitespace inside their scope (also applies to link underlines).

### Security

- **Fix arbitrary local file read via absolute image paths** — prevent malicious markdown documents from reading arbitrary files on the host by sanitizing absolute paths in image references (`722b7a6`)
- **Fix potential panic in MathML parser** — replace fragile `unwrap()` with `unwrap_or_default()` to prevent crashes on malformed MathML input (`7960bfe`)

### Bug Fixes

- **Render HTML blocks as code instead of dropping them** — HTML blocks were silently discarded during rendering, contradicting the documented behavior. They now render as syntax-highlighted code blocks so no content is lost.
- **Tables never overflow the output width** — long cell content now word-wraps (with hard-splitting of unbreakable words), and oversized tables shrink proportionally to fit the page instead of extending past the right edge. Row heights grow per-row to fit wrapped text.
- **Bound remote image fetches** — remote images now use a 10-second timeout and a 10 MiB size limit, preventing hung renders and memory exhaustion from slow or oversized image servers.
- **Unknown Mermaid diagram types now error clearly** — `pie`, `gantt`, and other unsupported diagram types previously fell back to a flowchart parse (with only a warning), producing a confusing empty diagram. They now fail with `Unsupported Mermaid diagram type '...'` listing the supported types. Type detection also skips leading `%%` comments/init configs, and empty diagram fences still render without error.
- Address code review issues across renderer, math, mermaid, and theme modules (`b8a4ee1`)
- Fix compilation error by adding `#[derive(Debug)]` to `MathResult` (`52bfc54`)
- Fix unused import warnings (`deaed2c`)

### Performance

- **Fix O(n²) source-line tracking** — the renderer no longer re-counts newlines from the start of the document for every parse event; line numbers are resolved via a precomputed line index in O(log n) per event.
- **Memoize space-width inference** — the three-measurement `"m m"`/`"mm"` space-advance inference now runs once per (font size, weight, style) instead of once per space character; subsequent spaces are a single hash lookup.
- Optimize string allocation in character measurement loop (`fd7c6ed`)
- Optimize ER diagram entity auto-creation (`6f637e3`)

### Refactoring

- Deduplicate the duplicated font-fallback selection logic in `export.rs` into a shared helper.
- Remove a dead text-measurement call in inline-code rendering and an unnecessary `#[allow(dead_code)]` attribute.
- Refactor `render_token` to reduce cyclomatic complexity and improve maintainability (`f4286e0`)
- Refactor output format handling into a shared utility function (`095ca58`)
- Remove unused `cache_len` and `cache_size` functions (`abdcc78`)

### Documentation

- Add an inline-HTML showcase section to `demo-all-features.md` and regenerate all demo assets (`demo-all-features.svg/png/pdf`, plus the Dracula, Nord, Catppuccin, and Solarized Dark SVGs), which also fixes the previously stale checked-in demos.
- Point the README screenshots at the regenerated demo files — the hero now uses the PNG (inline SVGs render blank in several markdown viewers) with links to the SVG/PDF, and the themed-variant gallery moved into a dedicated Screenshots section that links every committed format.
- Commit 2× PNG rasterizations of the four dark-themed demos (`demo-dracula.png`, `demo-nord.png`, `demo-catppuccin.png`, `demo-solarized-dark.png`) alongside their SVGs so the README gallery renders in viewers without SVG support; `make-demo.sh` now emits both formats for each theme.
- Add [`docs/gallery.html`](docs/gallery.html) — a dependency-free, lightbox-style gallery embedding every committed demo asset (all themes, SVG/PNG/PDF) with format filters, keyboard navigation, and per-item links to the original files.
- Add a CI workflow (`.github/workflows/ci.yml`) that runs `cargo test` + `cargo clippy` and then regenerates the demos in a pinned font container to verify the committed assets are still in sync with the renderer; the check script (`scripts/check-demos.sh`) compares SVG content structurally (ignoring platform font-metric geometry) so it works across macOS/Linux.
- Add `scripts/make-demo.sh` to regenerate every committed demo from `demo-all-features.md`, so the demos can't go stale again.

### Testing

- Add error path tests for `save_output` in export module (`73dda3e`)
- Add error path tests for Mermaid parser (`52526f6`, `ea73ed9`, `cdf1c4f`)
- Add unit tests for `render_math` API (`54486b9`)

### Summary

35 commits since v0.4.0 across 32 files (+3,154 / −536 lines). This release focuses on rich inline HTML rendering (superscripts, subscripts, colors, highlights), fixes for content loss (HTML blocks) and layout overflow (tables), hardened remote image fetching, strict Mermaid diagram-type errors, plus the two security fixes landed earlier in the cycle.

---

## [0.4.0] - 2026-03-10

### Features

- Complete Phase 4 layout engine with enhanced `EdgeLabelPlacer`
- Add Phase 2 property-based tests and Phase 3 `GlyphBox` layout module
- Add `cargo binstall` metadata and one-line installer

### Security

- Prevent path traversal in image path resolution

### Bug Fixes

- Resolve Mermaid diagram and markdown rendering issues
- Apply Phase 1 quick wins for text overlap prevention
- Fix definition list spacing consistency
- Avoid panic in `Theme::default` via safe fallback

### Refactoring

- Extract SVG export logic into shared module
- Fix clippy warnings and refactor rendering contexts

---

## [0.3.0] - 2026-03-04

### Features

- Add theme support with multiple built-in themes
- Add Mermaid diagram support (flowchart, sequence, class, ER diagrams)
- Add math rendering (LaTeX-style inline and display math)

---

## [0.2.0] - 2026-02-20

### Features

- Add PDF export support
- Add SVG export with embedded fonts
- Improve rendering pipeline with proper text measurement

---

## [0.1.9] - 2026-02-10

### Features

- Initial public release
- Markdown to image conversion (PNG/SVG)
- Syntax highlighting for code blocks
- Custom font support
