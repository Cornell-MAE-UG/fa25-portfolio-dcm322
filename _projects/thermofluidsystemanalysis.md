---
layout: project
title: "Thermofluid System Analysis"
description: "A thermodynamic analysis of a four-stroke engine cycle, including mass and energy balances, entropy generation, and efficiency."
image: /assets/images/stroke.jpeg
imagealt: "Four stages of a four-stroke engine cycle: intake, compression, combustion and expansion, and exhaust."
technologies:
  - MATLAB
  - SolidWorks
  - Thermodynamic cycle analysis
---

<style>
main.container:has(.thermo-content) { max-width: 1080px; }
main.container:has(.thermo-content) > p:has(.project-image) { margin: 0 0 1.5rem; }
main.container:has(.thermo-content) .project-image { display: block; float: none; width: min(100%, 820px); max-width: 100%; height: auto; margin: 1rem auto 2rem; }
.thermo-content { line-height: 1.75; }
.thermo-content figure { margin: 1.5rem 0 2rem; }
.thermo-content figure img { display: block; width: 100%; height: auto; border: 1px solid #d8dee7; border-radius: 8px; }
.thermo-content figcaption { margin-top: .5rem; color: #535d6b; font-size: .94rem; }
.thermo-content .equation-card { margin: 1.1rem 0 1.5rem; padding: 1rem 1.25rem; overflow-x: auto; border-left: 4px solid #3a3f58; border-radius: 4px; background: #f1f4f7; }
.thermo-content .equation { min-width: max-content; color: #202a38; font-family: Georgia, 'Times New Roman', serif; font-size: clamp(1.1rem, 2.5vw, 1.45rem); line-height: 1.5; }
.thermo-content .equation-note { margin: .35rem 0 0; color: #535d6b; font-size: .95rem; }
@media (max-width: 700px) { main.container:has(.thermo-content) { width: 100%; padding-left: 1rem; padding-right: 1rem; } }
</style>

<div class="thermo-content" markdown="1">

We used a four-stroke engine to organize our thermodynamic cycle analysis. I describe the physical intake, compression, power, and exhaust processes first, then use idealized cycle balances to connect heat transfer, work, entropy generation, and thermal efficiency. The equations explain the model; our notes do not include a complete set of state temperatures or a numerical efficiency result, so I do not claim one here.

## Four-stroke engine cycle

| Stroke | What happens in the cylinder |
|---|---|
| Intake | The intake valve opens and the piston moves down, drawing in the air-fuel mixture. |
| Compression | The valves close and the piston moves up. The mixture is compressed, so its pressure and temperature rise. |
| Power | The spark ignites the mixture. Combustion raises the pressure, and the expanding gas pushes the piston down to produce work. |
| Exhaust | The exhaust valve opens and the piston moves up, pushing exhaust gas out. |

<figure>
  <img src="{{ '/assets/images/stroke.jpeg' | relative_url }}" alt="Four-stroke engine diagram showing intake, compression, combustion, and exhaust." loading="lazy">
  <figcaption>The four strokes that we used to explain the engine cycle.</figcaption>
</figure>

## System and mass balance

An engine exchanges air-fuel mixture and exhaust with its surroundings. For a steady operating condition, the average mass stored in the engine does not keep increasing or decreasing. Our notes express this as equal inlet and outlet mass flow rates:

<div class="equation-card">
  <div class="equation" role="math" aria-label="Mass flow rate in equals mass flow rate out; rate of change of mass in the control volume equals zero.">ṁ<sub>in</sub> = ṁ<sub>out</sub> &nbsp;&nbsp; and &nbsp;&nbsp; d m<sub>CV</sub>/d t = 0</div>
  <p class="equation-note">Here, ṁ is mass flow rate and m<sub>CV</sub> is the mass inside the engine control volume. This is a steady-flow balance; it does not mean that no air or exhaust passes through the engine.</p>
</div>

## Energy balance for the cycle

For a closed system, the first law says that the change in internal energy is heat added to the system minus work done by the system. Over a complete cycle, the working gas returns to its starting state, so its net internal-energy change is zero. The heat added during combustion is therefore balanced by the heat rejected and the net work produced.

<div class="equation-card">
  <div class="equation" role="math" aria-label="Change in internal energy equals heat added minus work out; over a complete cycle, change in internal energy is zero, so net work equals heat in minus heat out.">ΔU = Q − W &nbsp;&nbsp; → &nbsp;&nbsp; ΔU<sub>cycle</sub> = 0 &nbsp;&nbsp; → &nbsp;&nbsp; W<sub>net</sub> = Q<sub>in</sub> − Q<sub>out</sub></div>
  <p class="equation-note">W is positive when work leaves the system. Q<sub>in</sub> is heat added during combustion, and Q<sub>out</sub> is heat rejected during the cycle.</p>
</div>

Our notes use a constant-volume idealization for the heat-addition and heat-rejection parts of the cycle. With a constant specific heat at constant volume, c<sub>v</sub>, the heat quantities per unit mass are proportional to the temperature changes:

<div class="equation-card">
  <div class="equation" role="math" aria-label="Heat added per unit mass equals specific heat at constant volume times T three minus T two; heat rejected equals specific heat times T four minus T one.">q<sub>in</sub> = c<sub>v</sub>(T<sub>3</sub> − T<sub>2</sub>) &nbsp;&nbsp;&nbsp; q<sub>out</sub> = c<sub>v</sub>(T<sub>4</sub> − T<sub>1</sub>)</div>
  <p class="equation-note">T<sub>1</sub> through T<sub>4</sub> mark the cycle states in order. Lowercase q and w denote heat and work per unit mass; uppercase Q and W denote total energy.</p>
</div>

Subtracting the rejected heat from the added heat gives net work per unit mass. The relationship assumes the same c<sub>v</sub> for both heat-transfer steps in this idealized model.

<div class="equation-card">
  <div class="equation" role="math" aria-label="Net work per unit mass equals heat in minus heat out, which equals specific heat at constant volume times T three plus T one minus T four minus T two.">w<sub>net</sub> = q<sub>in</sub> − q<sub>out</sub> = c<sub>v</sub>[(T<sub>3</sub> − T<sub>2</sub>) − (T<sub>4</sub> − T<sub>1</sub>)]</div>
</div>

## Thermal efficiency

Thermal efficiency is the fraction of heat input converted to net work. Substituting the constant-volume heat expressions makes the specific heat cancel, giving the temperature-ratio form recorded in our notes.

<div class="equation-card">
  <div class="equation" role="math" aria-label="Thermal efficiency equals net work divided by heat input, equals one minus heat out over heat in, equals one minus T four minus T one divided by T three minus T two.">η<sub>th</sub> = w<sub>net</sub>/q<sub>in</sub> = 1 − q<sub>out</sub>/q<sub>in</sub> = 1 − (T<sub>4</sub> − T<sub>1</sub>)/(T<sub>3</sub> − T<sub>2</sub>)</div>
  <p class="equation-note">This form follows from the idealized constant-volume heat model. It is not a measured efficiency for a particular engine.</p>
</div>

The temperature differences show how the model relates heat addition and rejection to efficiency. To calculate a numerical value, I would need the state temperatures and a clearly defined set of ideal-cycle assumptions. Our notes do not provide those values. For a real engine, fuel energy input also depends on the fuel mass flow and its heating value; the relation is not just fuel flow multiplied by efficiency.

## Entropy generation and real losses

Entropy balance helps explain why a real engine produces less useful work than an ideal cycle. Entropy can cross the system boundary with heat, and irreversibilities generate entropy inside the system. Entropy generation cannot be negative.

<div class="equation-card">
  <div class="equation" role="math" aria-label="Change in system entropy equals entropy transferred with heat plus entropy generated; entropy generated is greater than or equal to zero.">ΔS<sub>sys</sub> = ∫(δQ/T)<sub>boundary</sub> + S<sub>gen</sub> &nbsp;&nbsp; with &nbsp;&nbsp; S<sub>gen</sub> ≥ 0</div>
  <p class="equation-note">For a complete cycle, the system returns to its initial state and ΔS<sub>sys</sub> = 0. That does not mean entropy generation is zero: generated entropy is balanced by entropy transfer out with heat.</p>
</div>

Our project notes identify combustion irreversibility, heat transfer across a finite temperature difference, and friction as sources of entropy generation. Reducing these losses can increase the work available from a given heat input, although actual engine design also has to meet combustion, durability, and operating constraints.

## Design tradeoffs discussed

Our notes considered increasing compression ratio as a possible route to higher ideal-cycle efficiency. There is a tradeoff: compressing the mixture more raises its temperature and pressure, which can increase the risk of knock, or autoignition, before the intended spark. Higher pressures also increase mechanical loads on pistons and other components.

The ideal cycle does not include all real losses. Friction, pumping work, heat transfer, and non-ideal combustion separate real engine performance from the idealized balance. We also noted turbocharging and supercharging as ways to increase intake mass flow and engine power. Boosting can affect part-load efficiency, but it also raises intake temperature and adds design constraints; our notes do not quantify these effects for a particular engine.

## What the analysis establishes

This project connected the four-stroke engine process to mass, energy, and entropy balances. The idealized equations show how temperature differences determine heat transfer, net work, and thermal efficiency. They also help explain why irreversibilities and mechanical limits matter when translating an ideal cycle into a real engine. A numerical performance result would require state data and assumptions that are not included in our current notes.

</div>
