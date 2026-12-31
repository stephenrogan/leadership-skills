# Changelog

All notable changes to this project will be documented here.

## Unreleased

### Added

- Public-readiness package: contribution guide, security policy, code of conduct, changelog, PR template, and issue templates.
- Deterministic smoke eval runner at `scripts/run_evals.py`.
- Stronger repository validator covering frontmatter schema, catalog drift, public-copy warnings, required repo files, eval shape, and boundary assertions.
- CI matrix across Python 3.10, 3.11, and 3.12 with smoke eval artifact upload.
- Public examples and launch assets for flagship skills.

### Fixed

- `agent-output-review` and `decision-memo`: the output format now matches what the skill asks for, including the verdict and the decision record.
- `stakeholder-prewire`: a decision-maker whose people, budget or area is affected now gets early notice first.

### Changed

- README repositioned around AI-native leadership: leaders managing humans, agents, workflows, memory, and governance.
- License normalized to canonical MIT wording.
- Public copy standard tightened to reduce generic prompt-pack language.

## 1.0.0

### Added

- Initial package with 32 Agent Skills-compatible leadership skills.
- Source spine, QA report, validator, unit tests, references, templates, and eval specs.
