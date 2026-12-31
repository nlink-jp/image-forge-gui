# Changelog

All notable changes to this project are documented here.
The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

### Fixed

- Release archives no longer contain the absolute paths of the machine that built
  them (`strip -S` before signing), and `make verify-release` refuses an
  archive that does.

## [0.17.1] - 2026-12-21

### Changed

- **Bundles image-forge v0.35.1.** Manage Models offers `anima-gem-v3`
  (Anima-Gem-2.9B v3), the release its author now recommends for generation;
  the earlier versions stay installable under their names. It is flagged for
  licence review: it merges third-party weights whose own terms the model card
  does not state.

## [0.17.0] - 2026-12-19

### Changed

- **Bundles image-forge v0.35.0**, which moves its engine to a current
  stable-diffusion.cpp. Manage Models offers the new models of that release:
  FLUX.2 [klein] 4B and its base model (Apache-2.0), Qwen-Image-2.1 Turbo
  (about 2 minutes where Qwen-Image-2.1 takes 20; research-only weights),
  Z-Image base, Illustrious XL v2.0, Juggernaut XL Ragnarok, newer versions
  of the Anima models, and two Anima LoRA updates. Older versions stay
  installable under their names. Progress now reads `starting` and
  `loading the model (n/m tensors)` while a model loads on its first render.
  See the CLI's CHANGELOG.

## [0.16.0] - 2026-12-18

### Added

- **LoRA trigger words in Manage Models.** Each LoRA row — in the catalog and
  once installed — now lists its trigger words as selectable text, so you can
  see what a LoRA needs in the prompt before installing it. Until now they were
  shown only in the Composer, after the LoRA was installed and picked. The
  catalog's `trigger_words` field is now decoded.

## [0.15.0] - 2026-12-18

### Changed

- **Bundles image-forge v0.34.0.** Manage Models now offers **Anima-Gem-2.9B**
  (`anima-gem`), a 2.9B pure-2D anime model built on Anima. It shares the
  encoder and VAE of the other Anima models, so with one of them installed
  only its 5.8 GB DiT is downloaded. It is not distilled — its defaults are
  CFG 4.5 and 28 steps, about 5.5 minutes for a 1152x896 render on an M2 Max —
  and the weights are under CircleStone's non-commercial licence; the License
  panel shows the terms and the attribution. See the CLI's CHANGELOG.

## [0.14.2] - 2026-11-29

### Changed

- **Bundles image-forge v0.33.0.** What this app shows changes in one place:
  the render's progress. The bar used to fall back toward the start after
  sampling, while the image was decoded, and the status read like
  `step 140/140` for an 8-step render; it now only rises, and the status
  names the phase (`step 5/20`, `hires step 3/10`, `decoding the image`).
  The rest of that release is the CLI's MCP server, which this app does not
  use. See the CLI's CHANGELOG.

## [0.14.1] - 2026-11-28

### Changed

- **Bundles image-forge v0.32.0.** The change in that release is the CLI's
  MCP server (`image-forge mcp`), which now speaks both eras of the MCP
  protocol; the `serve` loop this app drives, the catalog and the renders are
  unchanged. See the CLI's CHANGELOG.

## [0.14.0] - 2026-11-13

### Changed

- **Bundles image-forge v0.31.0.** Manage Models now offers **Qwen-Image-2.1**
  (`qwen-image-2.1`, text-to-image) and an anime-style LoRA for it
  (`anime-fusal-qwen-image-2.1`, behind the NSFW opt-in). Both are under the
  Qwen Research License — research and evaluation only; the License panel
  shows the terms and the attribution. A Qwen-Image-2.1 render takes about 20
  minutes at its defaults on an M2 Max, and a size above 2,097,152 pixels
  (1440x1440), or a hires pass that would exceed it, is refused with the CLI's
  message, because the model renders a broken image there.
- The bundled diffusion runtime (stable-diffusion.cpp) is updated. Existing
  models render as before; FLUX output is visibly sharper at the same seed and
  FLUX uses less memory. See the CLI's CHANGELOG.

## [0.13.0] - 2026-11-04

### Changed

