---
layout: project
title: "MAE 3270 Torque Wrench"
description: MAE 3270 Portfolio Entry
image: /assets/images/torque-wrench/design-stress.png
---

# Torque Wrench

*MAE 3270 (Mechanics of Engineering Materials), Fall 2026 — final design project. Completed with a partner (hc2255, rd625).*

## Overview

The goal of this project was to design a non-ratcheting, 3/8 in drive, horizontally indicating torque wrench rated for 600 in-lbf. The handle works as a cantilever beam: the user's force bends it, and an indicator bar reads that deflection as torque. The more the handle deflects at the rated torque, the more sensitive and easier to read the wrench is.

The work combined hand calculations (a MATLAB script used to iterate on material and dimensions), a CAD model in Autodesk Fusion, and finite element analysis (FEA) in ANSYS.

### Requirements

| Requirement | Target |
|---|---|
| Load-point deflection at 600 in-lbf | ≥ 1 in |
| Safety factor against yield, X<sub>o</sub> | ≥ 2 |
| Safety factor against crack growth from a 0.04 in (1 mm) crack, X<sub>K</sub> | ≥ 2 |
| Fatigue safety factor, X<sub>S</sub> (±600 in-lbf, 10<sup>5</sup> cycles, fully reversed) | ≥ 1.5 |

Cost, machinability, weight, recyclability and corrosion resistance were also considered, using the Granta materials database.

### Hand-calculation model

The handle was treated as a rectangular cantilever of width *h* (in the bending direction), thickness *b* and length *L*, clamped at the drive and loaded by a force P = T / L at its free end:

- Bending stress: σ = 6T / (b h²)
- Load-point deflection: δ = P L³ / (3 E I), where I = b h³ / 12
- Stress intensity for an edge crack of depth a: K = 1.12 σ √(πa)
- Safety factors: X<sub>o</sub> = σ<sub>y</sub> / σ, X<sub>K</sub> = K<sub>IC</sub> / K, X<sub>S</sub> = σ<sub>fatigue</sub> / σ

## Baseline Design

The design we were given was M42 steel with h = 0.45 in, b = 0.50 in and L = 16 in. We used it to check our script and to learn ANSYS.

### Results

| | Hand calculation | FEA |
|---|---|---|
| Load-point deflection | 0.421 in | 0.467 in |
| Maximum normal stress | 35.6 ksi | ~43.3 ksi (near the drive) |
| X<sub>o</sub> / X<sub>K</sub> / X<sub>S</sub> | 10.4 / **1.06** / 4.22 | — |
| Weight / material cost | 1.06 lb / $6.39 | — |

The baseline fails both the deflection requirement and the crack-growth requirement.

![Baseline total deformation]({{ site.baseurl }}/assets/images/torque-wrench/baseline-deflection.png)
*Baseline FEA: total deformation (max 0.467 in at the load point).*

![Baseline normal stress]({{ site.baseurl }}/assets/images/torque-wrench/baseline-stress.png)
*Baseline FEA: normal stress along the handle axis.*

![Baseline stress probes near the drive]({{ site.baseurl }}/assets/images/torque-wrench/baseline-stress-probes.png)
*Close-up of the drive–handle junction with stress probes.*

### Comparing hand calculations and FEA

**Stress.** The FEA's maximum normal stress is about 22% higher than the hand calculation. The peak sits where the drive meets the handle. Beam theory doesn't capture the stress concentration at that sharp corner, and that accounts for the difference.

**Deflection.** The FEA deflection is about 11% higher than the hand calculation. The hand calculation assumes the handle is perfectly fixed at the drive. In the FEA model only the top of the drive is clamped, so the drive and the junction flex and rotate slightly, and that small rotation is multiplied over the length of the handle. Neglecting deformation from transverse shear in the hand calculation also contributes, though for a beam this slender that effect is small.

## My Design

Iterating with the hand-calculation script, the best balance of deflection, strength and fracture resistance came from **switching to titanium and lengthening the handle**, while keeping the baseline cross-section.

| Parameter | Value |
|---|---|
| Material | Ti-6Al-4V ELI |
| Width h (bending direction) | 0.45 in |
| Thickness b | 0.50 in |
| Length from drive to load point L | 18 in (19 in overall) |
| Load at the free end, P = 600 / 18 | 33.3 lbf |

### Material

