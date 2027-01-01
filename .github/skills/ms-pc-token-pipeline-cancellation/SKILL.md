---
name: ms-pc-token-pipeline-cancellation
description: Review token-pipeline cancellation behavior and bounded cleanup expectations. Use when checking cancellation handling for the token-pipeline validator.
---

# Ms Pc Token Pipeline Cancellation

## Token pipeline cancellation

- Inspect validator configuration and fixtures before describing cancellation guarantees.
- Focus on cancellation propagation, bounded termination, and cleanup expectations evidenced by the tests.
- Use short, deterministic fixtures; do not start long generation jobs or imply that live model cancellation was verified.
- Report the observed cancellation path, checks performed, and any unverified resource cleanup.
