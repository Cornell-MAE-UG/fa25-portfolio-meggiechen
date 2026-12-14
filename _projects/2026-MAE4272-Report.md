---
layout: project
title: MAE 4272 Wind Turbine Blade Design
description: Designing, 3D printing and wind-tunnel testing a three-blade rotor optimized for a Weibull wind distribution
technologies: Python, Blade Element Momentum Theory, CAD, SLA 3D Printing (Accura 25), Wind Tunnel Testing
image: /assets/images/mae4272-cad.png
---
<style>
  img { max-width: 100%; height: auto; display: block; margin: 1.25rem auto; border: 1px solid #ddd; border-radius: 6px; }
  table { width: 100%; border-collapse: collapse; margin: 1.25rem 0; font-size: 0.95rem; }
  th, td { padding: 10px 14px; border: 1px solid #ddd; text-align: left; vertical-align: top; }
  th { background: #eef1f5; font-weight: 600; }
  tr:nth-child(even) td { background: #fafbfc; }
  td:not(:first-child), th:not(:first-child) { text-align: center; }
  @media (max-width: 700px) { table { display: block; overflow-x: auto; white-space: nowrap; } }
  .caption { text-align: center; font-size: 0.9rem; color: #666; margin-top: -0.5rem; }
</style>

*Team project with Claire Hwang, David Kaufman, Jeffrey Wang and Meggie Chen.*

![CAD model of the blade]({{ '/assets/images/mae4272-cad.png' | relative_url }})
<p class="caption">CAD model of the final blade: 6 in span, tapered chord, twisted Clark Y profile and standard hub attachment.</p>

## Project Overview

Our team designed a three-blade wind turbine rotor to maximize average power in a wind tunnel whose speed follows a Weibull distribution (k = 5, c = 5 m/s), with the rotor held at one fixed speed. The blade had to fit within a 6 in span, stay below 2000 rpm, attach to a standard hub and survive its aerodynamic loads. We 3D-printed the blades in Accura 25 resin and tested them in the wind tunnel with a magnetic brake dynamometer.

| Constraint | Limit | Our design |
| --- | --- | --- |
| Rotor speed | < 2000 rpm | 1600 rpm design point |
| Blade span | ≤ 6 in | 6.00 in |
| Axial extent | < 2 in | 0.828 in |
| Brake torque | ≤ 3.5 N·m | ≈ 0.03 N·m worst case |
| Bending stress (Accura 25) | < 55 MPa | 2.03 MPa (safety factor > 24) |

## Design Process

Weighting the Weibull distribution by U³ gave a design wind speed of 5.35 m/s, where the tunnel delivers the most energy. We chose 1600 rpm, a tip speed ratio of λ = 5.57 with a 400 rpm margin below the limit, and a Clark Y airfoil at 8° angle of attack, its lift-to-drag peak with about 4° of margin to stall. Assuming the rotor slows the wind by the Betz-optimal one-third (a = 1/3), we used blade element theory to set the twist from 26.3° at the root to −1.2° at the tip, and used a 1/r chord taper from 1.67 in to 0.56 in, widened slightly so the trailing edge would print reliably. Integrating the sectional lift and drag along the span gave a peak bending stress of 2.03 MPa and a worst-case torque about 100 times below the brake's rating.

![Pitch and chord distributions]({{ '/assets/images/mae4272-pitch-chord.png' | relative_url }})
<p class="caption">Pitch (twist) and chord distributions along the span.</p>

## Testing and Results

We tested two hypotheses: **H1**, that the power coefficient C<sub>p</sub> peaks near the design λ = 5.57, and **H2**, that C<sub>p</sub> stays high across the range of λ a fixed-speed rotor sees. At four wind speeds from 3.79 to 5.39 m/s, we started the rotor near 2000 rpm and raised the brake load in small steps until it stalled, recording rpm and torque at each step. C<sub>p</sub> peaked at λ ≈ 7.4–7.8 instead of 5.57, so H1 was rejected. H2 was partly supported: the power curves were broad, staying within 5% of peak over about 300 rpm compared with about 70 rpm for a reference rotor, but that band sat above our 1600 rpm design speed.

![Power coefficient vs tip speed ratio]({{ '/assets/images/mae4272-cp-vs-tsr.png' | relative_url }})
<p class="caption">Measured C<sub>p</sub> against tip speed ratio. The peak sits near λ ≈ 7.5, well above the design value of 5.57.</p>

Peak C<sub>p</sub> was 0.075 (0.71 W), only 15–25% of the predicted power. The test data trace the shortfall to two design assumptions. First, a rotor extracting this little power slows the wind far less than one-third, so at 1600 rpm most of the blade sat at or past stall, and it only reached its design angle of attack at about 2160 rpm. Second, the blade runs at a Reynolds number of about 2–4 × 10⁴, where the Clark Y's lift-to-drag ratio is much lower than the published value we designed with. This matches the steady rise in peak C<sub>p</sub> with wind speed. For a second iteration, we would twist the blade for a much smaller slowdown (a ≈ 0.1), design with a low-Reynolds-number airfoil polar, and measure the actual slowdown with a Pitot tube downstream of the rotor.

![Angle of attack along the span]({{ '/assets/images/mae4272-aoa-span.png' | relative_url }})
<p class="caption">Angle of attack along the span. Without the assumed slowdown, most of the blade is near or past stall at 1600 rpm.</p>

<!-- PHOTO: the assignment asks for photos. Add a photo of the printed blade or tunnel setup to
     assets/images/ (e.g. mae4272-blade-photo.jpg) and uncomment these two lines:
![Printed rotor in the wind tunnel]({{ '/assets/images/mae4272-blade-photo.jpg' | relative_url }})
<p class="caption">Printed rotor mounted in the wind tunnel.</p>
-->

## My Contribution

<!-- EDIT: keep the paragraph that matches your role and delete the other. -->

I co-led the CAD and structural analysis. I built the twisted, tapered blade geometry and its hub interface, and integrated the flapwise and edgewise bending moments along the span to confirm a bending safety factor above 24.

<!--
I co-led test preparation. I wrote the test plan, defined the evaluation criteria for the C<sub>p</sub>–λ peak and the 95% power band, and built the data sheets used in the tunnel.
-->

I also ran the wind-tunnel session with the full team, helped revise the sweep procedure in the tunnel, and analyzed the test data to diagnose why the rotor under-performed.