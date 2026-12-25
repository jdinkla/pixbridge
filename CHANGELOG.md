# Changelog

All notable changes to pixbridge are documented in this file.

## [Unreleased]

## [0.2.8] - 2026-12-26

### Fixed

- OpenAI: requests now ask for an opaque background. With the API default (`auto`)
  the GPT Image models sometimes returned a PNG with see-through areas.

## [0.2.7] - 2026-12-25

### Changed

- Gemini and Vertex accept up to 14 reference images per request, the limit Google
  documents for Nano Banana 3, instead of 6. Extras are still dropped with a warning.

## [0.2.6] - 2026-12-09

### Changed — Gemini style transfer requires a model (breaking)

- `GeminiProvider.style_transfer` (and Vertex) no longer falls back to a
  built-in model when `model` is omitted; it raises the same `ValueError` as
  generation. The fallback was `gemini-3-pro-image-preview`, which Google shut
  down on 2026-06-25, so callers relying on it were already failing at the API.
  The CLI has always required `--model`.

## [0.2.5] - 2026-12-09

### Added — GPT Image 2.6

- Add the GPT Image 2.6 `complexity` option (`low`/`medium`/`high`):
  `--complexity` on `pixbridge generate` and `complexity=` on
  `ImageClient.generate_image` / `generate_image_with_references`. Rejected
  locally for other models and providers; not sent when omitted.
- Support GPT Image 2.6 Flare and Sunburst (`gpt-image-2.6-flare`,
  `gpt-image-2.6-sunburst`) in generation and reference editing, with the same
  quality levels and size rules as 2.5.

### Changed — OpenAI: explicit size now wins over aspect ratio (behaviour change)

- An explicit `size` (WxH or preset) passed to `ImageClient` or `--size` on the
  CLI is now sent to OpenAI unchanged. Previously the OpenAI provider let
  `aspect_ratio` take precedence, and because `ImageClient` infers an aspect
  ratio from every size (and `pixbridge generate` always has one from the prompt
  YAML), the size was always replaced by the aspect-ratio default: `3840x2160`,
  `2160p` and `1080p` all produced `2048x1152`, so 4K was unreachable.
  `aspect_ratio` now maps to a size only when no size is given.
  **Callers that pass both `size` and `aspect_ratio` to OpenAI will now get the
  requested size** — check cost/latency if you were passing a large size that
  was silently being ignored. An invalid explicit size (e.g. `1920x1080`, not
  divisible by 16) now raises `ValueError` even when an aspect ratio is also
  given, instead of being replaced.
- OpenAI presets are now true 16:9: `720p` → `1280x720`, `1080p` → `2048x1152`
  (1920x1080 is not a valid OpenAI size; this is the next true-16:9 size up).
  Both were `1536x1024` (3:2) on paper and `2048x1152` in effect. `2160p` →
  `3840x2160` is unchanged on paper and now actually reaches the API.
- OpenAI `4:3` → `1536x1152` and `3:4` → `1152x1536` (were `1536x1024` /
  `1024x1536`, which are 3:2 / 2:3). `3:2` and `2:3` keep those sizes.

### Fixed — saved images are no longer re-encoded

- `ImageClient.generate_image`, `generate_image_with_references`,
  `style_transfer_image` and the consistency check now write the provider's
  bytes to disk unchanged when the file extension matches the returned image
  format, instead of re-encoding through PIL at default settings (which
  discarded `output_compression`, added a second lossy pass for JPEG/WebP and
  stripped metadata). The data is still fully decoded first, so corrupt images
  raise before a file is written. Conversion only happens when the target
  extension differs from the returned format (e.g. `style_transfer_image` to
  an `output_path` with another extension).

### Changed — reference-image errors raise instead of being dropped (behaviour change)

- Gemini/Vertex `generate_with_references` now raises `FileNotFoundError` for a
  missing reference image (matching OpenAI) instead of silently skipping it.
  Every supplied path is checked, including ones beyond the 6-image cap.
- Gemini/Vertex log a warning when more than 6 reference images are passed
  (still truncated to 6); `metadata["reference_images"]` lists only the
  references actually sent.
- `ImageClient.generate_image` raises `ValueError` when
  `default_reference_images` is set but the provider does not support reference
  images, instead of silently generating without them (consistent with
  `generate_image_with_references`).

## [0.2.4] - 2026-09-11

- Support GPT Image 2.5 Flare and Sunburst, including their 2026-09-08 snapshots,
  in generation and reference editing. Add model-specific `xhigh` and `max`
  quality validation and expose all six quality options in the CLI.
- Enforce OpenAI's total pixel limits (655,360–8,294,400) in size validation.
- Preserve GPT Image 2 support and the existing low-quality default.

## [0.2.3] - 2026-07-12

### Added — task label and subject in usage-log entries

- `ImageClient.generate_image`, `generate_image_with_references`, and
  `style_transfer_image` accept two new optional keyword arguments,
  `usage_task` and `usage_subject`, that only affect the usage-log entry:
  `usage_task` overrides the entry's `task` field (default remains
  `"image"`), and `usage_subject` adds a `subject` field, typically the
  caller's deterministic target filename (e.g. `ref-alice.png`,
  `scene-001.png`). When `usage_subject` is omitted the field is absent, so
  existing log consumers and call sites are unaffected.
