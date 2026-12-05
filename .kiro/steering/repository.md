# Repository map and workflow

- `src/lightstream/`: application modules, CLI, GUI, stream orchestration, profiles, and supporting features.
- `tests/`: Python unit and regression tests; `tests/golden/` contains expected configuration and command fixtures.
- `web/`: optional static web companion and its Node tests.
- `docs/`: user guides, architecture notes, release status, and verification evidence.
- `tools/`: build, benchmark, and maintenance utilities.

## Change workflow
1. Read the relevant implementation and its tests before editing.
2. Keep changes focused; add or update regression tests for behavioral changes.
3. Never claim real-device or platform validation based only on mocks or local unit tests.
4. Do not put credentials, generated release binaries, local configuration, or machine-specific data in source control.
5. Keep `.kiro/` tracked and do not add it to `.gitignore`; it contains project context and Kiro specifications.
