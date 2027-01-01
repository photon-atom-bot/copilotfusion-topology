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