Ti-6Al-4V ELI (extra-low interstitial) is a ductile titanium alloy with high yield strength, fracture toughness and fatigue strength. Its low modulus, about half that of steel, is what gives the large deflection.

| Property | Value |
|---|---|
| Young's modulus E | 16.5 Msi |
| Poisson's ratio ν | 0.332 |
| Yield strength σ<sub>y</sub> | 110.1 ksi |
| Fracture toughness K<sub>IC</sub> | 82.7 ksi√in |
| Fatigue strength (10<sup>5</sup> cycles, R = −1) | ≈ 56 ksi |

### CAD model

![CAD model, overall length]({{ site.baseurl }}/assets/images/torque-wrench/cad-overall.png)
*CAD model in Autodesk Fusion: 19 in overall length.*

![CAD model, drive detail]({{ site.baseurl }}/assets/images/torque-wrench/cad-drive-detail.png)
*Drive and handle cross-section dimensions (in).*

### FEA setup

![Loads and boundary conditions]({{ site.baseurl }}/assets/images/torque-wrench/fem-loads-bcs.png)
*Loads and boundary conditions.*

The drive was split so that its top portion could be isolated, and the displacement of its four upper side faces was set to zero to model the clamped square drive. A lateral force was applied at the free end of the handle to produce the rated 600 in-lbf torque at the drive.

### Results

| | Hand calculation | FEA | Requirement |
|---|---|---|---|
| Load-point deflection | 1.034 in | 1.127 in | ≥ 1 in ✓ |
| Maximum normal stress | 35.6 ksi | ~44.6 ksi (near the drive) | — |
| Yield safety factor X<sub>o</sub> | 3.09 | — | ≥ 2 ✓ |
| Crack-growth safety factor X<sub>K</sub> | 5.86 | — | ≥ 2 ✓ |
| Fatigue safety factor X<sub>S</sub> | 1.58 | — | ≥ 1.5 ✓ |
| Sensitivity | 0.00172 in per in-lbf | 0.00188 in per in-lbf | — |

Compared with the baseline, the deflection more than doubled (0.42 → 1.13 in by FEA), the crack-growth safety factor rose from 1.06 to 5.86, and the wrench got about 38% lighter.

![Design normal stress]({{ site.baseurl }}/assets/images/torque-wrench/design-stress.png)
*FEA: normal stress along the handle axis.*

![Design stress probes near the drive]({{ site.baseurl }}/assets/images/torque-wrench/design-stress-probes.png)
*Close-up of the drive–handle junction with stress probes (peak ~44.6 ksi).*

![Design total deformation]({{ site.baseurl }}/assets/images/torque-wrench/design-deflection.png)
*FEA: total deformation (1.127 in at the load point).*

### Weight, cost and sustainability

| | |
|---|---|
| Weight | 0.663 lb |
| Material cost | $8.23 |
| Recyclability | Recyclable, though not functionally recyclable |
| Machinability | Poor: a cutting speed of about 38 sfm, slow compared with most metals, so machining would take time. Casting or hot forming are alternatives. |
| Corrosion resistance | Excellent in fresh and salt water, weak acids and alkalis, organic solvents and UV; acceptable in strong acids and alkalis |

## Reflection

**Other factors for a product.** The indicator scale has to be accurate enough to be useful, but also large and uncluttered enough to read at a glance. Ergonomics matter too: the grip should be a comfortable, non-slip material that fits a range of hand sizes. Interchangeable drives would let one handle serve several drive sizes instead of needing a separate wrench for each.

**What I'd still need to learn.** The material cost from the hand calculation is an underestimate, because the part would be machined down from larger stock. A real cost estimate needs machine time, cutting tools and tool life for titanium, which is expensive to machine. It also needs the cost of the indicator bar and the extended grip that the user actually holds.

**How I'd find it out.** Machine shops can quote a specific design directly. Most engineering problems have been solved before in some form, so I would study existing torque wrenches: their specifications, materials, dimensions and design choices. Where possible I would also talk to the engineers or companies behind them to understand why they made those choices and how that should shape our design.

**Lifelong learning.** Much of what an engineer needs isn't taught in courses. It comes from experience: hands-on projects, design iterations, and looking back at what failed and why. Over a career the same kinds of problems come up again and again, and that accumulated experience is what lets you recognize them and design better solutions.