- Motivation: consumers rename the UUID temp file after generation, so the
  log had no way to tie an entry to its output image — reference-sheet
  generations were indistinguishable from story frames, and a sheet that was
  generated but never consumed appeared nowhere in the log.

## [0.2.2] - 2026-06-20

### Added — relax OpenAI output moderation

- The OpenAI provider now sends `moderation="low"` on `images.generate` by
  default. A new `ProviderCapabilities.default_moderation` (set to `"low"` for
  OpenAI) is resolved in `generate()`, which also accepts an optional
  `moderation` argument to override it (`"auto"` restores the strict default).
  This loosens OpenAI's stricter API-side *output* moderation so dark or
  literary content (violence, peril) is not over-blocked relative to the
  consumer app.
- Applies to text-to-image only: `images.edit` (the reference-image /
  identity-locking path used by `generate_with_references`) does not accept a
  `moderation` parameter, so reference-based generations still use the API
  default.

## [0.2.1] - 2026-06-18

### Fixed — style can no longer hijack the consistency-check scene

- `build_consistency_prompt` now states the scene imperatively (`Depict
  exactly this scene: ...`) and wraps the style block with an explicit scope
  clause: the style governs only the look (medium, palette, lighting, texture,
  composition), not the subject or action, which are set by the scene. A
  trailing reminder reinforces it for recency.
- Without this, a long or subject-heavy style preset could outweigh a short
  scene description and override it (e.g. a photoreal-prehistoric preset
  rendered a mammoth hunt over a neutral test scene). Scene and style text are
  still both present verbatim — this only reframes, never drops, either input.

## [0.2.0] - 2026-06-13

### Changed (breaking) — a model must always be specified

- There is no longer any default model. Every generation requires an explicit
  model:
  - **CLI:** `--model` is required on `generate`, `style-transfer`, and
    `consistency-check`. Omitting it prints `--model is required` and exits 1.
  - **Library:** pass `model=` to the `ImageClient` generation methods; omitting
    it raises `ValueError` (enforced centrally in
    `BaseImageProvider.validate_params`).
- Rationale: model names churn, so the library no longer ships a baked-in
  default that could silently go stale.

### Removed (breaking)

- `ProviderCapabilities.default_model` — the hardcoded per-provider default.
- `model_config.yaml`, the `config.py` loader (`load_model_config`,
  `get_configured_model`), and the `--config` / `-c` CLI flag. Provider model
  defaults are no longer read from a config file.

Migration: replace reliance on the default/config with an explicit
`--model <name>` (CLI) or `model="<name>"` (library) on every call.

## [0.1.1] - 2026-06-13

### Added — configurable style-preset directory

- `ImageClient(style_presets_dir=...)` lets callers point style-transfer preset
  lookup at any directory instead of the cwd-relative `prompts/style-transfer`.
- New `PIXBRIDGE_STYLE_PRESETS_DIR` environment variable overrides the default
  directory globally; the `style-transfer` and `consistency-check` CLI commands
  gain a `--styles-dir` flag. Resolution order: explicit argument →
  environment variable → `prompts/style-transfer`.
- `_resolve_style()` and `list_style_presets()` accept an optional `preset_dir`.

This removes the prior hard dependency on running from a directory that happened
to contain `prompts/style-transfer`.

## [0.1.0] - 2026-06-13

First open-source release (renamed from the internal `image-genpy` package).

### Changed (breaking) — OpenAI size handling

- **`--aspect-ratio 9:16` now resolves to `1152x2048`** (was `1024x1536`, which is
  actually 2:3). Callers wanting the previous behavior should pass
  `--aspect-ratio 2:3` or an explicit `--size 1024x1536`.
- **`--aspect-ratio 16:9` now resolves to `2048x1152`** (was `1536x1024`, which is
  actually 3:2). Callers wanting the previous behavior should pass
  `--aspect-ratio 3:2` or an explicit `--size 1536x1024`.
- Cost impact for callers consuming the new defaults: roughly 50% more pixels,
  ~50% higher token cost (e.g. ~$0.005 → ~$0.008 per low-quality 9:16 image).

### Changed — OpenAI size validation is now rule-based

- `OpenAIProvider.validate_params` no longer checks `size` against a hardcoded
  five-element allowlist. Any WxH meeting gpt-image-2's actual rules is
  accepted:
  - both dimensions divisible by 16,
  - aspect ratio in `[1:3, 3:1]`,
  - `max(W, H) ≤ 3840`.
- `ProviderCapabilities.sizes` for OpenAI now lists *recommended* sizes (for
  docs/autocompletion); validation accepts any rule-conformant size beyond the
  list.
- `size_resolver._resolve_wxh` for the OpenAI provider no longer silently snaps
  invalid sizes to the nearest allowed one. Invalid sizes now raise
  `ValueError`. The silent-snap behavior had been masking a bug where
  `1080x1920` (and other 9:16-ish but non-/16 dimensions) was downgraded to
  `1024x1536` (which is actually 2:3).

### Added

- `pixbridge.providers.openai.validate_openai_size(size)` and
  `is_valid_openai_size(size)` helpers exposed at the module level.
- Explicit `"3:2"` and `"2:3"` aspect-ratio aliases for the legacy
  `1536x1024` / `1024x1536` mappings.
- True 9:16 (`1152x2048`) and 16:9 (`2048x1152`) recommended sizes in
  `OpenAIProvider.capabilities.sizes`.
