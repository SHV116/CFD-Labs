# Lab 3 – Turbulent Flow through a Stepped Pipe (2D axisymmetric)

Turbulent water flow through a sudden pipe expansion at Re<sub>D</sub> = 200 000 using the standard k-ε model. The study looks at the effect of inlet turbulence boundary conditions and of near-wall treatment (wall functions vs Enhanced Wall Treatment) on the recirculation zone, compared with experiment.

📄 **Report:** [CFD_Lab3_Report.pdf](CFD_Lab3_Report.pdf)

## Setup

| Item | Details |
|------|---------|
| Turbulence model | Standard k-ε |
| Meshes | [`setup/coarse.msh`](setup/coarse.msh) (3,430 cells), [`setup/fine.msh`](setup/fine.msh) (9,200 cells, refined to 31,763) |
| Inlet profile | Fully developed pipe-flow profiles of u, k, ε – [`setup/inlet_profile_keps.prof`](setup/inlet_profile_keps.prof) |
| Experimental data | Axial velocity and k at x = −0.0381 m, axial velocity along r = 0.07271 m – [`setup/experimental_data`](setup/experimental_data) |

## Cases

| Case | Mesh | Near-wall treatment | Inlet k and ε | Iterations | Reattachment x<sub>R</sub> (m) | Error vs exp. (0.331 m) |
|------|------|---------------------|---------------|-----------|-------------------|--------------|
| [1](results/Case1_WallFunctions_InletProfiles) | Coarse | Standard wall functions | Profile file | 279 | 0.311 | −5.9 % |
| [2](results/Case2_WallFunctions_DefaultInlet) | Coarse | Standard wall functions | Fluent default (k = ε = 1) | 361 | 0.201 | −39.1 % |
| [3](results/Case3_WallFunctions_Ti4pct) | Coarse | Standard wall functions | Ti = 4 %, hydraulic diameter | 874 | 0.307 | −7.1 % |
| [4](results/Case4_FineMesh_EnhancedWallTreatment) | Fine (31,763) | Enhanced Wall Treatment | Profile file | 4,579 | 0.325 | −1.8 % |

## Case 4 – near-wall mesh refinement

The fine mesh was first run with wall functions, then switched to Enhanced Wall Treatment and refined at the walls (Fluent adaption) until y⁺ ≈ 1. Each step is kept in [`mesh_refinement/`](results/Case4_FineMesh_EnhancedWallTreatment/mesh_refinement):

| Step | Folder | Cells | y⁺ inlet pipe wall | y⁺ large pipe wall |
|------|--------|-------|-------------------|--------------------|
| Supplied mesh, wall functions | `0_supplied_fine_mesh_wall_functions` | 9,200 | 25 | 9 |
| Switch to EWT | `1_switch_to_EWT` | 9,200 | 24 | 3.6 |
| Refinement 1 | `2_refinement1` | 9,932 | 12 | 2.5 |
| Refinement 2 | `3_refinement2` | 11,393 | 6.3 | 1.4 |
| Refinement 3 | `4_refinement3` | 14,315 | 3.1 | 0.8 |
| Refinement 4 | `5_refinement4` | 20,135 | 1.5 | 0.4 |
| Refinement 5 | `6_refinement5` | 31,763 | 0.8 | 0.2 |

The converged solution (first then second order) is in [`final/`](results/Case4_FineMesh_EnhancedWallTreatment/final), including profile comparisons for all cases and the contour set in `final/contours`.

## Key findings

- Realistic inlet turbulence (Cases 1 and 3) gives nearly the same result; Fluent's default k and ε (Case 2) makes the recirculation zone 39 % too short.
- Wall functions on the coarse mesh capture the main recirculation well but cannot resolve the near-wall profiles or the corner vortex.
- The fine mesh with EWT (y⁺ ≈ 0.2–0.8) agrees best with experiment and is the only case that shows the secondary corner vortex – at ~16× the iterations on a 9× larger mesh.

<p align="center">
  <img src="results/Case4_FineMesh_EnhancedWallTreatment/final/ux_x-0.0381_compared_all_cases.png" width="48%">
  <img src="results/Case4_FineMesh_EnhancedWallTreatment/final/ux_r0.07271_compared_all_cases.png" width="48%">
</p>
<p align="center"><em>Normalised axial velocity at x = −0.0381 m and along r = 0.07271 m, all cases vs experiment.</em></p>
