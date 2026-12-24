---
id: TASK-16
title: 'OpenAI: remove gpt-image-2 before the 2027-02-10 shutdown'
status: To Do
assignee: []
created_date: '2026-12-24T12:11:31Z'
due_date: '2027-02-09'
labels: []
dependencies: []
priority: medium
type: chore
ordinal: 16000
workflow_history:
  - at: '2026-12-24T12:11:34Z'
    status: To Do
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
OpenAI shuts gpt-image-2 down on 2027-02-10. It is still in the allowlist (`src/pixbridge/providers/openai.py`), so after that date validation would accept a model that every call fails on. It is also the model used in the README and CLAUDE.md examples and in most OpenAI provider tests, including the size e2e test. Downstream packages only get the removal with a release.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 `gpt-image-2` is no longer in the OpenAI `supported_models` and is rejected by parameter validation
- [ ] #2 README, CLAUDE.md, CLI help and code comments no longer present `gpt-image-2` as a usable model
- [ ] #3 Tests use a supported model and the test suite passes
- [ ] #4 The changelog names the removal
<!-- AC:END -->
