# Requirements: Kiro project context in the repository

## Goal
Keep useful Kiro project context in the repository so collaborators and evaluation tooling can discover it at the repository root.

### Requirement 1: Root-level Kiro context
**User story:** As a repository contributor, I want Kiro context committed at the project root so Kiro-aware workflows can load it.

#### Acceptance criteria
- The repository contains a non-empty `.kiro/` directory at its root.
- `.kiro/` contains project-specific steering and a specification, rather than placeholder files.
- The contents are tracked by Git and are not excluded by `.gitignore`.

### Requirement 2: Accurate project guidance
**User story:** As a contributor using Kiro, I want guidance that reflects the real project so generated changes follow project constraints.

#### Acceptance criteria
- Guidance identifies the Python application, external FFmpeg dependency, web companion, and repository layout accurately.
- Guidance emphasizes secret handling, explicit user control of live-stream actions, test coverage, and honest reporting of unverified behavior.
- No credentials or unsupported claims of completed Kiro-generated work are added.
