---
layout: project
title: "Fluid Mechanical Dissection"
description: "A group analysis of carburetor geometry, venturi pressure, airflow, fuel lift, and flow conditions."
permalink: /projects/fluid-mechanical-dissection/
image: /assets/images/fluid-mechanical-dissection/carburetor-dimensions.png
imagealt: "Dimensioned carburetor venturi and bore sketches from our presentation."
technologies:
  - Continuity equation
  - Bernoulli equation
  - Reynolds and Mach numbers
---

<style>
main.container:has(.fmd-content) { max-width: 1080px; }
main.container:has(.fmd-content) > p:has(.project-image) { margin: 0 0 1.25rem; }
main.container:has(.fmd-content) .project-image { display: block; float: none; width: min(100%, 820px); max-width: 100%; height: auto; margin: 1rem auto 1.75rem; }
.fmd-content { line-height: 1.7; }
.fmd-content figure { margin: 1.5rem 0 2rem; }
.fmd-content figure img { display: block; width: 100%; height: auto; border: 1px solid #d8dee7; border-radius: 8px; }
.fmd-content figcaption { margin-top: .5rem; color: #535d6b; font-size: .94rem; }
.fmd-content video { display: block; width: 100%; max-height: 620px; margin: 1rem auto 2rem; background: #111; border-radius: 8px; }
.fmd-content .table-wrap { overflow-x: auto; }
@media (max-width: 700px) { main.container:has(.fmd-content) { width: 100%; padding-left: 1rem; padding-right: 1rem; } }
</style>

<div class="fmd-content" markdown="1">

For this group project, we examined how a carburetor’s venturi geometry affects airflow, pressure, and fuel delivery. Our presentation measured the carburetor, applied continuity and Bernoulli’s equation, and considered how throat size, overall scale, surface roughness, and fluid properties affect its operation.

Our group members were Asher, Grant, Daas, Roman, and Bishesh.

<video controls preload="metadata" poster="{{ '/assets/images/fluid-mechanical-dissection/carburetor-dimensions.png' | relative_url }}" aria-label="Carburetor fluid mechanical dissection presentation video">
  <source src="{{ '/assets/videos/fluid-mechanical-dissection.mp4' | relative_url }}" type="video/mp4">
  Your browser does not support the video player. You can <a href="{{ '/assets/videos/fluid-mechanical-dissection.mp4' | relative_url }}">open the presentation video</a> directly.
</video>

## Carburetor geometry

We measured the main dimensions shown in our presentation. The venturi narrows from a 2.5 cm inlet to a 1.5 cm throat, then expands toward the outlet. The bore and throttle plate are each 1.6 cm. The main jet diameter is 0.8 mm, and the idle port is 0.28 cm.

| Feature | Measured dimension |
|---|---:|
| Inlet diameter | 2.5 cm |
| Venturi throat diameter | 1.5 cm |
| Bore diameter | 1.6 cm |
| Throttle plate | 1.6 cm |
| Converging length | 2.6 cm |
| Diverging length | 2.9 cm |
| Main jet diameter | 0.8 mm |
| Idle port | 0.28 cm |

<figure>
  <img src="{{ '/assets/images/fluid-mechanical-dissection/carburetor-dimensions.png' | relative_url }}" alt="Our dimensioned carburetor drawing showing the inlet, throat, outlet, bore, butterfly valve, main jet, and measured dimensions." loading="lazy">
  <figcaption>Carburetor measurements and venturi sketches from our slides.</figcaption>
</figure>

## How the venturi draws fuel

We used the continuity equation to relate flow area and velocity. For steady flow, the mass flow rate remains constant; for incompressible flow, this gives the area-velocity relation:

`A₁V₁ = A₂V₂`

As air passes through the narrower throat, its velocity increases. Bernoulli’s equation relates that speed increase to a pressure decrease:

`P + ½ρV² + ρgz = constant`

<figure>
  <img src="{{ '/assets/images/fluid-mechanical-dissection/carburetor-equations.png' | relative_url }}" alt="Continuity and Bernoulli equations from our slides, alongside a basic carburetor cross-section." loading="lazy">
  <figcaption>Continuity and Bernoulli equations shown in our presentation.</figcaption>
</figure>

The lower pressure near the throat provides suction that helps draw fuel into the moving air. Our slide illustration marks the venturi throat as the lowest-pressure region and shows the air stream carrying fuel particles downstream.

<figure>
  <img src="{{ '/assets/images/fluid-mechanical-dissection/venturi-flow.png' | relative_url }}" alt="Presentation illustration of air accelerating through a venturi throat, where pressure is lowest and fuel enters the airflow." loading="lazy">
  <figcaption>Venturi flow and fuel entrainment illustration from our presentation.</figcaption>
</figure>

## Effect of a narrower throat

We compared the measured 15 mm throat with a hypothetical throat 10% narrower, or 13.5 mm. Holding the 25 mm inlet and flow rate at approximately 4.05 L/s fixed, the presentation estimates an inlet speed of 8.3 m/s. The throat speed is calculated from flow rate divided by area.

| Throat case | Throat area relative to measured | Air speed at throat | Estimated pressure drop from inlet |
|---|---:|---:|---:|
| Measured, 15 mm | 100% | 22.9 m/s | 275 Pa |
| Hypothetical, 13.5 mm | 81% | 28.3 m/s | 440 Pa |

The narrower throat produces an estimated suction ratio of about 1.6, or 60% more pressure drop. The slides also point out the tradeoff: an undersized throat restricts airflow at full throttle, so less air reaches the cylinder and peak power is limited. These are ideal pressure estimates assuming steady air at 1.20 kg/m³, with negligible losses and elevation change.

## Effect of scaling up the carburetor

We also asked whether a carburetor with every dimension doubled would still draw fuel on the same engine. At the same 4.05 L/s airflow, doubling the inlet from 25 to 50 mm and the throat from 15 to 30 mm gives four times the flow area and one-quarter the air speed. The estimated throat suction falls from 275 Pa to 17 Pa because the pressure drop is divided by 16.

Our slides estimate that lifting the gasoline requires 116 Pa. In the doubled-size example, the fuel must rise 16 mm instead of 8 mm, doubling the pressure needed. At 17 Pa suction, the estimated maximum fuel lift is about 2.4 mm, below the 16 mm required. This steady-flow estimate assumes the bowl is at inlet pressure and gasoline density is 740 kg/m³.

## Surface roughness and working fluids

Our presentation relates pressure loss to friction factor, length, diameter, density, and velocity:

`ΔP_L = f(L/D)(ρU²/2)`

It defines relative roughness as `ε/D` and Reynolds number as `Re = ρUD/μ`. The slides explain that a rougher surface increases turbulent friction losses and airflow resistance, while a smoother surface reduces losses and supports more predictable fuel metering.

| Fluid | Density, ρ (kg/m³) | Dynamic viscosity, μ (Pa·s) |
|---|---:|---:|
| Gasoline | 740 | 0.0006 |
| Water | 998 | 0.001 |
| Maple syrup | 1,330 | 0.2 |
| Honey | 1,420 | 10 |
| Air | 1.2 | 0.0000181 |

## Flow regime and operating limits

At the estimated 23 m/s throat speed, our slides calculate an air Reynolds number of approximately `2.3 × 10⁴`. They describe the throat flow as turbulent and use this to support applying Bernoulli’s equation, with suction increasing with the square of speed. The presentation estimates a minimum Reynolds number of about `1.05 × 10⁴` (around 1,500 rpm) for fuel lift; it says normal running is about twice that threshold, while pull-start conditions may fall below it and require choke.

The presentation also reports an average Mach number of 0.07 and a peak of 0.27, and a Strouhal number of 0.06, which it describes as quasi-steady flow. For fuel in the jet, it estimates a Reynolds number near 1,200 and identifies the flow as laminar.

The estimates on this slide use a 190 cc engine at 3,200 rpm with volumetric efficiency 0.8 and a 0.8 mm jet. The listed measured geometry includes a 15 mm throat, 25 mm inlet, 55 mm length, and an 8 mm fuel lift.

## What I learned from the analysis

The comparisons in our slides show that venturi sizing involves competing effects. A narrower throat raises air speed and suction, which can improve fuel lift, but it also increases the restriction on total airflow. A larger carburetor reduces throat velocity and suction at the same engine flow rate, which can prevent fuel from rising far enough to reach the air stream. Surface condition and fluid properties also affect the pressure losses and flow regime.

</div>
