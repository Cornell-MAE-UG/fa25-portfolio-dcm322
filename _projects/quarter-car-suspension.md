---
layout: project
title: "Coil and Air Spring Quarter-Car Suspension"
description: "A group comparison of coil and sealed air spring suspension models for ride comfort, wheel movement, and road response."
image: /assets/images/quarter-car/quarter-car-model.png
imagealt: "The report's two-degree-of-freedom quarter-car suspension model showing sprung mass, unsprung mass, suspension spring and damper, tire stiffness, and road input."
technologies:
  - State-space modeling
  - Frequency-response analysis
  - Python simulation
---

<style>
main.container:has(.quarter-car-content) { max-width: 1080px; }
main.container:has(.quarter-car-content) > p:has(.project-image) { margin: 0 0 1.5rem; }
main.container:has(.quarter-car-content) .project-image { display: block; float: none; width: min(100%, 820px); max-width: 100%; height: auto; margin: 1rem auto 2rem; }
.quarter-car-content { line-height: 1.7; }
.quarter-car-content figure { margin: 1.5rem 0 2rem; }
.quarter-car-content figure img { display: block; width: 100%; height: auto; border-radius: 8px; border: 1px solid #d8dee7; }
.quarter-car-content figcaption { margin-top: .5rem; color: #535d6b; font-size: .94rem; }
.quarter-car-content .equation-image { max-width: 760px; margin: .75rem auto; }
.quarter-car-content .matrix-image { max-width: 900px; margin: .75rem auto; }
.quarter-car-content .result-callout { padding: 1rem 1.2rem; background: #f1f4f7; border-left: 4px solid #3a3f58; margin: 1.5rem 0; }
.quarter-car-content .table-wrap { overflow-x: auto; }
@media (max-width: 700px) { main.container:has(.quarter-car-content) { width: 100%; padding-left: 1rem; padding-right: 1rem; } }
</style>

<div class="quarter-car-content" markdown="1">

I worked with Asher Ciardiello and Grant Corso on a comparison of conventional coil-spring and sealed air-spring quarter-car suspensions for MAE 3260 System Dynamics. Our goal was to understand how spring type, spring rate, damping, and air-chamber volume affect ride comfort and wheel movement.

On the report’s 50 mm road bump, the nonlinear air-spring model reduced RMS body acceleration from 1.113 to 1.009 m/s² and reduced settling time from 2.80 to 2.38 seconds. It also increased peak suspension travel by 1.27 mm. Those results show the tradeoff we investigated: smoother body response can require more suspension movement.

## My contribution

I developed the coil-spring suspension model and compared coil spring rates. I investigated how changing the coil rate affected RMS body acceleration and peak suspension travel. In my parameter study, a softer coil spring reduced RMS acceleration but increased suspension travel.

Asher modeled and linearized the air spring. Grant ran the Python bump simulations and compared the two suspension responses. The report’s state-space formulation, frequency-response study, and final conclusions were group work; I am not presenting those contributions as work I completed alone.

| Coil spring rate | RMS body acceleration | Peak suspension travel |
|---:|---:|---:|
| 12 kN/m | 1.005 m/s² | 51.4 mm |
| 16 kN/m | 1.113 m/s² | 49.9 mm |
| 20 kN/m | 1.252 m/s² | 48.4 mm |

## Quarter-car model

As a group, we expanded a single-mass suspension model into a two-degree-of-freedom quarter-car model. The sprung mass represents the vehicle body supported by the suspension. The unsprung mass represents the wheel, tire, and other parts moving with the wheel. A suspension spring and damper connect the two masses, while tire stiffness connects the wheel to the road input.

We defined body displacement and wheel displacement as upward-positive. Suspension compression is the wheel displacement relative to the body. We measured the system about static equilibrium, so gravity and the initial spring force cancel in the dynamic force balance.

<figure>
  <img src="{{ '/assets/images/quarter-car/quarter-car-model.png' | relative_url }}" alt="Two-degree-of-freedom quarter-car model from the report. The sprung body mass and unsprung wheel mass are connected by suspension spring k and damper c, and the tire spring kt connects the wheel to road displacement r(t)." loading="lazy">
  <figcaption>Quarter-car model from our report. The suspension spring represents either the coil spring or the sealed air chamber.</figcaption>
</figure>

Our report defined suspension compression and suspension force as follows:

<figure class="equation-image">
  <img src="{{ '/assets/images/quarter-car/equation-suspension-compression-force.png' | relative_url }}" alt="From the report: q equals wheel displacement z sub u minus body displacement z sub s; suspension force F equals k q plus c q dot." loading="lazy">
  <figcaption>Suspension compression and spring-damper force, reproduced from the report.</figcaption>
</figure>

The equations of motion apply Newton’s second law to each mass. The suspension force acts upward on the body and downward on the wheel. The tire force depends on the difference between road displacement and wheel displacement.

<figure class="equation-image">
  <img src="{{ '/assets/images/quarter-car/equation-motion.png' | relative_url }}" alt="The report's equations of motion: sprung mass times body acceleration equals suspension force; unsprung mass times wheel acceleration equals tire stiffness times road displacement minus wheel displacement, less suspension force." loading="lazy">
  <figcaption>Equations of motion from the report.</figcaption>
</figure>

| Baseline parameter | Value |
|---|---:|
| Sprung mass | 300 kg |
| Unsprung mass | 60 kg |
| Coil spring rate | 16.00 kN/m |
| Tire stiffness | 190.0 kN/m |
| Damping coefficient | 1,000 N·s/m |
| Gravity | 9.81 m/s² |

## State-space model

Our group defined four states: body position, body velocity, wheel position, and wheel velocity. Road displacement is the input. The report lists body displacement, body acceleration, suspension compression, and tire-load change as outputs.

The following state vector and matrices are reproduced from the report. The matrices retain the report’s parameter symbols; I have not substituted new numerical values.

<figure class="equation-image">
  <img src="{{ '/assets/images/quarter-car/equation-state-vector.png' | relative_url }}" alt="Report state vector x equals the transpose of body displacement, body velocity, wheel displacement, and wheel velocity; state equation x dot equals A x plus B u." loading="lazy">
  <figcaption>State definition and state equation.</figcaption>
</figure>

<figure class="matrix-image">
  <img src="{{ '/assets/images/quarter-car/state-matrices-ab.png' | relative_url }}" alt="State matrices A and B reproduced from the report. A contains the two position and velocity rows for the sprung and unsprung masses; B is zero except for tire stiffness divided by unsprung mass in its last entry." loading="lazy">
  <figcaption>State and input matrices A and B, as written in the report.</figcaption>
</figure>

<figure class="equation-image">
  <img src="{{ '/assets/images/quarter-car/equation-output-vector.png' | relative_url }}" alt="Report output vector y equals the transpose of body displacement, body acceleration, suspension compression, and tire-load change; y equals C x plus D u." loading="lazy">
  <figcaption>Output definition and output equation.</figcaption>
</figure>

<figure class="matrix-image">
  <img src="{{ '/assets/images/quarter-car/state-matrices-cd.png' | relative_url }}" alt="Output matrices C and D reproduced from the report. C defines body displacement, body acceleration, suspension compression, and tire-load change; D includes tire stiffness in the tire-load output." loading="lazy">
  <figcaption>Output matrices C and D, as written in the report.</figcaption>
</figure>

The report notes that the D matrix accounts for the direct effect of road displacement on tire force. We used these state-space models for the frequency-response comparison.

## Air spring and linearization

Asher modeled a sealed air chamber with constant effective area, using the same damper as the coil-spring model. The group assumed a polytropic exponent of 1.30. Gas pressure was calculated as absolute pressure, while air-spring force used gauge pressure. At equilibrium, the air spring supports the sprung mass.

| Air spring parameter | Value |
|---|---:|
| Effective area | 0.0150 m² |
| Ride-height chamber volume | 7.50 L |
| Polytropic exponent | 1.30 |
| Atmospheric pressure | 101.325 kPa |
| Equilibrium absolute pressure | 297.525 kPa |
| Linearized air spring stiffness | 11.603 kN/m |

The report’s air model relates chamber volume and pressure to suspension compression, then subtracts the equilibrium pressure to get incremental spring force.

<figure class="equation-image">
  <img src="{{ '/assets/images/quarter-car/equation-air-pressure.png' | relative_url }}" alt="Report air-chamber equations: V of q equals V zero minus effective area times q; p of q equals p zero times the ratio V zero over V of q raised to polytropic exponent n." loading="lazy">
  <figcaption>Volume and pressure model from the report.</figcaption>
</figure>

<figure class="equation-image">
  <img src="{{ '/assets/images/quarter-car/equation-equilibrium-pressure.png' | relative_url }}" alt="Report equilibrium pressure: p zero equals atmospheric pressure plus sprung mass times gravity divided by effective area, equal to 297.525 kilopascals absolute." loading="lazy">
  <figcaption>Equilibrium pressure used in the report.</figcaption>
</figure>

<figure class="equation-image">
  <img src="{{ '/assets/images/quarter-car/equation-air-force.png' | relative_url }}" alt="Report air spring force equation: incremental air force equals effective area times pressure difference; total suspension force adds damper force." loading="lazy">
  <figcaption>Incremental air spring force and total suspension force.</figcaption>
</figure>

We linearized the nonlinear air spring about ride height using a first-order Taylor expansion. The tangent slope at equilibrium gave the equivalent stiffness used in the linear state-space model. The report gives this equilibrium stiffness as 11.603 kN/m.

<figure class="equation-image">
  <img src="{{ '/assets/images/quarter-car/equation-air-linearization.png' | relative_url }}" alt="Report first-order Taylor expansion of air force around q equals zero, with the equilibrium force equal to zero." loading="lazy">
  <figcaption>First-order linearization about the equilibrium position.</figcaption>
</figure>

<figure class="equation-image">
  <img src="{{ '/assets/images/quarter-car/equation-air-stiffness.png' | relative_url }}" alt="Report air spring stiffness formula, derivative of air force at equilibrium equals n p zero effective area squared divided by volume zero, giving 11.603 kilonewtons per meter." loading="lazy">
  <figcaption>Linearized air spring stiffness from the report.</figcaption>
</figure>

<figure>
  <img src="{{ '/assets/images/quarter-car/air-spring-force-displacement.png' | relative_url }}" alt="Report plot of incremental spring force versus suspension compression. It compares the coil spring, the air spring tangent at ride height, and the nonlinear sealed air chamber." loading="lazy">
  <figcaption>Incremental spring force versus suspension compression. The nonlinear air spring stiffens in compression, while the tangent line approximates its response near ride height.</figcaption>
</figure>

## Frequency response

Our group used the eigenvalues of the state matrix to identify the body-bounce and wheel-hop modes. The damped natural frequency came from each pole’s imaginary part, and the damping ratio from its real part divided by its magnitude.

| Model | Mode | Poles (s⁻¹) | Damped frequency | Damping ratio |
|---|---|---:|---:|---:|
| Coil | Body bounce | −1.432 ± j6.914 | 1.10 Hz | 0.203 |
| Coil | Wheel hop | −8.568 ± j57.570 | 9.16 Hz | 0.147 |
| Linear air | Body bounce | −1.499 ± j5.895 | 0.94 Hz | 0.246 |
| Linear air | Wheel hop | −8.501 ± j56.908 | 9.06 Hz | 0.148 |

The Bode plot compares body displacement relative to road displacement. The air-spring model reduced the peak response from 8.85 dB to 7.45 dB and shifted the peak frequency from 1.09 Hz to 0.92 Hz. In our model, the largest difference appears near the body-bounce region; the wheel-hop frequencies remain close.

<figure>
  <img src="{{ '/assets/images/quarter-car/frequency-response-bode.png' | relative_url }}" alt="Report Bode plots comparing coil and linearized air suspension body displacement response magnitude and phase versus road frequency." loading="lazy">
  <figcaption>Bode plots of body displacement relative to road height for the coil and linearized air models.</figcaption>
</figure>

## Road bump response

Grant’s Python simulations applied a 50 mm raised-cosine road bump over 0.20 seconds. The report used a 0.5 ms time step. It calculated RMS body acceleration over the first two seconds and measured settling time after the bump exit, using a ±2% band around peak body displacement.

<figure class="equation-image">
  <img src="{{ '/assets/images/quarter-car/equation-raised-cosine-bump.png' | relative_url }}" alt="Report road input: a raised cosine bump with height H over duration T, zero outside the interval." loading="lazy">
  <figcaption>Raised-cosine road input used for the bump simulation.</figcaption>
</figure>

<figure>
  <img src="{{ '/assets/images/quarter-car/road-bump-responses.png' | relative_url }}" alt="Report simulation plots comparing coil and nonlinear air suspension body motion, body acceleration, suspension compression, and total tire load over time." loading="lazy">
  <figcaption>Responses to the 50 mm baseline bump. Shading marks the 0.20 second road input; the right-hand plots show the first 0.8 seconds.</figcaption>
</figure>

| Metric | Coil spring | Nonlinear air spring |
|---|---:|---:|
| Peak body displacement | 28.50 mm | 26.08 mm |
| Peak body acceleration | 4.90 m/s² | 4.61 m/s² |
| RMS body acceleration | 1.113 m/s² | 1.009 m/s² |
| Peak suspension travel | 49.89 mm | 51.16 mm |
| Minimum total tire load | 1.116 kN | 0.965 kN |
| Settling time after bump exit | 2.80 s | 2.38 s |

For this bump, the air spring improved the body-acceleration and settling-time measures, while the coil spring used less suspension travel and maintained a higher minimum tire load. The report calculated a 9.3% reduction in RMS body acceleration and a 0.42 second reduction in settling time for the air spring, with 1.27 mm more peak suspension travel.

## Parameter studies

I compared three coil rates while holding damping at 1,000 N·s/m. Lowering the coil rate from 20 to 12 kN/m reduced RMS body acceleration, while peak suspension travel increased. The group also varied air chamber volume while keeping static support force constant. Increasing volume reduced the air spring’s equilibrium stiffness and RMS acceleration while increasing travel.

| Spring setting | Rate | RMS body acceleration | Peak travel |
|---|---:|---:|---:|
| Coil | 12.00 kN/m | 1.005 m/s² | 51.4 mm |
| Coil | 16.00 kN/m | 1.113 m/s² | 49.9 mm |
| Coil | 20.00 kN/m | 1.252 m/s² | 48.4 mm |
| Air, 5 L | 17.41 kN/m | 1.198 m/s² | 48.5 mm |
| Air, 7.5 L | 11.60 kN/m | 1.009 m/s² | 51.2 mm |
| Air, 10 L | 8.70 kN/m | 0.948 m/s² | 52.5 mm |

The group varied damping at the baseline spring settings and used the same road input for each case.

| Damping | RMS acceleration, coil / air | Peak travel, coil / air | Settling time, coil / air |
|---:|---:|---:|---:|
| 650 N·s/m | 0.991 / 0.834 m/s² | 53.3 / 54.7 mm | 4.21 / 3.91 s |
| 1,000 N·s/m | 1.113 / 1.009 m/s² | 49.9 / 51.2 mm | 2.80 / 2.38 s |
| 1,600 N·s/m | 1.426 / 1.367 m/s² | 45.1 / 46.1 mm | 1.54 / 1.34 s |

Increasing damping reduced settling time and peak suspension travel in both models, but increased RMS body acceleration. When we matched both spring rates at 16 kN/m, the linear models produced identical bump responses. The nonlinear air model differed more from its linear approximation at larger bumps: maximum body-displacement difference increased from 4.5% for a 25 mm bump to 11.8% for a 65 mm bump.

## Conclusion

This project showed me how suspension design balances ride comfort, suspension travel, tire-road contact, spring stiffness, and damping. For the baseline 50 mm bump, the air spring reduced RMS body acceleration and settling time, while the coil spring required less suspension travel and maintained a higher minimum tire load. A useful advantage of the sealed air spring is that its stiffness can be adjusted through chamber volume to accommodate different vehicle loads.

My individual work focused on the coil-spring model and spring-rate comparison. The air-spring model and Python bump simulations were completed by my teammates, and our group combined those models to compare the suspension systems.

</div>
