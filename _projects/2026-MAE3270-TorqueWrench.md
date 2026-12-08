---
layout: project
title: MAE 3270 Torque Wrench Design Project
description: Designing a 3/8 in drive, 600 in-lbf torque wrench using hand calculations, CAD and FEM
technologies: Python, Autodesk Fusion, ANSYS Mechanical, Granta EduPack
image: /assets/images/mae3270-stress-contour.png
---
<style>
  /* Images: never wider than the page */
  img {
    max-width: 100%;
    height: auto;
    display: block;
    margin: 1.25rem auto;
    border: 1px solid #ddd;
    border-radius: 6px;
  }

  /* Tables: full width, padded cells, light borders */
  table {
    width: 100%;
    border-collapse: collapse;
    margin: 1.25rem 0;
    font-size: 0.95rem;
  }
  th, td {
    padding: 10px 14px;
    border: 1px solid #ddd;
    text-align: left;
    vertical-align: top;
  }
  th {
    background: #eef1f5;
    font-weight: 600;
  }
  tr:nth-child(even) td {
    background: #fafbfc;
  }
  /* Center the number columns */
  td:not(:first-child), th:not(:first-child) {
    text-align: center;
  }

  /* Phones: let wide tables scroll sideways instead of squishing */
  @media (max-width: 700px) {
    table { display: block; overflow-x: auto; white-space: nowrap; }
  }
</style>

*Completed individually.*

For this project I designed a non-ratcheting, 3/8 in drive, horizontally indicating torque wrench rated for 600 in-lbf. The wrench had to deflect at least 1 in at the rated torque and survive a fully reversed ±600 in-lbf load for 10^5 cycles. It also needed safety factors of 2 for yield, 2 for crack growth from a 0.04 in crack, and 1.5 for fatigue. My final design is a Ti-6Al-4V handle, 16 in × 0.32 in × 1.05 in, which meets every requirement. It deflects 1.03 in by hand calculation and 1.10 in in ANSYS, and weighs 0.86 lb.

## Baseline Design (M42 Steel, 0.45 in × 0.50 in)

The handle is modeled as a cantilever clamped at the drive, with a lateral load P = T/L = 600/16 = 37.5 lbf at the load point.

- I = bh³/12 = (0.50)(0.45)³/12 = 3.797 × 10⁻³ in⁴
- σ_max = Mc/I = (600)(0.225)/3.797 × 10⁻³ = **35.56 ksi**
- δ = PL³/(3EI) = (37.5)(16)³/[3(32 × 10⁶)(3.797 × 10⁻³)] = **0.421 in**

| Quantity | Hand calc | FEM | Difference |
| --- | --- | --- | --- |
| Max normal stress (ksi) | 35.56 | 96.16 (tension), −81.32 (compression) | +170% |
| Load-point deflection (in) | 0.421 | 0.467 | +11% |

The baseline fails two requirements: the deflection is only 0.421 in, and the crack-growth safety factor is only 1.06.

**How do the FEM and hand-calculated stresses compare?** The FEM maximum of 96.2 ksi is about 2.7 times the hand-calculated 35.6 ksi, but both FEM extremes are at the drive, not on the handle. Along the handle, away from the drive, the FEM stress agrees closely with Mc/I. The FEM peak is where the drive meets the handle, at the edge of the clamped region. Three effects raise it there, and beam theory includes none of them:

- **Stress concentration:** the sharp corner between the drive and the handle concentrates stress.
- **Boundary-condition singularity:** a fixed support on part of a face creates a stress singularity at its edge. The peak keeps rising as the mesh is refined, so it is not a physical value.
- **Drive torsion:** the 3/8 in square drive carries the full torque in torsion, about τ = T/(0.208a³) ≈ 55 ksi.

**How do the FEM and hand-calculated deflections compare?** The FEM deflection of 0.467 in is 11% larger than the hand-calculated 0.421 in. The hand calculation treats the drive as a rigid, perfectly clamped root. In the FEM, the drive twists and the material around the root deforms locally, so the handle rotates a little at its base.

## My Design (Ti-6Al-4V, 0.32 in × 1.05 in)

### Design approach

For a uniform cantilever with a fixed deflection, the bending stress depends only on E and the width h:

σ = 3Eδh / (2L²)

The fatigue safety factor is therefore set by the material's fatigue strength-to-modulus ratio and by h. Ti-6Al-4V has a high fatigue strength-to-modulus ratio. A narrow, deep section (h = 0.32 in in the load direction, b = 1.05 in vertical) keeps the stress low while giving the required deflection.

### Material

| Property | Value |
| --- | --- |
| Young's modulus, E | 17.3 × 10⁶ psi |
| Yield strength, σ_y | 114 ksi |
| Fracture toughness, K_IC | 76.4 ksi√in |
| Fatigue strength, 10⁵ cycles, R = −1 | 65–80 ksi (80 ksi mean used) |
| Density, ρ | ≈ 0.16 lb/in³ |

