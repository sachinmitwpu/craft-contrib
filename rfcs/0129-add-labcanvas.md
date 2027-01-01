# RFC-0129: Add LabCanvas, a life-science figure editor, to the Craft apps

Researchers, students and teachers draw the same kinds of figures again and
again: cells, organs, molecules and lab equipment, joined by arrows and
labelled, for papers, posters, slides and lessons. The tools they use for this
today are mostly paid subscriptions, and general vector editors don't come with
a ready library of scientific artwork. No Craft app covers this: VectorCraft is
a general vector tool and DesignCraft is for page layout; neither ships a
science icon library or figure templates.

This RFC proposes adding LabCanvas to the suite as its own app and repository.

## 1. The app today

1.1. LabCanvas is at https://github.com/sachinharle/labcanvas (MIT licence).
Its author built it using ArtCraft, and it follows the suite's stack: Rust,
egui/eframe, resvg and tiny-skia, with storytold/craft-libs crates for
translation, settings, MCP and quitting. The current release is 0.1.2, and each
release is archived on Zenodo with a DOI.

1.2. Features:

- an icon library of 323 openly licensed science icons, searchable and filtered
  by category;
- a New canvas dialog (slide, square, A4, custom sizes, background colour,
  optional grid) and templates;
- rectangles, ellipses, lines, arrows and text;
- move, resize, rotate, duplicate, undo and redo, layers, snapping to guides;
- PNG export at 1×, 2× or 3×, rendered offscreen;
- save and open project files, asking before closing with unsaved changes or
  saving over another project's file;
- `labcanvas-cli`, which runs the same commands as the panels without a window,
  and `labcanvas-cli mcp` for agents, which refuses to start without
  `--automation-read-root` and `--automation-write-root`.

1.3. It is one crate of about 13,800 lines of Rust, with 46 tests. CI runs
through storytold/craft-common-actions: `cargo fmt --check`, clippy with
`-D warnings`, and the tests and a release build on Linux, macOS and Windows,
with craft-fonts required. Hands-on use so far has been on macOS.

## 2. Assets and licences

2.1. Icons: 230 from Bioicons (229 `CC0-1.0`, 1 `CC-BY-4.0`), 36 from the
Reactome Icon Library (`CC-BY-4.0`) and 57 from the DBCLS Togo Picture Gallery
(`CC-BY-4.0`). All three identifiers are on `standards/licences.md`. Every icon
has a row in `ATTRIBUTION.md`, pinned to the upstream revision it was checked
against (a git commit for Bioicons and Reactome; the archive date and SHA-256
for the Togo archive, which has no revisions). The CC BY notices are in
`NOTICE` and in the app's Image credits dialog. A test fails if two icons are
the same picture, and the catalogue script replaces any saved icon that no
longer matches its source.

2.2. Font: Inter (`OFL-1.1`) is no longer in the repository. `build.rs` reads it
from storytold/craft-fonts through `CRAFT_FONTS_DIR`, as `standards/licences.md`
§Fonts asks; without it the app uses egui's default font.

2.3. Dependencies: eframe, egui, resvg, tiny-skia, fontdue, winit, serde,
serde_json, log, and craft-libs crates at one `rev`. A `cargo deny` licence
check is not in place yet.

2.4. Naming: the README and UI name no other company's product
(`standards/naming.md`). The app name was checked on 2026-12-11 against the USPTO
register, TMview (EUIPO and national offices) and the WIPO Global Brand
Database: no "LabCanvas" mark was found. Similar marks exist in class 42
(CANVAS LAB and CANVASLAB.COM in Mexico, CollabCanvas in the Benelux,
"Innovation lab canvas" in France), listed for owners to weigh under rule 5.
The record is in `docs/feature-names.md`.

## 3. Decision

3.1. Add LabCanvas to the Craft apps.

3.2. A maintainer creates `storytold/labcanvas` and imports the history of
sachinharle/labcanvas, keeping its authorship.

3.3. Before its first release from storytold, the app meets the shared rules in
`standards/app-agents.md`. Since this RFC was opened, the repository has moved
Inter to craft-fonts, added the CLI and MCP interface, put user-facing text
through the translation system, switched CI to craft-common-actions, and added
keyboard reach, accessible names and a high-contrast palette. What is left,
each its own PR:

- a `cargo deny` licence check against `standards/licences.md`;
- a review against `standards/accessibility.md` by a maintainer;
- hands-on testing on Windows and Linux;
- relicense as `MIT OR Apache-2.0` to match the other apps, if maintainers want
  that.

## 4. Questions for comment

4.1. Is "LabCanvas" acceptable, or should the app take a Craft name such as
"FigureCraft" or "LabCraft"? Either would need its own naming check.

4.2. Should the icon library live in the app, or in craft-libs (or a new
assets repository) so VectorCraft, DeckCraft and DesignCraft can use it too?

4.3. Is SVG and PDF export expected before the first release, or is PNG enough
to start?

## 5. Not in this RFC

5.1. Web/WASM builds, and any AI features through craft-ai-integrations.

5.2. Adding more icon sources; each would follow the clean-room standard.
