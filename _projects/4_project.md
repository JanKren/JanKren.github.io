---
layout: page
title: BRAVA - Boiling Flow CFD for Nuclear Fuel Assemblies
description: Sharp-interface boiling simulation on unstructured polyhedral meshes, towards fuel assemblies with spacer grids
img: assets/img/publication_preview/BRAVA.png
importance: 3
category: work
status: Finished
github: https://github.com/JanKren/tflows-unstructured-boiling
related_publications: true
---

BRAVA (_Boiling flow in Realistic fuel Assemblies: modelling and Validation of Advanced CFD codes_), funded by Swissnuclear in 2024–2025, developed CFD for boiling flows in nuclear fuel assemblies. Boiling is a multi-scale problem: individual bubbles form and detach at the heated rod surface, while safety questions concern the void distribution across a whole fuel assembly. The work continues in the [BRIDGE]({% link _projects/6_project.md %}) project.

## Eulerian Simulations

At the assembly scale the project uses an Eulerian approach, which predicts space- and time-averaged void fraction. It is efficient enough to simulate entire fuel assemblies, and it is validated against the DEBORA boiling benchmark and 2×2 and 3×3 rod bundles at conditions representative of nuclear power plant operation.

## Interface-Resolved Boiling on Unstructured Meshes

Eulerian models rely on closure relations for wall boiling and interfacial heat transfer. Interface-resolved simulations compute phase change directly from the temperature field at the bubble interface, without empirical closures. Fuel assemblies with spacer grids need unstructured, polyhedral meshes, while interface-resolved phase-change models are still developed mostly on structured grids. In BRAVA I developed a sharp-interface method for the unstructured finite-volume code T-Flows:

- Algebraic Volume-of-Fluid transport combined with geometric interface reconstruction, on arbitrary polyhedral meshes
- The phase-change rate follows from the interfacial temperature gradient, with the saturation condition imposed inside the least-squares gradient stencil
- Validated on the Stefan and Sucking problems, the static droplet and three-dimensional Scriven bubble growth, on structured and polyhedral meshes
- On Cartesian meshes the growing bubble deforms towards the cube diagonals; the deformation was traced to the volume-fraction transport, and polyhedral meshes do not accumulate it

## Outputs

- The method paper {% cite krenSharpInterfaceVOF2026 %}, in revision at _Computers & Fluids_
- Oral presentation at the APS Division of Fluid Dynamics Annual Meeting 2025 {% cite krenHighFidelityBoiling2025 %}
- Abstract accepted for [ICNMMF-6](https://ge.iitm.ac.in/icnmmf-6) (Chennai, January 2027) on algebraic and geometric VOF methods on polyhedral meshes
- The implementation (branch `release`) and the case set-ups of the paper (branch `paper-runs`) are public at [JanKren/tflows-unstructured-boiling](https://github.com/JanKren/tflows-unstructured-boiling)

## Funding

**Sponsor**: Swissnuclear
