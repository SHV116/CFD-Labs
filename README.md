# Computational Fluid Dynamics – Laboratory Exercises

ANSYS Fluent simulations from the CFD laboratory course at the **Warsaw University of Technology**, Faculty of Power and Aeronautical Engineering.

Each lab folder contains the final report (PDF), the input files needed to set the case up, and the exported results (contours, residuals, XY plots and Fluent reports) for every case that was run.

| Lab | Topic | Flow | Cases | Main result |
|-----|-------|------|-------|-------------|
| [Lab 2](Lab2_Laminar_Backward-Facing_Step) | Backward-facing step (2D) | Laminar, incompressible, Re<sub>h</sub> = 230 | 4 – mesh × discretisation order | Reattachment length within −5.9 % of experiment (refined mesh, 1st order) |
| [Lab 3](Lab3_Turbulent_Stepped_Pipe) | Stepped pipe (2D axisymmetric) | Turbulent, standard k-ε, Re<sub>D</sub> = 200 000 | 4 – inlet turbulence and near-wall treatment | Fine mesh + Enhanced Wall Treatment: reattachment error −1.8 % |
| [Lab 5](Lab5_Compressible_CD_Nozzle) | Converging–diverging nozzle (2D axisymmetric) | Compressible, transonic, k-ω SST | 5 – inlet pressure × solver, plus mesh adaptation | Shock captured; post-shock pressure within 0.6 % of normal-shock theory |

**Software:** ANSYS Workbench / DesignModeler / Meshing / Fluent 2026 R1 (Teaching licence)

## Repository layout

```
LabX_<topic>/
├── CFD_LabX_Report.pdf     final report
├── README.md               summary of the setup and results
├── setup/                  meshes, UDFs, inlet profiles, experimental data
├── geometry/               (Lab 5) geometry and original mesh
└── results/
    └── CaseN_<description>/  contour plots, residuals, exported .xy data, Fluent reports
```

`.xy` files are Fluent XY-plot exports and can be loaded back into Fluent (*File → Read → XY Plot data*) or parsed as plain two-column text.
