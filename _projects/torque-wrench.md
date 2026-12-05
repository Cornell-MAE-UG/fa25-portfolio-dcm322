---
layout: project
title: "Torque Wrench Design"
description: "My mechanical design and structural analysis of a torque wrench for a 600 lb·ft target."
image: /assets/images/torque-wrench/torque-wrench-full-view.png
imagealt: "Full side view of my torque wrench CAD model, with the complete handle and wrench head visible."
technologies:
  - Granta EduPack
  - Autodesk Fusion
  - ANSYS
---

<style>
main.container:has(.tw-page) { max-width: 1160px; }
main.container:has(.tw-page) > p:has(.project-image) { margin: 0; }
main.container:has(.tw-page) .project-image { display: block; float: none; width: 100%; max-width: 100%; margin: 1rem 0 2rem; }
.tw-page { line-height: 1.7; }
.tw-page figure { margin: 1.5rem 0 2.5rem; }
.tw-page figure img { display: block; width: 100%; height: auto; border: 1px solid #d8dee7; border-radius: 8px; }
.tw-page figcaption { margin-top: .55rem; color: #535d6b; font-size: .94rem; }
.tw-page .result-note { padding: 1rem 1.2rem; background: #f1f4f7; border-left: 4px solid #3a3f58; margin: 1.3rem 0; }
.tw-page .equation { margin: .85rem 0; padding: .8rem 1rem; overflow-x: auto; border-left: 3px solid #3a3f58; background: #f1f4f7; font-family: Georgia, serif; font-size: 1.15rem; }
@media (max-width: 700px) { main.container:has(.tw-page) { width: 100%; padding-left: 1rem; padding-right: 1rem; } }
</style>

<div class="tw-page" markdown="1">

I designed a mechanical torque wrench around a target of **600 lb·ft, or about 813.5 N·m**, and a fatigue life goal of **100,000 cycles**. I used material selection, hand calculations, Fusion CAD, and ANSYS to develop and evaluate the design. This page shows the work I can support with my current files and separates it from checks I have not completed.

## Project overview

| Design item | Current record |
|---|---|
| Torque target | 600 lb·ft, about 813.5 N·m |
| Fatigue life goal | 100,000 cycles |
| Starting material | 17-4 PH stainless steel, H1100 |
| CAD and analysis tools | Autodesk Fusion and ANSYS |
| Evidence shown | Fusion model, CAD exchange files, and ANSYS screenshots |

I wanted a wrench that could carry the required load without yielding and would remain practical to handle. The handle length gives me a useful lever arm, while the handle section and head transition affect stress and bending. I think my current CAD length is realistic for a full-size wrench, though a shorter version could be worth exploring if it still reaches the required torque comfortably.

## Material selection and what I learned

I started with **17-4 PH precipitation-hardening stainless steel in the H1100 condition**. The property values I used in my project notes are listed below. I liked the material’s corrosion resistance, recyclability, and machinability as practical qualities for a hand tool.

| Property | Value from my project notes |
|---|---:|
| Young’s modulus | 29.1 million psi |
| Poisson’s ratio | 0.275 |
| Density | 0.284 lb/in³ |
| Yield strength | 126 ksi |
| Fatigue strength | About 85 ksi at 100,000 cycles |
| Material cost | USD 3.15 per lb |

I learned that I had the heat-treatment trend backwards. I initially assumed a higher aging temperature would make the steel stronger. For 17-4 PH, H900 is the lower aging temperature and is associated with maximum hardness and strength; increasing the aging temperature can improve toughness. I used H1100 in my initial analysis. My next iteration would compare H900 and H1100 under the same geometry and load case. I have not run that H900 comparison yet. The manufacturer’s [17-4 PH data sheet](https://www.aksteel.nl/files/downloads/clf_datasheet_armco_17-4_ph_pdb_euro_102022_89.pdf) describes these condition and property tradeoffs.

One ANSYS material-tree label in my screenshots looks like “74-PH.” I believe it refers to 17-4 PH, but I need to confirm the material card and heat-treatment condition before treating that run as a verified H1100 result. I used the property values above from my project notes; the result screenshots do not show the full property card.

## How I checked the design

I used the following relationships to connect the applied load to stress and deformation. A complete hand calculation still needs the final section dimensions, force direction, support locations, and the correct geometry for each section. The equations below describe my calculation approach; I have not filled in missing dimensions or invented results.

### Torque and bending

For a force perpendicular to the effective handle length, torque is the force multiplied by its moment arm. That relationship tells me how much force is needed at the handle to reach the target torque. The same force also bends the handle, so I need to check the critical cross-section along the load path.

<div class="equation">Torque: T = F × r</div>

<div class="equation">Bending moment: M = F × L</div>

Here, T is torque, F is applied force, r is the effective torque arm, M is bending moment, and L is the distance from the force to the section being checked. I use consistent units such as lb·ft for torque and lb·in for a bending calculation in inch-based dimensions.

### Stress and yielding

For bending, I relate the moment to normal stress using the section’s moment of inertia. I use a maximum-shear check appropriate to the principal stresses and the actual geometry. The circular-shaft torsion equation is shown only as a special case; it should not be used for a non-circular wrench section without the right section analysis.

<div class="equation">Bending stress: σ = (M × c) / I = M / S</div>

<div class="equation">Maximum shear stress: τ<sub>max</sub> = (σ<sub>1</sub> − σ<sub>3</sub>) / 2</div>

<div class="equation">For a solid circular shaft in torsion: τ<sub>max</sub> = (T × c) / J</div>

Here, c is the distance from the section’s neutral axis to its outer surface, I is the area moment of inertia, S is the section modulus, and J is the polar moment of inertia. The first principal stress is the largest principal stress, and the third is the smallest; their difference gives the maximum shear stress.

For a three-dimensional stress state, I use von Mises stress to compare the combined stresses with the material’s yield strength.

<div class="equation">Three-dimensional von Mises stress: σ<sub>vm</sub> = √{[(σ<sub>1</sub> − σ<sub>2</sub>)² + (σ<sub>2</sub> − σ<sub>3</sub>)² + (σ<sub>3</sub> − σ<sub>1</sub>)²] / 2}</div>

<div class="equation">Yield safety factor: n<sub>y</sub> = S<sub>y</sub> / σ<sub>vm,max</sub></div>

The ANSYS plots below give stress results for specific runs. I still need to match each result to its load, material card, and CAD revision before I can report one final yield safety factor for the 600 lb·ft requirement.

### Fatigue, strain, and deformation

For fatigue, I need the stress range at the critical point and a cycle definition. A Goodman relation can help estimate a fatigue safety factor when its mean-stress assumptions and material data apply. The fatigue strength in my notes is a material value at 100,000 cycles; it does not by itself establish that my finished wrench lasts that long.

<div class="equation">Alternating stress: σ<sub>a</sub> = (σ<sub>max</sub> − σ<sub>min</sub>) / 2</div>

<div class="equation">Mean stress: σ<sub>m</sub> = (σ<sub>max</sub> + σ<sub>min</sub>) / 2</div>

<div class="equation">Goodman fatigue safety factor: 1 / n<sub>f</sub> = σ<sub>a</sub> / S<sub>f</sub>(N) + σ<sub>m</sub> / S<sub>ut</sub>, when its assumptions apply</div>

Here, S<sub>f</sub>(N) is fatigue strength at the target cycle count. I do not have a completed fatigue-life result or an ANSYS fatigue plot, so fatigue safety factor and fatigue life remain open checks. I am using about 85 ksi at 100,000 cycles as the fatigue-strength value for this project.

For a linear-elastic uniaxial check, strain is stress divided by Young’s modulus. Deflection depends on the actual support and loading arrangement, so I need the matching beam model or the ANSYS displacement result.

<div class="equation">Uniaxial elastic strain: ε = σ / E</div>

I did not perform fracture testing or a fracture mechanics analysis, so I do not report a fracture result.

## Fusion CAD and design development

The image at the top shows my working Fusion model in side view, including the long handle and head feature. I included the STEP models from my design process below. They represent different revisions, but I have not yet matched each model to a specific ANSYS run or confirmed which one is the final working geometry.

- [Wrench handle STEP model]({{ '/assets/cad/torque-wrench/wrench-handle.step' | relative_url }})
- [New wrench STEP model]({{ '/assets/cad/torque-wrench/new-wrench.step' | relative_url }})
- [New wrench FR STEP model]({{ '/assets/cad/torque-wrench/new-wrench-fr.step' | relative_url }})
- [New wrench 2 STEP model]({{ '/assets/cad/torque-wrench/new-wrench-2.step' | relative_url }})
- [New wrench 3 STEP model]({{ '/assets/cad/torque-wrench/new-wrench-3.step' | relative_url }}) — my latest saved STEP revision
- [Baseline CAD archive]({{ '/assets/cad/torque-wrench/torque-wrench-baseline-cad.dsco' | relative_url }})

My next design comparison is to keep the geometry and load case fixed while I compare the H1100 and H900 material conditions. I would then compare the stress, displacement, and safety factor results and decide whether the extra strength from H900 is useful for this wrench. I also want to check whether I can shorten the handle without making the required hand force impractical.

## ANSYS analysis

I included the actual ANSYS screenshots below. I separated the practice setup from my failed design runs and the later trial that worked. I report the values shown in the screenshots, but some result screens do not show their force or moment settings, so I cannot claim that my working trial verifies the full 600 lb·ft requirement.

### Practice setup

<figure>
  <a href="{{ '/assets/images/torque-wrench/practice-load-setup.png' | relative_url }}"><img src="{{ '/assets/images/torque-wrench/practice-load-setup.png' | relative_url }}" alt="ANSYS practice model with a 78.5 newton force applied to the end of a handle." loading="lazy"></a>
  <figcaption><strong>Practice load setup.</strong> This screenshot shows a 78.5 N force ramped over one second, along with the handle model and a fixed support. I keep this practice case separate from my design verification because it does not show the required torque load.</figcaption>
</figure>

### Earlier failed runs

I was not able to identify the specific failure cause for every early screenshot, so I have kept each caption to the plotted quantity and value.

<figure>
  <a href="{{ '/assets/images/torque-wrench/early-run-deformation.png' | relative_url }}"><img src="{{ '/assets/images/torque-wrench/early-run-deformation.png' | relative_url }}" alt="ANSYS directional deformation result with a maximum of 0.0021159 meters." loading="lazy"></a>
  <figcaption><strong>Directional deformation.</strong> The plot reports a maximum of 0.0021159 m. I do not have the full load setup in this screenshot.</figcaption>
</figure>

<figure>
  <a href="{{ '/assets/images/torque-wrench/early-run-von-mises.png' | relative_url }}"><img src="{{ '/assets/images/torque-wrench/early-run-von-mises.png' | relative_url }}" alt="ANSYS von Mises stress contour with a maximum of 3.3179 times 10 to the 7 pascals." loading="lazy"></a>
  <figcaption><strong>Equivalent stress.</strong> The plot reports a maximum von Mises stress of 3.3179×10⁷ Pa. I need the corresponding load settings to compare this result with the design requirement.</figcaption>
</figure>

<figure>
  <a href="{{ '/assets/images/torque-wrench/early-run-directional-deformation.png' | relative_url }}"><img src="{{ '/assets/images/torque-wrench/early-run-directional-deformation.png' | relative_url }}" alt="ANSYS X-direction deformation result with a maximum of 0.083302 inches." loading="lazy"></a>
  <figcaption><strong>X-direction deformation.</strong> The plot reports a maximum of 0.083302 in. This is directional displacement, not total deformation.</figcaption>
</figure>

<figure>
  <a href="{{ '/assets/images/torque-wrench/early-run-directional-deformation-2.png' | relative_url }}"><img src="{{ '/assets/images/torque-wrench/early-run-directional-deformation-2.png' | relative_url }}" alt="ANSYS X-direction deformation result with a maximum of 0.083274 inches." loading="lazy"></a>
  <figcaption><strong>X-direction deformation in a later view.</strong> The plot reports a maximum of 0.083274 in. I cannot tell from this result screen whether the load case changed from the earlier plot.</figcaption>
</figure>

### Failed high-stress run

One of my December 2 runs reached a maximum von Mises stress of 165,490 psi, or 165.49 ksi. If this run used the H1100 material properties in my notes, that stress is above the listed 126 ksi yield strength. Under that assumption, this run failed the yield check. I still need to confirm the assigned material condition in the ANSYS project.

<figure>
  <a href="{{ '/assets/images/torque-wrench/high-stress-run-deformation.png' | relative_url }}"><img src="{{ '/assets/images/torque-wrench/high-stress-run-deformation.png' | relative_url }}" alt="ANSYS X-direction deformation result with a maximum of 0.46661 inches." loading="lazy"></a>
  <figcaption><strong>X-direction deformation.</strong> The result shows a maximum of 0.46661 in. I do not have a stated deflection limit for this run.</figcaption>
</figure>

<figure>
  <a href="{{ '/assets/images/torque-wrench/high-stress-run-normal-stress.png' | relative_url }}"><img src="{{ '/assets/images/torque-wrench/high-stress-run-normal-stress.png' | relative_url }}" alt="ANSYS Z-axis normal stress with a maximum of 96,156 psi and a minimum of minus 81,316 psi." loading="lazy"></a>
  <figcaption><strong>Z-axis normal stress.</strong> The screenshot shows 96,156 psi maximum and −81,316 psi minimum. This is a directional normal-stress plot, not von Mises stress.</figcaption>
</figure>

<figure>
  <a href="{{ '/assets/images/torque-wrench/high-stress-run-von-mises.png' | relative_url }}"><img src="{{ '/assets/images/torque-wrench/high-stress-run-von-mises.png' | relative_url }}" alt="ANSYS von Mises stress plot with a maximum of 165,490 psi." loading="lazy"></a>
  <figcaption><strong>Equivalent stress.</strong> The plot reports a maximum von Mises stress of 165,490 psi. The marked maximum is near the head and handle transition, which is a useful area to examine when I revise the geometry.</figcaption>
</figure>

### Working trial

My later trial was the one that worked. Its maximum von Mises stress is lower than the high-stress run. I still need to confirm the applied torque, material card, and an acceptable deflection limit before I can say how it performs against the full design requirements.

<figure>
  <a href="{{ '/assets/images/torque-wrench/late-run-deformation.png' | relative_url }}"><img src="{{ '/assets/images/torque-wrench/late-run-deformation.png' | relative_url }}" alt="ANSYS Y-direction deformation result with a maximum of 1.1948 inches." loading="lazy"></a>
  <figcaption><strong>Y-direction deformation.</strong> The plot reports a maximum of 1.1948 in. I need to compare that displacement with an allowable deflection and verify its load case.</figcaption>
</figure>

<figure>
  <a href="{{ '/assets/images/torque-wrench/late-run-normal-stress.png' | relative_url }}"><img src="{{ '/assets/images/torque-wrench/late-run-normal-stress.png' | relative_url }}" alt="ANSYS normal stress result with a maximum of 9,427.3 psi and a minimum of minus 9,678.9 psi." loading="lazy"></a>
  <figcaption><strong>Normal stress.</strong> The screenshot reports 9,427.3 psi maximum and −9,678.9 psi minimum. This is not the equivalent stress result I use for the yield comparison.</figcaption>
</figure>

<figure>
  <a href="{{ '/assets/images/torque-wrench/trial-run-deformation.png' | relative_url }}"><img src="{{ '/assets/images/torque-wrench/trial-run-deformation.png' | relative_url }}" alt="ANSYS Y-direction deformation result with a maximum of 1.1948 inches." loading="lazy"></a>
  <figcaption><strong>Directional deformation.</strong> The plot shows 1.1948 in maximum displacement in the Y direction. I need to confirm that this is the appropriate direction for the stiffness check.</figcaption>
</figure>

<figure>
  <a href="{{ '/assets/images/torque-wrench/trial-run-von-mises.png' | relative_url }}"><img src="{{ '/assets/images/torque-wrench/trial-run-von-mises.png' | relative_url }}" alt="ANSYS von Mises stress plot with a maximum of 52,583 psi." loading="lazy"></a>
  <figcaption><strong>Equivalent stress in my working trial.</strong> The maximum is 52,583 psi. This is below the 126 ksi yield strength in my notes if the assigned material is 17-4 PH H1100. The screenshot alone does not prove the trial used 600 lb·ft.</figcaption>
</figure>

<figure>
  <a href="{{ '/assets/images/torque-wrench/trial-run-normal-stress.png' | relative_url }}"><img src="{{ '/assets/images/torque-wrench/trial-run-normal-stress.png' | relative_url }}" alt="ANSYS X-axis normal stress with a maximum of 9,427.3 psi and a minimum of minus 9,678.9 psi." loading="lazy"></a>
  <figcaption><strong>X-axis normal stress.</strong> The result shows 9,427.3 psi maximum and −9,678.9 psi minimum. The material tree in this screenshot appears to say “74-PH,” so I need to verify the material card before making a final comparison.</figcaption>
</figure>

## Results summary

| Measure | Requirement or reference | Result shown |
|---|---:|---|
| Applied torque | 600 lb·ft, about 813.5 N·m | I still need to match the working trial to its load setup |
| Fatigue life | 100,000 cycles | Not analyzed in the screenshots I have |
| Yield strength | 126 ksi in my project notes | Material property, not an FEA result |
| Fatigue strength | About 85 ksi at 100,000 cycles | Material property, not a component life result |
| Maximum von Mises stress | At required torque | 165.49 ksi in a failed run; 52.583 ksi in the working trial |
| Maximum deformation | At required torque | Directional results range across separate runs; allowable deflection not set |
| Yield safety factor | At required torque | Still needs a matched load case and verified material assignment |
| Fatigue safety factor | At required life | Not calculated |

## What I still need to verify

- I need to match each ANSYS result with its load settings and STEP revision.
- I need to confirm whether the material card is 17-4 PH H1100 and document a comparison with H900.
- I need to calculate the required-torque stress, strain, and deflection from the final dimensions and compare them with ANSYS.
- I need to define an acceptable deflection and decide whether my working trial meets it.
- I have not performed fatigue analysis or fracture testing, so those results are not claimed here.
- My ANSYS Workbench project is missing its companion project files. For now, I use the screenshots as my simulation evidence.

</div>

