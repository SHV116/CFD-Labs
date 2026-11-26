# Lab 5 – Steady Compressible Flow through a Converging–Diverging Nozzle (2D axisymmetric)

Transonic air flow through a converging–diverging nozzle with the k-ω SST model. Two inlet total pressures were solved with both the density-based and pressure-based solvers, plus a fifth case with automatic mesh adaptation to sharpen the shock. Results are checked against 1D isentropic and normal-shock theory.

📄 **Report:** [CFD_Lab5_Report.pdf](CFD_Lab5_Report.pdf)

## Setup

| Item | Details |
|------|---------|
| Geometry | Length 0.40 m, inlet/outlet radius 0.10 m, throat radius 0.08 m, wall arc R = 0.26 m, A<sub>e</sub>/A* = 1.5625 – see [`geometry/`](geometry) |
| Mesh | Mapped 120 × 50, 6,000 quad cells, biased to the wall |
| Fluid | Air, ideal gas; operating pressure 0 atm (absolute pressures) |
| Boundary conditions | Pressure inlet p₀ = 0.9 or 1.1 atm, T₀ = 300 K; pressure outlet p<sub>b</sub> = 0.7369 atm |
| Convergence | Residual criteria off; net mass flow (inlet + outlet) monitored to ~10⁻⁶ kg/s |

## Cases

| Case | p₀ | p<sub>b</sub>/p₀ | Solver | Mesh | ṁ (kg/s) | vs theory | Max Mach |
|------|----|------------|--------|------|----------|-----------|----------|
| [1](results/Case1_p0-0.9atm_DensityBased) | 0.9 atm | 0.819 | Density-based | 6,000 | 4.213 | −1.5 % | 1.05 |
| [2](results/Case2_p0-1.1atm_DensityBased) | 1.1 atm | 0.670 | Density-based | 6,000 | 5.161 | −1.3 % | 1.39 |
| [3](results/Case3_p0-0.9atm_PressureBased) | 0.9 atm | 0.819 | Pressure-based | 6,000 | 4.190 | −2.1 % | 0.94 |
| [4](results/Case4_p0-1.1atm_PressureBased) | 1.1 atm | 0.670 | Pressure-based | 6,000 | 5.196 | −0.6 % | 1.30 |
| [5](results/Case5_p0-1.1atm_DensityBased_AdaptedMesh) | 1.1 atm | 0.670 | Density-based | Adapted, 49,944 | 5.185 | −0.8 % | 1.31 |

## Key findings

- The throat is choked in all cases; mass flow is 0.6–2.1 % below the isentropic value because the boundary layer reduces the effective throat area.
- At 1.1 atm a curved shock forms in the diverging section; the pressure behind it agrees with the normal-shock relation within 0.6 %.
- Flow separates from the diverging wall in every case (shock-induced at 1.1 atm), producing reversed flow at the outlet.
- Pressure-gradient-based mesh adaptation (Case 5) makes the shock 4× thinner (2.5 mm vs 10 mm) and moves it ~1 cm upstream.
- The density-based solver converged faster and captured the shock more sharply than the pressure-based solver.

<p align="center">
  <img src="results/Case5_p0-1.1atm_DensityBased_AdaptedMesh/machnumber.png" width="48%">
  <img src="results/Case5_p0-1.1atm_DensityBased_AdaptedMesh/pressure_axis.png" width="48%">
</p>
<p align="center"><em>Case 5 (adapted mesh) – Mach number and static pressure along the axis.</em></p>

## Results folder contents

Each case folder contains residuals, net mass-flow history, the Fluxes report, static pressure and Mach number contours, velocity vectors showing separation, and static pressure along the axis and across the throat (`.png` + exported `.xy`).
