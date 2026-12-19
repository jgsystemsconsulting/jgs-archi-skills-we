<!-- Copyright (c) 2026 JG Systems Consulting Ltd. See LICENSE. -->
<!-- SPDX-License-Identifier: MPL-2.0 -->

# Job 02: Brownfield Change Replay

```text
/archi-orchestrator

Run a brownfield change replay on models/hatherley-plate-target.archimate:
"Refactor Order Identity Sync Service in Target Application & Integration to an
ApplicationFunction and rename Order Identity Payload to Canonical Order Event
Payload without duplicating PlantGate."

1. Discover current inventory and run helpers/nl_change_impact.py to compute
   affected_views, affected_elements, and must_reuse_element_ids.
2. Present the View Plan and demonstrate Plan Gate refusal (abort leaves
   element, relationship, and view counts unchanged).
3. After explicit approval, execute the safe in-place refactor using
   update-element and change-element-type (outside batch), reusing existing
   element IDs.
4. Re-run validate-model (0 errors) and assess-layout, and export
   docs/runs/target/brownfield-after.png.
```
