---
layout: page
title: LESTO - Fission-Product Transport in Lead-Cooled Reactors
description: Coupled CFD and chemical-equilibrium modelling of fission-product release and deposition in lead-cooled fast reactors (Euratom)
img: assets/img/publication_preview/LESTO.jpg
importance: 2
category: work
status: Ongoing
github: https://github.com/Niceno/LESTO
related_publications: true
---

[LESTO](https://cordis.europa.eu/project/id/101166337) (_LEad fast reactor Safety design and TOols_) is a Euratom research project (2024–2028) of European research centres, universities and industry on the safety of lead-cooled fast reactors. In its work package on coolant chemistry and materials, PSI models the release of fission products from the lead coolant. I develop the coupled CFD and thermodynamics models together with B. Ničeno.

## Why Fission Products in Lead

If a fuel pin fails, volatile fission products such as iodine and tellurium can enter the lead or lead–bismuth coolant, leave it as vapour and deposit on colder surfaces. Thermal-gradient columns identify these species by where they deposit along a tube with a falling wall temperature. Predicting the deposits needs both the gas-phase chemistry and the transport to the wall.

## Coupled CFD and Chemical Equilibrium

- An OpenFOAM model of thermal-gradient columns, in which nine Pb–Bi–I gases are carried by laminar helium and kept in chemical equilibrium by the GEMS3K Gibbs-energy minimiser and an element-potential solver
- Reversible exchange with four wall deposits through a Hertz–Knudsen–Schrage law, connected to the cell centre through the half-cell diffusion resistance so that it is second-order accurate; the elements are conserved
- Compared without tuning with eight published experiments: in five PbI₂ experiments every deposition onset lies within 2 cm of the measured one, with a root-mean-square deviation of 18 K against 35 K for two published models
- A wall Damköhler number of order 10³ shows that radial diffusion, not interfacial kinetics, limits deposition, so the deposits are set by the vapour pressure, wall temperature, flow and source; how the iodine divides between the iodides follows the thermodynamic data

## Code

The solver ([v1.0.0](https://github.com/Niceno/LESTO/tree/v1.0.0)) and the records of the paper runs ([paper-runs](https://github.com/Niceno/LESTO/tree/paper-runs-2026-11-12)) are on GitHub.

## Next Steps

- Tellurium release from lead–bismuth eutectic
- Fast surrogate and reduced-order models for fission-product transport in reactor-scale simulations

## Results

The model and its comparison with experiments are described in {% cite krenIodineDepositionThermal2026 %}.

## Funding

LESTO has received funding from the Horizon Europe – Euratom programme under grant agreement No 101166337. The contribution of PSI is funded by the Swiss State Secretariat for Education, Research and Innovation (SERI).
