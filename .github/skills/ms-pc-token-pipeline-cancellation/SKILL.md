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

## Zenith Training and Brainwave Inference Context

- Perform model training locally in the configured Zenith environment. Project Brainwave is an FPGA target for inference with an already-trained model; it is not a training accelerator.
- Keep training, model conversion/compatibility, and inference/deployment as separate stages. Treat Brainwave as a possible inference destination only after training has produced an identified artifact.
- Do not assume a Zenith runner, hardware details, commands, data or artifact paths, resource limits, Brainwave model format, compiler/runtime, endpoint, service, or credentials. Follow only configuration documented in the project or explicitly supplied by the user; identify missing requirements instead of guessing.
- Do not start or resume training, consume compute, incur costs, deploy, or invoke inference unless explicitly requested and the relevant authorized configuration is available. Do not claim target compatibility or successful execution without validation evidence.
- Protect datasets, checkpoints, model artifacts, and credentials; keep them in authorized locations, preserve existing outputs, and respect applicable data/model licenses and approvals.
