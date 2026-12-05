# Design: Kiro project context in the repository

Add durable, human-readable project steering under `.kiro/steering/` for the product mission, technology constraints, and repository workflow. Add this specification under `.kiro/specs/submission-readiness/` to record why the context exists and how to verify it.

No runtime application code or dependencies need to change. The existing `.gitignore` does not ignore `.kiro/`; keep it that way. Verify the files are visible to Git and commit them on a working branch.
