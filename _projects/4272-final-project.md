---
layout: project
title: Wind Turbine Design Project 
description: Synopsis of Wind Turbine Design Project 
technologies:
  - CAD
  - 3D Printing
featured: false   # change to true to always show this project on your home page
image: /assets/images/cad_model.png
imagealt: wind turbine blade 
---
# Wind Turbine Blade Design: MAE 4272

**Group 182:** Claire Hwang, David Kaufman, Jeffrey Wang, Meggie Chen

## Project Overview

Our team designed, 3D-printed and wind-tunnel tested a three-blade rotor with a 6 in blade span. The goal was to maximize average power across the tunnel's Weibull wind distribution (k = 5, c = 5 m/s) while running at a single fixed rotor speed. The rotor also had to stay under 2000 rpm, fit a standard 1 in hub, extend less than 2 in axially, and keep bending stress below the 55 MPa strength of the Accura 25 resin.

## Design Process

We weighted the Weibull distribution by U³ to find where the wind delivers the most energy, which set a design wind speed of 5.35 m/s. We chose 1600 rpm (tip speed ratio λ = 5.57), a Clark Y airfoil at 8° angle of attack (its peak lift-to-drag), and a Betz-optimal axial induction of a = 1/3 to set the inflow angle along the span. That gave a twist from 26.3° at the root to −1.2° at the tip and a 1/r chord taper from 1.67 in to 0.56 in, slightly widened for a printable trailing edge. Integrating sectional lift and drag forces gave a peak bending stress of 2.03 MPa, a safety factor above 24, and a predicted Cp of 0.30 (2.0 W average power).

![CAD model of the blade]({{ '/assets/images/cad_model.png' | relative_url }})

*Figure 1. CAD model: 6.00 in span, 0.828 in axial extent, standard hub attachment.*

## Testing Summary

In the wind tunnel we ran load sweeps at 3.79, 4.35, 4.79 and 5.39 m/s. At each speed we raised the brake current in small steps from about 2000 rpm until the rotor stalled, recording rpm and torque, then computed shaft power, Cp and λ. We tested two hypotheses: that Cp peaks near the design λ = 5.57, and that Cp stays high across the λ range a fixed-speed rotor sees.

Cp actually peaked at λ ≈ 7.4–7.8, and the best Cp was 0.075 (0.71 W at 5.39 m/s), only 15–25% of predicted power. The power curve was broad, staying within 5% of peak over about 300 rpm. The data traced the shortfall to two assumptions: the rotor slowed the wind far less than the Betz value (a ≈ 0.02, not 1/3), pushing the blade toward stall at 1600 rpm, and the low Reynolds number (2–4 × 10⁴) cut the Clark Y's lift-to-drag well below the 36 we assumed. A next iteration would twist the blade for a ≈ 0.1, use a low-Reynolds-number airfoil polar, and measure the slowdown with a downstream Pitot tube.

![Power coefficient vs. tip speed ratio]({{ '/assets/images/cp_vs_tsr.png' | relative_url }})

*Figure 2. Measured Cp vs. λ. Peaks (stars) sit near λ ≈ 7.4–7.8, well right of the design λ = 5.57.*

![Measured vs. predicted shaft power]({{ '/assets/images/power_vs_rpm.png' | relative_url }})

*Figure 3. Measured shaft power (markers) vs. predicted power at Cp = 0.30 (dashed, with 0.25–0.35 band).*
