---
name: copilotfusion-topology
description: Map documented component relationships and dependencies, then use that map to reason about change impact. Use when mapping documented dependencies or assessing which components may be affected by a change.
---

# Copilotfusion Topology

## Topology

- Inspect relevant consumer files and, when available, upstream `.copilotfusion/src/08_Topology` before making specific claims.
- Record relationships only when supported by visible evidence; describe direction precisely and mark unclear links as unknown.
- For a proposed change, identify the affected component and its evidenced direct dependencies or dependents; separate likely impact from uncertainty.
- Keep the map scoped and do not infer runtime behavior from a relationship alone.
- Report evidence locations, impact reasoning, checks, and unknowns.

Upstream reference module: `.copilotfusion/src/08_Topology`. Inspect its current contents when that source is available; this skill does not establish implementation details.

## Zenith Training and Brainwave Inference Context

- Perform model training locally in the configured Zenith environment. Project Brainwave is an FPGA target for inference with an already-trained model; it is not a training accelerator.
- Keep training, model conversion/compatibility, and inference/deployment as separate stages. Treat Brainwave as a possible inference destination only after training has produced an identified artifact.
- Do not assume a Zenith runner, hardware details, commands, data or artifact paths, resource limits, Brainwave model format, compiler/runtime, endpoint, service, or credentials. Follow only configuration documented in the project or explicitly supplied by the user; identify missing requirements instead of guessing.
- Do not start or resume training, consume compute, incur costs, deploy, or invoke inference unless explicitly requested and the relevant authorized configuration is available. Do not claim target compatibility or successful execution without validation evidence.
- Protect datasets, checkpoints, model artifacts, and credentials; keep them in authorized locations, preserve existing outputs, and respect applicable data/model licenses and approvals.
