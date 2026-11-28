---
publish: "true"
title: "🙣 post 4: looking forward to spring"
published: 2026-11-28
modified: 2026-11-28
---
# closing out capstone 1 (work period of nov. 15–nov. 29)

The previous few weeks brought on a flurry of anxiety and action focused on finalizing aerodynamic and structural analyses as Team Wind Waker prepared for their then-impending Design Review Presentation. Now, we turn our attention towards 

Utilizing the parameters defined in Milestone II, Arturo assembled SolidWorks CAD models for the helical and straight-blade Vertical Axis Wind Turbines. From these models, structural integrity under operational loads was extracted using FEA.

<figure>
  <img src="FEA results.png" 
       style="width:100%">
  <figcaption>
    Fig. 1 — SolidWorks FEA stress distribution for the helical VAWT assembly.
  </figcaption>
</figure>

At the front lines of analytical simulation, Joshua refactored and debugged the Double-Multiple Streamtube (DMST) model he created within MATLAB. Concurrently, Maylee completed the final CFD simulations for straight blade and helical configurations in Q-Blade, modeling $C_p$ performance across various tip speed ratios, wind speeds, and RPMs. Using the simulated $C_p$ vs. TSR curves from Q-Blade and MATLAB, Joshua updated and redefined design parameters to increase $C_p$.

While the rest of the team concerned themselves with simulations, Miguel bridged the remaining gaps by covering the task of engineering documentation, synthesizing a design matrix for the PMA, expanding the project’s validation and execution plans per advisor suggestions, and finalizing the BOM.

Compiling all the semesters work into one presentation, the team brought their final design solution to their advisors and a jury of their peers. Team Wind Waker is currently looking to develop a skeleton for their final deliverable of the year: the Written Design Review Report.

# final design overview

Team Wind Waker’s finalized helical design features a pitched, helical VAWT architecture to decrease the discrepancy in power between Vertical Axis Wind Turbine and Horizontal Axis Wind Turbines. Two  VAWTs will be constructed, with one serving as a baseline, containing straight blades and a zero pitch. Both models utilize 3D-printed, NACA 0015 blades fabricated from PETG-CF to maximize the strength-to-weight ratio while remaining compatible with in-house additive manufacturing constraints.

The helical turbine will incorporate a 60° helicity ($\psi = 60^\circ$), and -2° pitch ($\beta = -2^\circ$) to optimize the VAWT’s power coefficient. Supporting arms (“struts”) for both configurations are to be constructed with a NACA 0012 profile, connecting the blades to a central aluminum shaft. From the shaft, a custom, team-designed step-down adapter will link the VAWT with the Missouri Wind and Solar PMA. 

<figure>
  <img src="Annotated Helical VAWT.png" 
       style="width:100%">
  <figcaption>
    Fig. 2 — CAD model of final rotor product for helical configuration.
  </figcaption>
</figure>

# analytical results

Comparative simulations from Q-Blade validated the pitched, helical design’s superiority over the baseline unpitched, straight-blade configuration. Across the evaluated wind speed and RPM spectrum, the pitched helical rotor demonstrated a 60% increase in peak power coefficient $C_p$ compared to the straight-blade model, achieving optimal energy capture at a TSR range of 1.5 to 2.0.

<figure>
  <img src="Performance Curves.png" 
       style="width:100%">
  <figcaption>
    Fig. 3 — Cp vs. wind speed ranges of 2-8 m/s at ~560 RPM for straight-blade and helical configurations.
  </figcaption>
</figure>

Structural integrity for the straight-blade and helical designs contained vary little variance. The FEA results showed that stress, strain, displacement, and FOS were within allowable ranges, proving that no structural sacrifices were made for power output. The optimized helical turbine maintained a high FOS of 2.12—a value higher than our target 2.0—at its weakest fastener joints for the worst case scenario of max load at 8 m/s wind speeds and 645 RPM. The stress peaked at 18.8 MPa (lower than our 40 MPa yield limit), thus our turbine will have no permanent deformation. Strain and displacement showed equally successful figures, being 0.41% and 1.40 mm respectively, confirming full elastic recovery and proper clearance for the frame under load.

# moving forward: winter break preparations

Looking to Capstone II, Team Wind Waker will transition from computational modeling and simulations into physical fabrication and validation testing. Over the winter break, the team will procure all necessary materials and components required for prototype assembly.

Namely, winter efforts will focus on acquiring the Missouri Wind and Solar PMA,  PETG-CF for blade fabrication, and raw aluminum stock for the central shaft and custom step-down adapter. Having these components prior to the spring semester will aid the the team in initiating 3D printing, machining, and validation testing upon return to school. 
