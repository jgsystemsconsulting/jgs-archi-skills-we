<!-- Copyright (c) 2026 JG Systems Consulting Ltd. See LICENSE. -->
<!-- SPDX-License-Identifier: MPL-2.0 -->

# Brownfield Plan Gate Refusal Record

- **Model:** `Hatherley Plate Ltd Target & Migration` (`id-dfc774f0819f46be804bafd04b6f9f00`)
- **Change Request:** Refactor `Order Identity Sync Service` to `ApplicationFunction` and rename `Order Identity Payload` to `Canonical Order Event Payload` without duplicating `PlantGate`.
- **Pre-refusal inventory (`get-model-info`):**
  - `elementCount`: `45`
  - `relationshipCount`: `51`
  - `viewCount`: `7`
- **Plan Gate Decision:** `abort` (operator withheld approval on first pass to verify zero-mutation refusal).
- **Post-refusal inventory (`get-model-info`):**
  - `elementCount`: `45` (unchanged)
  - `relationshipCount`: `51` (unchanged)
  - `viewCount`: `7` (unchanged)
- **Subsequent approved pass:** Executed in-place via `update-element` (`id-b6270d30457a4bcea0f9106f89437b9c`) and `change-element-type` (`id-f2c5d753592346259c4e5c15b07f04aa`); counts remained `45 / 51 / 7` with `0` validation errors (`docs/runs/target/brownfield-qa.json`).