- **Bundles image-forge v0.30.0, which reads `config.toml` strictly.** An
  unknown key in the CLI's config file is now an error that names it, and
  `[mcp] workspace_root` is refused by name. The CLI's `serve` loop, which this
  app drives, now stops on an invalid config instead of running without its
  `models_dir`; the app shows the CLI's error. Correct or remove the key it
  names. See the CLI's CHANGELOG.

## [0.12.4] - 2026-11-04

### Changed

- **Bundles image-forge v0.29.3.** Its change is to the MCP server — checking
  that `work_dir` is writable no longer creates a probe file (nlink-jp/pathguard
  v0.3.1) — which this app does not use (it drives the CLI's `serve` loop).
  Nothing changes for the app. See the CLI's CHANGELOG.

### Fixed

- The release zip no longer carries AppleDouble (`._*`) entries: the app is
  zipped with `ditto --norsrc --noextattr`, so its signature survives unpacking
  with `unzip`. `make verify-release` refuses a zip that carries them.

## [0.12.3] - 2026-09-22

### Changed

- **Bundles image-forge v0.29.2.** Its change is a dependency update
  (nlink-jp/pathguard v0.3.0) with no behaviour change; the app behaves as
  before.

## [0.12.2] - 2026-09-22

### Changed

- **Bundles image-forge v0.29.1.** Its change is to the MCP server — an input
  image in a workspace is judged before anything looks for it, so whether a
  file exists no longer changes the answer — which this app does not use (it
  drives the CLI's `serve` loop). Nothing changes for the app. See the CLI's
  CHANGELOG.

## [0.12.1] - 2026-09-22

### Changed

- **Bundles image-forge v0.29.0.** Its changes are to the MCP server — path
  judgement moved to nlink-jp/pathguard, raw model paths and workspace
  directories judged — which this app does not use (it drives the CLI's `serve`
  loop). What reaches the app: a relative `XDG_DATA_HOME` or `XDG_CONFIG_HOME`
  is now ignored, as the XDG spec says. See the CLI's CHANGELOG.

## [0.12.0] - 2026-09-22

### Changed

- **Bundles image-forge v0.28.0.** A LoRA or ControlNet made for another
  architecture than the model is refused before anything loads, `--arch` is
  validated, and the hires upscaler default is described correctly. See the
  CLI's CHANGELOG.

### Fixed

- **An SD1.5 LoRA could vanish from the Composer.** LoRAs and ControlNets were
  filtered by the model's recorded architecture, which for a model imported
  without `--arch` is a guess from its name — SDXL whenever the name matches
  nothing. The Composer now hides one only when both architectures are facts
  (the CLI's `arch_trusted`), the same rule the CLI applies before a render.

- **The bundled-CLI check compares exactly, not as a substring.** `CLI_VERSION`
  was matched with `grep -F`, so a development build of the pinned version
  (`v0.3.1-3-g<sha>-dirty` against `v0.3.1`) passed, a pin that was not a release
  tag passed, and an empty pin passed everything — `grep -F ""` matches any
  output. The gate now requires the CLI to be present, the pin to be a release tag,
  and the version the binary reports to equal it.

## [0.11.1] - 2026-09-21

### Changed

- **Bundled CLI updated to image-forge v0.27.0, which corrects a model licence
  this app was showing.** `anima-turbo` was reported as "NVIDIA Open Model
  License: commercial OK" — the terms of the base model Anima was trained from —
  while the weights it downloads are CircleStone Labs' Non-Commercial License
  v1.2: non-commercial, non-production use only (generated outputs may still be
  used commercially). Manage Models reads those terms from the bundled CLI's
  catalog, so the app was making the wrong claim, and **updating the CLI
  separately could not fix it**: a release .app resolves its bundled copy first
  and ignores `$IMAGE_FORGE_BIN`. Also corrects `controlnet-canny-sd15`
  (OpenRAIL, not CreativeML OpenRAIL-M) and states both licence statements that
  exist for `illustrious-xl-v1`.

### Fixed

- **The release build is linked against the current SDK again.** macOS reads
  `LC_BUILD_VERSION`'s `sdk` field to decide which generation of window chrome
  to draw an app with, and since the Xcode 27 / Swift 6.4 toolchain `swift
  build` stamps that field with the deployment target instead — so a build made
  here would have declared an SDK years old and rendered with the previous
  design (square window corners). `make build` now passes `-platform_version`
  explicitly, with the deployment target read from `Package.swift` so it is
  stated once, and `make verify-release` refuses a bundle whose linked SDK is
  not the current one. Nothing published was affected: every earlier release
  predates the toolchain update.
- **Release packaging is gated on a notarization marker**, written only on
  `Accepted and stapled`, so the notarize script's fail-open path (there so a
  contributor without credentials can still build) cannot reach an upload.
- **`make verify-release` now checks which CLI is inside the bundle.** It
  verified the notarization marker, the stapled ticket, the release zip and the
  linked SDK, but not the one thing that decides what the app does: nothing
  compared `Contents/Resources/image-forge --version` against the CLI version
  the release claims to ship. A bundle built against a stale binary passed every
  gate. `CLI_VERSION` in the Makefile now states it and the gate enforces it.

## [0.11.0] - 2026-08-02

### Changed
- **Bundled CLI updated to image-forge v0.25.0**, which adds `models relocate` and
  the `missing_files` signal this release depends on.

### Fixed
- **Models that can't load are no longer offered.** After moving image-forge's
  `models_dir` without re-pointing its registry, Manage Models still listed every
  model as installed while generation failed against the old directory — the CLI
  reported registry state without checking the files, and the app believed it. The
  app now reads `missing_files` from `models list --json` (image-forge ADR-0008,
  requires the matching CLI) and keeps such models out of the model, LoRA,
  ControlNet, and upscaler pickers. The Model section says how many can't load and
  what to do (`image-forge models relocate --apply`, or mount the volume), and
  Manage Models flags each one with its absent paths so it can be seen and removed.

## [0.10.0] - 2026-07-20

### Added
- **Choose how a batch stops.** Cancelling a batch that still has images queued
  now asks: **Stop Now** (the previous behaviour — terminate the engine, discarding
  the render in progress) or **Finish Current Image** (let the in-flight image
  complete and land in the gallery, dropping only the queue). The graceful stop
  leaves the engine and its loaded model alone, so nothing is thrown away and no
  reload is paid. A single-image generation is unambiguous and still stops at once.
- **Batch progress in the status bar** — `3/50 — <engine message>`, with the
  progress bar tracking the batch as a whole rather than the current image.

### Changed
- **Batch count raised from 16 to 50.** Images render one at a time, so a bigger
  batch is a longer unattended run rather than more memory pressure.
- **Batch requests are now submitted one at a time** instead of being written to
  the engine's stdin all at once. `image-forge serve` renders strictly serially,
  so this costs nothing — and it is what makes the graceful stop possible: the
  queue lives in the app, where it can still be cancelled, rather than in a pipe
  the app can't take anything back from.

## [0.9.3] - 2026-07-19

### Fixed
- **Deleting from a library on a volume with no Trash now works.** When the active
  library lived on an SMB / network-mounted volume, "Move to Trash" failed
  silently — macOS cannot put files in the Trash on such volumes, so the images
  stayed on disk and in the gallery. Delete now detects the failed items and asks
  a second time to remove them **permanently** (an explicit, cannot-be-undone
  confirmation) instead of stranding them. A mixed selection splits cleanly: files
  on a Trash-capable volume go to the Trash, the rest escalate to permanent delete.

## [0.9.2] - 2026-07-14

### Changed
- **Bundled CLI updated to image-forge v0.24.0.** No app behaviour change — the
  new `models pull --kind/--arch/--trigger` overrides (for typing a non-catalog
  LoRA/ControlNet at pull time) are a CLI-only surface the GUI doesn't drive.
  Refreshed so the bundled CLI matches the standalone image-forge v0.24.0 release
  instead of shipping an older build.

## [0.9.1] - 2026-07-12

### Changed
- **Release archive renamed** from `ImageForgeGUI-vX.Y.Z-macos-arm64.zip` to
  `image-forge-gui-vX.Y.Z-darwin-arm64.zip`, aligning the tool name (kebab-case
  repo name) and OS token (`darwin`) with the org-wide Release Archive Standard
  (`nlink-jp/.github` CONVENTIONS.md). The archive still contains the notarized,
  stapled `ImageForgeGUI.app`. image-forge-gui is a native SwiftUI app and
  remains **darwin/arm64 only**.

No change to the app's behaviour — a packaging / release-naming change.

## [0.9.0] - 2026-07-12

### Added
- **Open a model's source page from Manage Models.** Every model row (installed and
  catalog) now has a compass/Safari button that opens the model's Civitai model page
  or Hugging Face repo in the browser, so you can read the model card without
  searching for it. The URL comes from the CLI's new `page_url` field in
  `models list --json` (image-forge ≥ v0.23.0), decoded onto `ModelInfo`/`CatalogEntry`.

### Changed
- **Bundled CLI updated to image-forge v0.23.0** (adds `models open` / `page_url`,
  which this feature relies on).

## [0.8.1] - 2026-07-12

### Changed
- **Bundled CLI updated to image-forge v0.22.0.** No app-code changes — this refresh
  brings the new catalog models into the app's model list (Manage Models / Composer):
  the Anima checkpoints `anima-yume` and `nova-anime-am` (Civitai DiT + shared Anima
  encoders/VAE) and the Illustrious SDXL checkpoints `akium-ijin` and `akium-lumen`.
  The CLI also gained the ability to source a multi-component model's DiT from Civitai
  (`civitai:<versionId>`), which is what the new Anima entries use.

## [0.8.0] - 2026-07-12

### Added
- **Inpaint: paint a mask on the init image** (#4). With an init image set, toggle
  "Inpaint: paint the area to regenerate" and paint directly on the image (brush /
  eraser, adjustable size, clear, invert). The painted area is shown as a uniform
  translucent red overlay, with a brush-size ring at the cursor; a legend and a
  live caption spell out that red = regenerated / unpainted = kept (Invert flips
  it). The mask is exported at the init image's exact pixel size (white = regenerate,
  black = keep) and sent as the serve `mask` field. Mask rendering is pure/unit-
  tested, and a gated integration test runs a real base → mask → inpaint round-trip.
  Inpaint is no longer CLI-only.
- The **model name** now shows in the gallery inspector and the lightbox (library-
  reloaded images read it from the embedded PNG metadata).

### Changed
- **Manage Models** moved from the View menu to the App menu (next to About) — it's
  an app-level, settings-y task and was hard to find in View.
- The bottom **status bar** has a fixed height, so it no longer jumps when the
  progress indicator appears/disappears.
- Bundles **image-forge v0.21.0** (load-time `--wtype` quantization).

## [0.7.0] - 2026-07-11

### Added
- **Rename a library** from the switcher (folder menu → Rename…). Changes the
  display label only — the folder on disk is never renamed or moved. The Default
  library can be renamed too and keeps its protected first position.

### Changed
- The batch **Count** control is now a slider (1–16) instead of a stepper — easier
  to read and set at a glance. Same 1–16 range and behavior.
- Bundles **image-forge v0.20.0** (Flux/SD3.5 guidance controls in the CLI).

## [0.6.2] - 2026-07-11

### Changed
- Bundles **image-forge v0.19.0**: **FLUX.1-dev** and **SD3.5-Large** are now in the
  catalog, so they can be browsed and installed from the Manage Models window. No
  GUI code change.

## [0.6.1] - 2026-07-11

### Changed
- **Manage Models "Remove" now passes `--confirmed-by-frontend`** to `models rm
  --purge`. image-forge v0.18.1 gates destructive deletes behind an interactive
  "yes" and refuses from a non-TTY subprocess; the app already confirms with the
  user in its own "Delete X and its files?" dialog, so it asserts that confirmation
  to the CLI. Requires the bundled **image-forge v0.18.1** (older CLIs don't know
  the flag).

## [0.6.0] - 2026-07-11

### Added
- **In-app model management** (#3, ADR-0001). A fresh install no longer dead-ends
  into the terminal: a dedicated **Manage Models** window (View → Manage Models…,
  ⌘⇧M, or the "Get your first model…" button that replaces the Composer's empty
  picker) browses the curated catalog (`models list --catalog --json`), **installs**
  a model with a live download progress bar (`models pull`, its stderr progress
  streamed via a new `runStreaming` one-shot), and **removes** an installed model to
  reclaim its files (`models rm --purge`). Rated (questionable / explicit) models
  require a confirmation before install. `quantize` / `import` / `gc` stay in the CLI.

### Changed
- Bundles **image-forge v0.18.0** (opt-in flash attention + tiled VAE decoding for
  16 GB machines, and `models gc` / `rm --purge` disk reclamation — the latter now
  driven by the Manage Models window's Remove).

## [0.5.2] - 2026-07-11

### Fixed
- **`runOneShot` no longer risks a deadlock on large upscales** (#1). It drained
  stdout to EOF before reading stderr, so a chatty `upscale` (progress streams to
  stderr) could fill the ~64 KiB pipe buffer and hang the app. stdout and stderr
  are now drained concurrently.
- **Error events no longer leak in-flight entries** (#2). A serve `error` freed a
  `pending` slot but never removed the request from `inFlight` (it had no key). The
  bundled serve now sends the failing request's `output`, which the GUI uses to
  remove the exact entry; `settle()` and the engine-stopped path also reconcile
  `inFlight` so it always tracks `pending`.
- Bundles **image-forge v0.17.1** (batch-seed, in-flight-cancel, and
  sampler/scheduler-validation fixes).

## [0.5.1] - 2026-07-11

### Fixed
- Bundles **image-forge v0.17.0**, which makes **SDXL ControlNet** work
  (`controlnet-canny-sdxl`). The Composer's ControlNet section already arch-filters,
  so once you `models pull controlnet-canny-sdxl` it's offered for SDXL bases — no UI
  change. (v0.5.0 bundled v0.16.0, where SDXL ControlNet couldn't load.)

## [0.5.0] - 2026-07-11

### Added
- **ControlNet section in the Composer.** Steer generation by a control image's
  structure: pick an **architecture-compatible ControlNet** (arch-filtered to the
  base model, like LoRAs — an SDXL base is never offered an SD1.5 ControlNet),
  drop or choose a **control image**, set a **strength**, and toggle **Canny edge
  preprocessing**. The control model's license/credit shows in the License section
  like any other model, and a note flags that switching the ControlNet reloads the
  base model. Only **SD1.5** ControlNet ships today (`controlnet-canny-sd15`); the
  section is empty for a base with no compatible ControlNet and points at
  `models pull`. Sent over the existing serve protocol (`control_net` / `control` /
  `control_strength` / `canny`) — the fields go out only as a complete set.
- Bundles **image-forge v0.16.0** (the first ControlNet catalog entry).

## [0.4.1] - 2026-07-11

### Fixed
- Bundles **image-forge v0.15.1**, which corrects **`z-image-turbo`'s license**:
  it is **Apache-2.0** (permissive), not the `review-license` shown in v0.4.0. The
  License section now reflects that — no spurious restriction warning for it.

## [0.4.0] - 2026-07-11

### Added
- **LoRA trigger words in the Composer.** A LoRA usually only takes effect when
  specific tokens are in the prompt — miss them and it loads and silently does
  nothing. Each LoRA row shows its trigger words, and the section gathers the
  selected LoRAs' triggers (de-duplicated) into one place:
  - a **read-only, selectable box with a Copy button** holds just the trigger
    words, so they're easy to paste in;
  - **Add trigger words automatically** (default on) merges them into the prompt
    **only at generation** — the prompt field is never edited, so switching or
    removing LoRAs can't pile up stale tokens. Turn it off to place them by hand.
- **License section in the Composer.** Always shows the license of the base model
  and every LoRA in use. Models with **notable restrictions** (non-commercial,
  no-derivatives, attribution, share-alike) are highlighted in orange with flag
  chips, and the section header gets a ⚠️ when any restricted model is selected —
  so you notice before sharing or selling the output. Driven by the CLI's
  structured `license_flags`, not by parsing license prose.
- **Credit to include, in the License section.** When a model in use requires
  attribution, the section shows the exact credit to give — a read-only,
  selectable box with a one-click **Copy** — combining the base model and every
  LoRA's attribution (de-duplicated). It matches the `credit` image-forge writes
  into the PNG metadata, so it's a record you can also paste wherever you share
  the image. Nothing is ever burned into the pixels.
- Bundles **image-forge v0.15.0** — a much larger curated LoRA catalog (few-step
  LCM / Lightning / DMD2, plus 12 verified Civitai style LoRAs across SDXL and the
  new **Anima** base), the `trigger_words`, and the `license_flags` / `attribution`
  these consume.

## [0.3.0] - 2026-07-09

### Added
- **LoRA support in the Composer.** A new **LoRA** section stacks any number of
  installed LoRAs, each with its own **weight** slider. The picker offers only
  LoRAs whose architecture matches the selected base model (an SDXL LoRA is never
  offered for an SD1.5 base), and switching base models drops the ones that no
  longer apply. Sent as serve's `loras: ["<path>:<weight>"]` — applied per render,
  so no model reload. When nothing compatible is installed, the section says so
  and shows how to get one (`image-forge models pull lcm-lora-sdxl`).
- Bundles **image-forge v0.13.1**, which:
  - makes LoRA / ControlNet first-class registry kinds (so the GUI can enumerate
    and arch-filter them);
  - **fixes a crash where using any LoRA killed the engine** — which, for this
    app's resident `serve` process, would have taken generation down with it;
  - **stops embedding filesystem paths in generated PNGs.** Images written by this
    app previously carried absolute paths — including
    `img2img.init: /Users/<you>/…` — which leaked your username to anyone the
    image was shared with. Models are now recorded by name. Images generated
    before this keep their old metadata; re-generate to clean them.

## [0.2.0] - 2026-07-09

Completes the two features left stubbed in v0.1.0 (img2img and gallery upscale)
and adds multi-select batch operations.

### Added
- **img2img**: an **Init image** section in the Composer — drop an image (from
  Finder or the gallery) or pick one, with a **strength** slider (engine default
  0.6); a set init image makes the next generation img2img (`init` + `strength`
  on the serve request; strength is only sent alongside an init image). A gallery
  **Use as Init Image (img2img)** action (context menu / inspector / lightbox)
  sends a picked image straight to the Composer as the init image. Reuse-all and
  New Generation clear / restore it (restored only if the file still exists).
- **Upscale**: the gallery **Upscale…** action (context menu / inspector /
  lightbox) opens a sheet to pick an installed ESRGAN model; it runs a one-shot
  `image-forge upscale` (separate from the resident engine), writes the result
  into the active library, and prepends it to the gallery. Real-ESRGAN upscales
  by its native factor (×4), so there's no scale control. A one-shot upscale is
  mutually exclusive with generation (blocked while either runs) to avoid two
  concurrent Metal loads on the 16 GB baseline; the status bar shows a spinner.
- **Multi-select gallery + batch actions**: click selects, **⌘-click** toggles,
  **⇧-click** extends a range, and a click on the empty area **deselects**. With a
  selection you can **Delete** (to the Trash,
  after a confirmation dialog), **Export** (a save panel for one, a folder picker
  for several), and **Move to Library** (relocate the files into another library's
  folder) — from a selection bar at the bottom, the right-click menu, and the File
  menu (Export ⌘E, Delete ⌘⌫).
- Tests: `ServeClient.upscaleArgs`, ⇧-click range selection, export/move collision
  suffixing.

### Fixed
- The gallery now shows each image's **actual pixel dimensions** (read from the
  PNG `IHDR` chunk) instead of the *requested* width/height from the embedded
  text metadata. The two diverge after hires or upscale — an upscaled image was
  showing its source size (e.g. 1536² for a 6144² file).
- **Upscaled images keep their prompt** on library reload: the bundled CLI is now
  **image-forge v0.12.1**, whose `upscale` carries the source's generation
  metadata (prompt / seed / params) into the output PNG. (Images upscaled before
  this — with an older CLI — have no embedded prompt and won't gain one
  retroactively; re-upscale to embed it.)
- Clicking a thumbnail now highlights it **instantly**. The single-tap selection
  was delayed while SwiftUI waited to rule out a double-tap; selection and the
  double-tap-to-lightbox are now independent gestures.

## [0.1.0] - 2026-07-08

Initial release: a working txt2img app driving the `image-forge serve` engine —
Composer (single + batch) → Gallery with live progress, prompt / full-parameter
reuse, and switchable libraries.

### Added
- SwiftPM app (macOS 14+, normal windowed app — Dock icon + standard menu bar),
  Makefile (`build` / `build-app` / `package` / `test`), Developer ID signing +
  notarization scripts (mirrors `claude-usage-lens-gui` / `quick-translate`),
  MIT license, docs.
- **serve driver** (`ServeClient`): spawns and keeps `image-forge serve` resident;
  writes one JSON request per line to stdin; reads stdout **line-by-line** (a pure,
  tested `LineBuffer` handles partial reads) and exposes decoded events as an
  `AsyncStream<ServeEvent>`; decodes leniently (skips stray non-JSON stdout);
  drains stderr to the log; surfaces process exit. One-shot `listModels()` runs
  `image-forge models list --json`.
- **Binary resolution** (`BinaryResolver`, pure + tested): bundled Resources →
  `$IMAGE_FORGE_BIN` → `~/bin/image-forge` → `PATH`.
- **Composer → Generate → Gallery** flow: model picker showing each model's
  architecture + catalog content rating with a **Safe only** toggle (hide
  questionable / explicit; diffusion models only), resizable prompt / negative
  editors, seed (fixed+increment or random `-1` per image), steps, CFG,
  width/height, hires (auto/on/off), batch count, and an **Advanced** section
  (sampler / scheduler / clip-skip overrides). `AppModel` submits N requests with
  unique output paths under the app library dir, consumes events, and appends
  finished PNGs to the session gallery with live progress.
- **Cancel generation**: while a batch runs, Generate becomes **Cancel** (⌘.). It
  terminates and relaunches the serve process (sd.cpp renders are blocking and
  can't be interrupted in place) — killing the current render and discarding queued
  items; an epoch guard keeps the old event stream from clobbering state.
- **Gallery**: `LazyVGrid` thumbnails; a selection inspector (prompt / seed / size);
  a full-size **lightbox** (double-click or View, prev/next via ←/→, reveal, Esc to
  close). **Reuse Prompt** / **Reuse All Parameters** ("make similar") and **Copy
  Prompt** / **Copy Negative Prompt** / **Reveal in Finder** from the context menu,
  inspector, and lightbox — reuse loads a gallery image's parameters back into the
  Composer (session images and library-reloaded images alike).
- **Switchable libraries**: several named library folders the user switches between
  (`LibraryStore` — ordered list + active id persisted to `libraries.json`; seeds a
  **Default** pointing at the original fixed library dir for migration). Switching
  repoints new generations and loads that folder's existing PNGs into the gallery,
  reconstructing prompt / seed / size from each PNG's embedded metadata
  (`PngMetadata`, a pure `tEXt` / `iTXt` chunk parser preferring the `image-forge`
  JSON, else the AUTOMATIC1111 `parameters` string; metadata parsing runs on a
  background task). A folder-menu **library switcher** sits atop the gallery
  (switch / New Library… / Reveal / Remove from List).
- Standard macOS menu bar with app-specific items: custom **About**, File →
  **New Generation** (⌘N) / **Export Selected…** (⌘E) / **Reveal Library in
  Finder**, View → **Refresh Models** (⌘R), Help → docs + upstream repo.
- Unit tests: `GenerationRequest` → JSON encoding (key names + nil omission),
  `ServeEvent` decoding (ready/load/progress/done/error + unknown), `LineBuffer`
  partial-read buffering, `models list --json` decoding (bare array + `--all`
  wrapper + upscaler kind), `BinaryResolver` order, `PngMetadata` chunk parsing
  (tEXt JSON + iTXt UTF-8 round-trip + A1111 fallback + no-metadata nil), and
  `LibraryStore` (seed/migration, add/switch/remove round-trip, Default/last
  protection).

### Not yet implemented
- img2img (image drop + strength) and gallery **Upscale…** (`image-forge upscale`)
  are stubbed in the UI (marked TODO in the code). inpaint / ControlNet and model
  management stay in the CLI.

[0.3.0]: https://github.com/nlink-jp/image-forge-gui/releases/tag/v0.3.0
[0.2.0]: https://github.com/nlink-jp/image-forge-gui/releases/tag/v0.2.0
[0.1.0]: https://github.com/nlink-jp/image-forge-gui/releases/tag/v0.1.0
