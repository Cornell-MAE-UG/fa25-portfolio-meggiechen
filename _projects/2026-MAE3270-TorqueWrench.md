---
layout: project
title: MAE 3270 Torque Wrench Design Project
description: Designing a 3/8 in drive, 600 in-lbf horizontally indicating torque wrench using hand calculations, CAD and FEM
technologies: Python, Autodesk Fusion, ANSYS Mechanical, Granta EduPack
image: /assets/images/mae3270-stress-contour.png
---
<style>
  img { max-width: 100%; height: auto; display: block; margin: 1.25rem auto; border: 1px solid #ddd; border-radius: 6px; }
  table { width: 100%; border-collapse: collapse; margin: 1.25rem 0; font-size: 0.95rem; }
  th, td { padding: 10px 14px; border: 1px solid #ddd; text-align: left; vertical-align: top; }
  th { background: #eef1f5; font-weight: 600; }
  tr:nth-child(even) td { background: #fafbfc; }
  td:not(:first-child), th:not(:first-child) { text-align: center; }
  @media (max-width: 700px) { table { display: block; overflow-x: auto; white-space: nowrap; } }
  mjx-container[display="true"] { overflow-x: auto; overflow-y: hidden; margin: 0.9rem 0 !important; }
</style>
<script src="https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-chtml.js" async></script>

*Completed individually.*

For this project I designed a non-ratcheting, 3/8 in drive, horizontally indicating torque wrench rated for 600 in-lbf. The wrench must deflect at least 1 in at the rated torque and survive a fully reversed ±600 in-lbf load for 10⁵ cycles, with safety factors of 2 for yielding, 2 for crack growth from a 0.04 in crack, and 1.5 for fatigue. My final design is a single-piece Ti-6Al-4V wrench with a round head and a tapered cylindrical beam. In ANSYS it deflects 1.46 in with a maximum normal stress of 46.6 ksi, and the head and beam meet every requirement. A hand check of the square drive shows its fatigue margin is slightly below the target, which I discuss below.

**Requirements**

| Requirement | Value |
| --- | --- |
| Rated torque, T | 600 in-lbf, fully reversed, 10⁵ cycles |
| Load-point deflection | ≥ 1 in |
| Yield safety factor, X_o | ≥ 2 |
| Crack growth safety factor, X_K (a = 0.04 in) | ≥ 2 |
| Fatigue safety factor, X_S | ≥ 1.5 |

---

## 5.1 Baseline Design

The baseline is a uniform rectangular M42 steel bar.

| Input | Value |
| --- | --- |
| Length to load point, L | 16 in |
| Width (load direction), h | 0.45 in |
| Thickness, b | 0.50 in |
| Young's modulus, E | 32 × 10⁶ psi |
| Strength, S_u | 370 ksi |
| Fracture toughness, K_IC | 15 ksi√in |
| Fatigue strength (10⁵ cycles, R = −1), S_f | 150 ksi |
| Density, ρ | 0.29 lb/in³ |
| Cost | 6 USD/lb |

### 5.1.1 Results

**1. Hand calculations**

Assumptions:
- The handle is a cantilever beam clamped at the drive.
- The load acts at distance L from the drive axis, perpendicular to the handle.
- The material is linear elastic and deflections are small (Euler–Bernoulli beam theory).
- Bending is about the vertical axis, so h is the dimension in the load direction.
- The crack is a surface edge crack with geometry factor F = 1.12.

Load at the handle:

$$P = \frac{T}{L} = \frac{600}{16} = 37.5\ \text{lbf}$$

Second moment of area:

$$I = \frac{b h^3}{12} = \frac{(0.50)(0.45)^3}{12} = 3.797 \times 10^{-3}\ \text{in}^4$$

Maximum normal stress, at the root of the handle with c = h/2 = 0.225 in:

$$\sigma_{max} = \frac{M c}{I} = \frac{(600)(0.225)}{3.797 \times 10^{-3}} = 35.56\ \text{ksi}$$

Load-point deflection:

$$\delta = \frac{P L^3}{3 E I} = \frac{(37.5)(16)^3}{3\,(32 \times 10^6)(3.797 \times 10^{-3})} = 0.421\ \text{in}$$

Yield safety factor:

$$X_o = \frac{S_u}{\sigma_{max}} = \frac{370}{35.56} = 10.4$$

Stress intensity factor for a 0.04 in edge crack:

$$K_I = F\,\sigma_{max}\sqrt{\pi a} = 1.12\,(35.56)\sqrt{\pi\,(0.04)} = 14.12\ \text{ksi}\sqrt{\text{in}}$$

Crack growth safety factor:

$$X_K = \frac{K_{IC}}{K_I} = \frac{15}{14.12} = 1.06$$

Fatigue safety factor (fully reversed, so the stress amplitude equals the maximum stress):

$$X_S = \frac{S_f}{\sigma_{max}} = \frac{150}{35.56} = 4.22$$

Weight and material cost:

$$W = \rho\, b\, h\, L = (0.29)(0.50)(0.45)(16) = 1.04\ \text{lb}$$

$$C = W \times 6\ \tfrac{\text{USD}}{\text{lb}} = \$6.26$$

| Check | Result | Required | Status |
| --- | --- | --- | --- |
| Deflection | 0.421 in | ≥ 1 in | Fail |
| Yield, X_o | 10.4 | ≥ 2 | Pass |
| Crack growth, X_K | 1.06 | ≥ 2 | Fail |
| Fatigue, X_S | 4.22 | ≥ 1.5 | Pass |

**2. FEM calculation**

![Baseline normal stress]({{ '/assets/images/mae3270-baseline-stress.png' | relative_url }})

![Baseline total deformation]({{ '/assets/images/mae3270-baseline-deformation.png' | relative_url }})

| Quantity | Hand calc | FEM | Difference |
| --- | --- | --- | --- |
| Max normal stress anywhere (ksi) | 35.56 | 96.16 (tension), −81.32 (compression) | +170% |
| Handle stress near the root, away from the drive (probed, ksi) | 35.56 | 34.52 | −2.9% |
| Load-point deflection (in) | 0.421 | 0.467 | +11% |

### 5.1.2 Questions

**1. How do the FEM and hand-calculated maximum normal stresses compare?**

*Maximum stress.* The FEM maximum of 96.2 ksi is about 2.7 times the hand-calculated 35.6 ksi, but both FEM extremes are at the drive, not on the handle. Beam theory leaves out three local effects there:

- **Stress concentration:** the sharp corner between the drive and the handle concentrates stress.
- **Boundary-condition singularity:** a fixed support on part of a face creates a singularity at its edge. The peak keeps rising as the mesh is refined, so it is not a physical value.
- **Drive torsion:** the 3/8 in square drive carries the full torque in torsion:

$$\tau_{max} = \frac{T}{0.208\, a^3} = \frac{600}{0.208\,(0.375)^3} \approx 55\ \text{ksi}$$

*Probed handle stress.* A probe on the handle surface near the root, away from the drive, reads 34.5 ksi, within 3% of the hand calculation. Away from the local effects above, the handle is a uniform prismatic bar under pure bending, which is exactly what Mc/I assumes, so beam theory predicts its stress well. The small remaining difference comes from the probe sitting slightly outboard of the root, where the bending moment is a little lower, and from mesh resolution.

**2. How do the FEM and hand-calculated displacements compare?** The FEM deflection of 0.467 in is 11% larger than the hand-calculated 0.421 in. The hand calculation treats the drive as a rigid, perfectly clamped root. In the FEM, the drive twists under the full torque and the material around the root deforms locally, so the handle rotates slightly at its base and the load point moves farther.

---

## 5.2 My Design

### Design approach and iteration

The baseline fails on deflection and on crack growth. Combining the cantilever stress and deflection equations shows that, for a fixed deflection, the bending stress depends only on the modulus and the section depth h in the bending direction:

$$\sigma = \frac{3\, E\, \delta\, h}{2 L^2}$$

Meeting the deflection requirement without overstressing the beam therefore calls for a material with a high fatigue strength relative to its modulus. It also needs a high fracture toughness, which is what M42 lacks.

| Material | S_f / E | K_IC (ksi√in) | Notes |
| --- | --- | --- | --- |
| M42 steel (baseline) | 150 / 32,000 = 4.7 × 10⁻³ | 15 | Brittle; fails crack growth |
| Ti-6Al-4V (selected) | 80 / 16,650 = 4.8 × 10⁻³ | 76.4 | About 5× the toughness of M42, lighter, corrosion resistant |

The design went through several iterations:
1. **Beam bending calculations:** I started from the cantilever beam equations. A uniform rectangular Ti bar met every requirement on paper, but it did not look like a real wrench. A uniform round rod stiff enough for 1 in of deflection reached about 55 ksi, which fails fatigue.
2. **Tapered round rod:** tapering the rod puts material where the bending moment is largest, near the drive, and removes it toward the tip, where the moment is small. The beam bending calculation (below) set the taper, Ø 0.55 in to Ø 0.30 in, at about 39 ksi and 1.22 in of deflection.
3. **Adding a head:** to make the wrench practical and realistic, I added a round head around the drive and filleted it into the rod. The head, the large fillet and the drive form a 3D junction that cannot be captured easily with beam theory, so I iterated this part of the design in ANSYS, using the hand calculation as the starting point and the check on the beam itself.
4. **FEM refinement:** the first FEM runs showed false stress peaks where separate CAD bodies were bonded together and where the mesh size changed abruptly. Joining the head, drive and rod into a single body, filleting the rod-to-head junction, and using a uniform mesh removed these artifacts and gave the final results.

### Hand calculation for the tapered beam

The beam diameter varies linearly from d₀ = 0.55 in at the head to d₁ = 0.30 in at the load point, so the section properties change along the length. With the load at L = 16.5 in, and treating the head as rigid out to r = 0.5 in:

$$P = \frac{T}{L} = \frac{600}{16.5} = 36.4\ \text{lbf}$$

$$d(x) = d_0 + (d_1 - d_0)\,\frac{x - r}{L - r}, \qquad I(x) = \frac{\pi\, d(x)^4}{64}, \qquad M(x) = P\,(L - x)$$

$$\sigma(x) = \frac{32\, M(x)}{\pi\, d(x)^3}$$

The deflection follows from the unit load method:

$$\delta = \int_r^L \frac{M(x)\,(L - x)}{E\, I(x)}\, dx$$

Evaluating these numerically in Python with E = 16.65 × 10⁶ psi gives a maximum beam stress of 39.0 ksi, about 6.9 in from the drive axis, and a load-point deflection of 1.22 in. Both meet the requirements on their own, and I used them to choose the taper before refining the design in ANSYS.

![Probed beam stress away from the fillet]({{ '/assets/images/mae3270-probe.png' | relative_url }})

| Quantity | Hand calc | FEM | Difference |
| --- | --- | --- | --- |
| Max normal stress anywhere (ksi) | 39.0 | 46.58 (at rod-to-head fillet) | +19% |
| Beam stress away from the fillet (probed, rough estimate, ksi) | 39.0 | 43.42 | +11% |
| Load-point deflection (in) | 1.22 | 1.461 | +20% |

*Maximum stress.* The FEM maximum of 46.6 ksi sits at the rod-to-head fillet. The fillet is a change in geometry, which creates a local stress concentration that beam theory does not capture, so the FEM peak there is higher than the hand calculation.

*Probed beam stress.* Away from the fillet, the probed stress of 43.4 ksi is about 11% higher than the hand-calculated 39.0 ksi. The beam is statically determinate, so the bending moment at any section depends only on the load and the distance to the load point, not on stiffness. The difference therefore comes from how stress is distributed and measured:

- **Proximity to the fillet (Saint-Venant's principle):** beam theory assumes a plane-section stress distribution, which only develops about one diameter or more away from a change in geometry. Near the large 0.5 in fillet and the head, the 3D stress field has not fully settled into that distribution, so the local surface stress is still raised.
- **Probe location:** the hand-calculated stress varies along the taper, with its maximum about 6.9 in from the drive axis. The probe is a single point, so the comparison is only exact if both are taken at the same position.
- **Sensitivity to diameter:** bending stress scales with 1/d³, so a 1% difference between the modeled and the idealized diameter at the probe point changes the stress by about 3%. The fillet and CAD geometry make the real profile near the head differ slightly from a perfect linear taper.
- **Mesh resolution:** with a 0.06 in element size, the rod has only about 5–9 elements across its diameter. A single-node surface value is therefore a rough estimate, typically within a few percent.

*Deflection.* The FEM deflection is 20% higher than the hand calculation because the hand calculation treats the head and drive as rigid. In the FEM, the drive twists under the full torque and the head deforms slightly, rotating the whole beam and moving the load point farther.

The safety factors below use the FEM maximum of 46.58 ksi, which is the conservative choice.

### 5.2.1 Results

**1. CAD model**

![CAD model with key dimensions]({{ '/assets/images/torque_wrench_dimensioned.png' | relative_url }})

| Feature | Dimension |
| --- | --- |
| Drive | 3/8 in square × 0.5 in tall, 0.1 in fillet at base |
| Head | Ø 1.0 in round × 0.55 in thick |
| Beam | Tapered round rod, Ø 0.55 in at head to Ø 0.30 in at load point |
| Rod-to-head fillet | r = 0.5 in |
| Length to load point, L | 16.5 in |

**2. Material: Ti-6Al-4V (Grade 5 titanium)**

Ti-6Al-4V is an alpha-beta titanium alloy. I chose it for its high fatigue strength relative to its modulus, its high fracture toughness, its low density and its excellent corrosion resistance.

| Property | Value |
| --- | --- |
| Young's modulus, E | 16.65 × 10⁶ psi |
| Yield strength, S_y | 114 ksi |
| Fracture toughness, K_IC | 76.4 ksi√in |
| Fatigue strength (10⁵ cycles, R = −1), S_f | 80 ksi (Granta mean; range 65–90 ksi) |
| Density, ρ | 0.16 lb/in³ |
| Price | 10.8–12.4 USD/lb |

**Drive check.** The 3/8 in square drive is part of the same Ti-6Al-4V body and carries the full 600 in-lbf in torsion. As in the baseline:

$$\tau_{max} = \frac{T}{0.208\, a^3} = \frac{600}{0.208\,(0.375)^3} = 54.7\ \text{ksi}$$

In pure shear, the maximum normal (principal) stress equals τ, so σ_max = 54.7 ksi in the drive. Using the same maximum normal stress approach as the rest of the analysis:

$$X_o = \frac{114}{54.7} = 2.08, \qquad K_I = 1.12\,(54.7)\sqrt{\pi\,(0.04)} = 21.7\ \text{ksi}\sqrt{\text{in}}, \qquad X_K = \frac{76.4}{21.7} = 3.52, \qquad X_S = \frac{80}{54.7} = 1.46$$

| Drive check | Result | Required | Status |
| --- | --- | --- | --- |
| Yield, X_o | 2.08 | ≥ 2 | Pass |
| Crack growth, X_K | 3.52 | ≥ 2 | Pass |
| Fatigue, X_S | 1.46 | ≥ 1.5 | Slightly below |

The drive's fatigue factor is just under the target, so the drive, not the beam, is the critical location of this design. This check is also not conservative. For a ductile material in shear, a von Mises check (σ_eq = √3 τ = 94.7 ksi) gives X_o = 1.20, so the drive's real margin is smaller than the normal stress check suggests. The drive size is fixed by the 3/8 in socket standard, so the stress cannot be reduced by making it bigger.

The FEM does not resolve this stress well, because only 0.1 in of the drive sits below the fixed support, which is why I checked the drive by hand. In a production version I would make the drive a separate hardened steel insert pressed into the titanium head, as commercial torque wrenches do. Using the von Mises stress for yield and fatigue, it would need S_y ≥ 190 ksi, S_f ≥ 142 ksi and K_IC ≥ 43 ksi√in to meet all three safety factors.

**3. Loads and boundary conditions**

![Loads and boundary conditions]({{ '/assets/images/mae3270-bcs.png' | relative_url }})

- **Displacement constraint:** zero displacement on the side faces of the upper 0.4 in of the 3/8 in drive, representing the socket.
- **Force:** 36.4 lbf (T/L = 600/16.5) at the load point, 16.5 in from the drive axis, horizontal and perpendicular to the beam. This produces 600 in-lbf about the drive axis.
- **Mesh:** a single solid body with a uniform element size of 0.06 in.

**4. Contour plot of maximum normal stress**

![Normal stress contour]({{ '/assets/images/mae3270-stress-contour.png' | relative_url }})

![Total deformation]({{ '/assets/images/mae3270-deformation.png' | relative_url }})

**5. FEM results and requirement checks**

The safety factors are calculated from the ANSYS maximum normal stress, 46.58 ksi.

$$X_o = \frac{S_y}{\sigma_{max}} = \frac{114}{46.58} = 2.45$$

$$K_I = 1.12\,\sigma_{max}\sqrt{\pi a} = 1.12\,(46.58)\sqrt{\pi\,(0.04)} = 18.49\ \text{ksi}\sqrt{\text{in}}$$

$$X_K = \frac{K_{IC}}{K_I} = \frac{76.4}{18.49} = 4.13$$

$$X_S = \frac{S_f}{\sigma_{max}} = \frac{80}{46.58} = 1.72$$

| Check | Result | Required | Status |
| --- | --- | --- | --- |
| Load-point deflection (FEM) | 1.461 in | ≥ 1 in | Pass |
| Maximum normal stress (FEM) | 46.58 ksi | — | — |
| Yield, X_o | 2.45 | ≥ 2 | Pass |
| Crack growth, X_K | 4.13 | ≥ 2 | Pass |
| Fatigue, X_S | 1.72 | ≥ 1.5 | Pass |

These checks cover the head and beam. The drive is checked separately in the material section above.

*Fatigue margin.* X_S = 1.72 uses the Granta mean fatigue strength of 80 ksi. At the low end of the Granta range, 65 ksi, X_S = 65 / 46.58 = 1.40, which is just below 1.5. Meeting 1.5 at the lower bound would require a peak stress of 43.3 ksi or less. Because bending stress scales with 1/d³, a rod about 2.5% larger in diameter at the head (Ø 0.565 in instead of 0.55 in) would bring the fillet stress down by about 7%. The deflection margin (1.46 in against 1 in) leaves room for that change.

| Quantity | Baseline (FEM) | My design (FEM) |
| --- | --- | --- |
| Load-point deflection (in) | 0.467 | 1.461 |
| Max normal stress (ksi) | 96.16 | 46.58 |

The new design deflects about 3 times as much as the baseline, which makes the wrench much more sensitive. Its peak stress is roughly half the baseline's.

**6. Weight, cost and environmental factors**

Using the volume of the head, drive and rod from Fusion:

$$W = \rho\, V = (0.16)(2.74) = 0.44\ \text{lb}$$

| Factor | Value |
| --- | --- |
| Weight | 0.44 lb (V = 2.74 in³ from Fusion; baseline 1.04 lb) |
| Material cost | 0.44 lb × 10.8–12.4 USD/lb ≈ $4.73–$5.44 (baseline $6.26) |
| Recyclability | Recyclable |
| Fresh water corrosion resistance | Excellent |
| Machinability | Machining speed 38.2 sfm (low; titanium is difficult to machine) |

Titanium costs more per pound and is harder to machine than steel. Tapering the beam saves enough material that the design is lighter and costs less in material than the baseline, while meeting every requirement the baseline failed. Raw material is only part of the cost, though. Titanium's low machining speed means longer cycle times and faster tool wear, so the finished part will probably cost more than a steel wrench. I accept that tradeoff because M42 cannot meet the crack growth requirement, and titanium gives the deflection and toughness margins along with a lighter wrench that does not corrode. In production, forging the blank close to its final shape would cut the amount of titanium that has to be machined away.

### 5.2.2 Reflection

**1. Other environmental, economic, safety or aesthetic factors.** For a product I would sell, I would compare the cost of machining titanium with its raw material cost, and consider whether forging would cut waste. On the safety side, the most important change would be a hardened steel drive insert, since my hand check shows the titanium drive is the weakest point. I would also look at how the calibration holds up over the wrench's life, and how it behaves under overload. Other factors include grip ergonomics, a readable indicator scale, surface finish, and recycling at end of life.

**2. Additional information, knowledge and skills needed.** I would need real manufacturing cost data, tolerancing and GD&T, and fatigue data for the actual surface finish and heat treatment. I would also need the torque tool standards (ISO 6789), design for manufacture, testing and calibration procedures, and more advanced FEM, such as mesh convergence studies and contact modeling.

**3. How I would acquire this knowledge.** I would talk to experienced engineers, machinists and suppliers, and read the relevant ISO and ASTM standards and handbooks such as MMPDS and the ASM Handbooks. I would also take apart competitor wrenches, build and test prototypes, and take short courses through organizations like ASME.

**4. Why lifelong learning is essential.** This project showed me how much a simple model leaves out. My first FEM results looked like failures, but the peaks came from separate CAD bodies and abrupt mesh changes, not from the design itself. Materials, tools and standards keep changing, and engineers make decisions that affect safety and cost, so we have to keep learning. I plan to learn from mentors, keep up with technical literature in my field, and treat each surprise as something to understand rather than just fix.