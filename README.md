# Maxwell Viscoelastic Model — FreeFEM++

<p align="center">
  <img src="https://img.shields.io/badge/FreeFEM++-Simulation-blue?style=for-the-badge&logo=gnu&logoColor=white"/>
  <img src="https://img.shields.io/badge/Viscoelasticity-Maxwell%20Model-orange?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/ParaView-Animation%20Export-green?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/License-CC%20BY--NC%204.0-lightgrey?style=for-the-badge"/>
</p>

<p align="center">
  A 2D finite element simulation of <b>Maxwell viscoelastic behaviour</b> using FreeFEM++,
  with full ParaView animation export via VTK/PVD files.
</p>
<img width="1404" height="772" alt="max 0092" src="https://github.com/user-attachments/assets/8d9853cf-cbc9-4b9f-a198-23a6c74a880f" />

---

## Preview

Von Mises stress field showing stress relaxation over time in a clamped beam under constant traction.
High stress concentrates at the fixed left end and gradually relaxes as the dashpot accommodates the load.

| Early timestep | Late timestep |
|:-:|:-:|
| High stress at fixed end | Stress relaxes toward zero |
| Red zone at left boundary | Full beam transitions to blue |

---

## Physics

This simulation implements the **Maxwell viscoelastic constitutive model** — a spring and dashpot connected in series.

### Constitutive law

The total strain rate splits into elastic and viscous parts:

```
de/dt = (1/E) ds/dt  +  s/eta
```

Where:
- `E` = Young's modulus (elastic spring stiffness)
- `eta` = viscosity (dashpot resistance)
- `tau = eta/E` = relaxation time

### Internal variable formulation

At each time step, the viscous strain internal variable is updated:

```
ev(n+1) = (1 - fac) * ev(n)  +  fac * e(n+1)
```

where `fac = dt / (dt + tau)` is the implicit integration factor.

### Boundary conditions

| Boundary | Condition |
|----------|-----------|
| Left edge (label 4) | Fixed: ux = uy = 0 |
| Right edge (label 2) | Applied traction: ty = -500 Pa |
| Top / Bottom | Free (natural BC) |

---

## Material Parameters

| Parameter | Symbol | Value | Unit |
|-----------|--------|-------|------|
| Young's modulus | E | 70,000 | Pa |
| Poisson's ratio | nu | 0.3 | — |
| Viscosity | eta | 1,000,000 | Pa·s |
| Relaxation time | tau = eta/E | 14.29 | s |
| Time step | dt | 0.1 | s |
| Total steps | nt | 100 | — |
| Total simulation time | T | 10.0 | s |

---

## Repository Structure

```
maxwell-viscoelastic-freefem/
│
├── max.edp                  # Main FreeFEM++ simulation script
├── makepvd.edp              # Utility: generate maxwell.pvd from existing VTU files
├── maxwell_results/
│   ├── maxwell.pvd          # ParaView collection file (open this in ParaView)
│   ├── result_001.vtu       # Time step 1
│   ├── result_002.vtu       # Time step 2
│   └── ...                  # up to result_100.vtu
└── README.md
```

---

## How to Run

### Requirements

- [FreeFEM++](https://freefem.org/) v4.10 or later
- [ParaView](https://www.paraview.org/) v5.x or later

### Step 1 — Run the simulation

```bash
FreeFem++ max.edp
```

This will:
1. Create the `maxwell_results/` output directory automatically
2. Solve 100 time steps of the Maxwell viscoelastic problem
3. Save `result_001.vtu` through `result_100.vtu`
4. Write `maxwell.pvd` linking all files with correct time values

### Step 2 — Open in ParaView

1. Launch ParaView
2. File > Open > navigate to `maxwell_results/`
3. Change *Files of type* to `All Files (*.*)`
4. Select `maxwell.pvd` > OK
5. When prompted for a reader, choose **PVD Reader** > OK
6. Click **Apply**
7. Set color field to `vonMises` in the toolbar dropdown
8. Click **Rescale to Data Range Over All Timesteps** (double-arrow icon in toolbar)
9. Press Play

### Step 3 — Add deformation warp (optional)

```
Filters > Search > Warp By Vector
  Vectors:      ux uy
  Scale Factor: 50 to 200
  Apply
```

---

## Output Fields

Each `.vtu` file contains the following point data fields:

| Field name | Description |
|------------|-------------|
| `ux` | Displacement in X |
| `uy` | Displacement in Y |
| `sigxx` | Normal stress in X |
| `sigyy` | Normal stress in Y |
| `vonMises` | Von Mises equivalent stress |

---

## Common Errors and Fixes

| Error | Cause | Fix |
|-------|-------|-----|
| `syntax error: _` | Underscores not allowed in variable names | Rename `ev_xx` to `evxx` |
| `syntax error: load` | `load` is a reserved keyword in FreeFEM++ | Rename variable to `trac` |
| `syntax error: ?` | Nested ternary operators not supported | Use `if / else if / else` blocks |
| Only one VTU loads in ParaView | Opened individual file instead of series | Open `maxwell.pvd` instead |
| Time Array shows None | No time metadata in VTU files | Open `.pvd` with PVD Reader |

---

## Extending the Model

| Model | Change required |
|-------|----------------|
| Kelvin-Voigt | Add viscous term directly to stiffness matrix |
| Zener / Standard Linear Solid | Add equilibrium spring E0 in parallel with Maxwell branch |
| Generalized Maxwell (Prony series) | Add N internal variable arrays, one per branch |
| 3D version | Replace `mesh` with `mesh3`, use 6-component strain tensor |

---

## Author

**akshansh11**
GitHub: [https://github.com/akshansh11](https://github.com/akshansh11)

---

## License

<p>
<a rel="license" href="http://creativecommons.org/licenses/by-nc/4.0/">
<img alt="Creative Commons Licence" style="border-width:0" src="https://i.creativecommons.org/l/by-nc/4.0/88x31.png"/>
</a>
<br/>
This work is licensed under a
<a rel="license" href="http://creativecommons.org/licenses/by-nc/4.0/">Creative Commons Attribution-NonCommercial 4.0 International License</a>.
</p>

You are free to:

- **Share** — copy and redistribute the material in any medium or format
- **Adapt** — remix, transform, and build upon the material

Under the following terms:

- **Attribution** — You must give appropriate credit to **akshansh11** and provide a link to this repository
- **NonCommercial** — You may not use the material for commercial purposes

> Copyright 2025 akshansh11. All rights reserved for commercial use.
