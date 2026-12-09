---
id: TASK-5
title: Remove GeminiProvider.STYLE_TRANSFER_MODEL default model
status: In Progress
assignee:
  - '@claude'
created_date: '2026-11-11T15:02:00Z'
updated_date: '2026-12-09T15:02:29Z'
labels:
  - gemini
  - opus
dependencies: []
priority: medium
type: chore
ordinal: 5000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
CLAUDE.md states there is no default model anywhere because model names go stale, enforced in BaseImageProvider.validate_params. GeminiProvider.style_transfer violates this with 'model = model or self.STYLE_TRANSFER_MODEL' (gemini-3-pro-image-preview). The CLI already requires --model for style-transfer, so only library callers relying on the implicit default are affected — note it as a breaking change in the CHANGELOG.

**Delegation:** can be delegated to Opus — scope and expected behaviour are fully specified here; no open design decision.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 GeminiProvider.style_transfer (and Vertex) raises the standard 'model must be specified' ValueError when model is None
- [ ] #2 STYLE_TRANSFER_MODEL constant is removed and tests updated
- [ ] #3 CHANGELOG notes the breaking change
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Remove STYLE_TRANSFER_MODEL; style_transfer validates model like generate (ValueError when None). 2. Update tests and README examples that name the shut-down gemini-3-pro-image-preview. 3. CHANGELOG breaking-change note, CLAUDE.md exception removed. 4. just check.
<!-- SECTION:PLAN:END -->