### Hand calculations

- I = bh³/12 = (1.05)(0.32)³/12 = 2.867 × 10⁻³ in⁴
- σ_max = Mc/I = (600)(0.16)/2.867 × 10⁻³ = **33.48 ksi**
- δ = PL³/(3EI) = (37.5)(16)³/[3(17.3 × 10⁶)(2.867 × 10⁻³)] = **1.032 in**
- K_I = 1.12σ√(πa) = 1.12(33.48)√(π · 0.04) = 13.29 ksi√in

| Requirement | Calculation | Result | Required | Status |
| --- | --- | --- | --- | --- |
| Deflection at 600 in-lbf | PL³/3EI | 1.032 in | ≥ 1 in | Pass |
| Yield | 114 / 33.48 | 3.40 | ≥ 2 | Pass |
| Crack growth (a = 0.04 in) | 76.4 / 13.29 | 5.75 | ≥ 2 | Pass |
| Fatigue (±600 in-lbf, 10⁵ cycles) | 80 / 33.48 | 2.39 | ≥ 1.5 | Pass |

With the Granta lower-bound fatigue strength of 65 ksi, the fatigue safety factor is 1.94, which still passes.

### CAD model

![CAD model with key dimensions]({{ '/assets/images/mae3270-cad.png' | relative_url }})

### Loads and boundary conditions

A fixed support is applied to the side faces of the upper 0.4 in of the 3/8 in drive, representing the socket. A 37.5 lbf force is applied 16 in from the drive axis, horizontal and perpendicular to the handle, which produces 600 in-lbf about the drive axis.

![Displacement boundary condition]({{ '/assets/images/mae3270-bc-displacement.png' | relative_url }})
*Displacement constraint: zero displacement on the upper 0.4 in of the drive.*

![Force boundary condition]({{ '/assets/images/mae3270-bc-force.png' | relative_url }})
*Applied force: 37.5 lbf at the load point, 16 in from the drive axis.*

### FEM results

![Normal stress contour]({{ '/assets/images/mae3270-stress-contour.png' | relative_url }})

![Total deformation]({{ '/assets/images/mae3270-deformation.png' | relative_url }})

| Quantity | Hand calc | FEM | Difference |
| --- | --- | --- | --- |
| Max normal stress (ksi) | 33.48 | 56.80 (tension), −103.79 (compression) | +70% |
| Load-point deflection (in) | 1.032 | 1.101 | +6.7% |

The FEM deflection is 6.7% higher than the hand calculation, mainly because the drive twists under the full torque. The exposed drive length twists about 0.0033 rad, which adds about 0.05 in at the load point. Along the handle, the FEM stress falls in the 21–39 ksi range, consistent with the hand result. The peaks at the drive/handle junction come from the fixed-support singularity, the sharp drive corner, and torsion in the drive, not from the handle itself. A production wrench would use a hardened steel drive insert with a filleted transition.

### Weight, cost and environmental factors

| Factor | Value |
| --- | --- |
| Weight | 0.86 lb (baseline: 1.04 lb) |
| Material cost | 0.86 lb × 10.8–12.4 USD/lb ≈ $9.30–$10.70 (baseline: $6.26) |
| Recyclability | Recyclable |
| Fresh water corrosion resistance | Excellent |
| Machinability | Machining speed 38.2 sfm (low; titanium is difficult to machine) |

Ti-6Al-4V costs more and is harder to machine than the baseline steel. In exchange, the design is 17% lighter, much more corrosion resistant, and meets every requirement the baseline failed.

## Reflection

**Other factors I would consider.** For a product I would sell, I would compare the cost of machining titanium with its raw material cost, and consider whether forging would cut waste. On the safety side, I would look at a steel drive insert, how the calibration holds up over the wrench's life, and how it behaves under overload. I would also consider grip ergonomics, a readable indicator scale, surface finish, and recycling at end of life.

**Knowledge and skills I would need.** I would need real manufacturing cost data, tolerancing and GD&T, and fatigue data for the actual surface finish and heat treatment. I would also need the torque tool standards (ISO 6789), design for manufacture, testing and calibration procedures, and more advanced FEM such as contact modeling and mesh convergence.

**How I would learn it.** I would talk to experienced engineers, machinists and suppliers, and read the relevant ISO and ASTM standards and handbooks such as MMPDS and the ASM Handbooks. I would also take apart competitor wrenches, build and test prototypes, and take short courses through organizations like ASME.

**Lifelong learning.** This project showed me that a simple beam calculation leaves out stress concentrations, boundary-condition effects and drive torsion, and that materials, tools and standards keep changing. Engineers make decisions that affect safety and cost, so we have to keep learning. I plan to learn from mentors, keep up with technical literature in my field, and treat each project's surprises as something to understand, not just fix.