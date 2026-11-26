# Lab 2 – Laminar Flow over a Backward-Facing Step (2D)

Steady, incompressible, laminar flow of water over a backward-facing step at Re<sub>h</sub> = 230, compared with experimental velocity profiles and the measured reattachment length.

📄 **Report:** [CFD_Lab2_Report.pdf](CFD_Lab2_Report.pdf)

## Setup

| Parameter | Value |
|-----------|-------|
| Step height h | 10 mm (channel 20 mm → 30 mm) |
| Domain | x = −0.22 m (inlet) to 0.48 m (outlet), origin at the step corner |
| Reynolds number | Re<sub>h</sub> = 230 |
| Inlet | Parabolic profile, U = 0.023 m/s, u<sub>max</sub> = 1.5U, applied with a UDF ([`setup/inlet_velocity_profile_UDF.txt`](setup/inlet_velocity_profile_UDF.txt)) |
| Solver | Pressure-based, steady, SIMPLE |
| Convergence | Continuity and velocity residuals < 10⁻⁵ |

Experimental data (velocity profiles at x = 0 and x = 0.06 m, and reattachment length vs Re) are in [`setup/experimental_data`](setup/experimental_data).

## Cases

| Case | Mesh | Momentum scheme | Cells | Iterations | Reattachment (mm) | Error vs exp. (97.92 mm) |
|------|------|-----------------|-------|-----------|-------------------|--------------------------|
| [1](results/Case1_CoarseMesh_FirstOrder) | Coarse (3 mm) | 1st-order upwind | 2,111 | 243 | 62.19 | −36.5 % |
| [2](results/Case2_CoarseMesh_SecondOrder) | Coarse (3 mm) | 2nd-order upwind | 2,111 | 569 | 82.68 | −15.6 % |
| [3](results/Case3_FineMesh_FirstOrder) | Refined (~1.5 mm) | 1st-order upwind | 8,444 | 430 | 92.10 | −5.9 % |
| [4](results/Case4_FineMesh_SecondOrder) | Refined (~1.5 mm) | 2nd-order upwind | 8,444 | 1,457 | 113.18 | +15.6 % |

## Key findings

- Both the second-order scheme and mesh refinement lengthen the recirculation zone – first-order numerical diffusion acts like extra viscosity and makes the flow reattach early.
- Case 3 is closest to the measured reattachment length; Case 4 is the most accurate numerically, and its over-prediction is mainly attributed to the 2D model.
- At the step (x = 0) all cases give nearly the same profile (RMSE ≈ 2.8–3.0 mm/s); the difference comes from the ideal parabolic inlet vs the flatter measured profile.
- Total pressure loss is 0.29–0.31 Pa, higher for the first-order cases.

<p align="center">
  <img src="results/Case4_FineMesh_SecondOrder/velocity_x.png" width="48%">
  <img src="results/Case4_FineMesh_SecondOrder/reattachment.png" width="48%">
</p>
<p align="center"><em>Case 4 – X velocity (negative = backflow) and lower-wall shear stress used to locate reattachment.</em></p>

## Results folder contents

Each case folder contains residual history, static pressure, velocity magnitude, X velocity, velocity vectors and pathlines, the X velocity profiles at x = 0 and x = 0.06 m compared with experiment (`.png` + exported `.xy`), and the lower-wall X shear stress used for the reattachment point.
