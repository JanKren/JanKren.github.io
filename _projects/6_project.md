---
layout: page
title: BRIDGE - From Assembly-Scale CFD to Resolved Boiling at a Spacer Grid
description: Carrying a two-fluid solution of a BWR fuel assembly into an interface-resolved simulation of one spacer grid, and back into closures for sub-channel codes
img: assets/img/publication_preview/BRIDGE.jpg
importance: 1
category: work
status: Ongoing
---

BRIDGE (_Bridging Full-Assembly coarse CFD with Detailed Boiling Flow Simulation_), funded by Swissnuclear for 2026–2027, continues the [BRAVA]({% link _projects/4_project.md %}) project. It links the two scales of boiling in a fuel assembly. Two-fluid (Euler–Euler) CFD can simulate a whole assembly, but it depends on closures for the spacer-grid pressure drop and for how the vapour spreads across the bundle. At reactor pressure these closures can rarely be checked against measurements. Interface-resolved simulations need no such closures, but they can only cover a short section of a few sub-channels, and only if they start from a realistic two-phase state.

## The Bridge Between the Scales

- **Donor**: a converged Euler–Euler solution of a boiling-water-reactor fuel assembly at 7.2 MPa, with a population balance for the bubble sizes.
- **Downscaling**: the donor solution becomes the initial and inlet conditions of a Volume-of-Fluid large-eddy simulation in T-Flows of the region around one mixing-vane spacer grid. The simulation resolves the full bundle cross-section and every vane of the grid. Each phase keeps its own momentum, and the smooth void fraction of the donor is replaced by discrete bubbles drawn from its population balance, with the same vapour volume and interfacial area.
- **Upscaling**: the resolved flow is reduced back to the quantities that sub-channel and system codes need: the spacer-grid loss coefficient, the drift-flux parameters behind the grid, and the cross-flow mixing.

## Outputs

- Abstract with B. Ničeno and Y. Sato accepted for [NURETH-22](https://www.ans.org/meetings/view-nureth2027/) (Denver, August 2027): _Interface-resolved boiling flow simulations around a BWR spacer grid bridged from Euler–Euler solutions_
- A paper on the method is in preparation

## Funding

**Sponsor**: Swissnuclear
