# Technology steering

- The core application is Python 3.8+ and intentionally has no required Python runtime dependencies.
- FFmpeg is an external executable invoked by LightStream; do not assume it is bundled or available in every test environment.
- The desktop UI is implemented in Python. The optional web companion is static HTML, CSS, and JavaScript.
- Keep platform-specific behavior isolated and report unsupported or unverified behavior honestly.
- Use the repository's existing standard-library-first patterns unless a dependency has a clear, documented benefit.
- Run focused tests for changed behavior, then the full Python test suite when feasible. Web companion tests are Node's built-in test runner tests under `web/test/`.
