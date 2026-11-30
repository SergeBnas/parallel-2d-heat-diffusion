# Parallel 2D Heat Diffusion with MPI over Tailscale

Parallel Programming project — ESIB, Université Saint-Joseph de Beyrouth.

**Team:** Kevin Khoury · Chawkat Choumane · Serge Bou Nassar

We simulate heat diffusion on a square plate with an explicit finite-difference scheme
and run it in parallel with MPI on a small cluster of three Ubuntu VMs connected through Tailscale.
The project covers a verified serial solver, a 1D strip decomposition, a 2D block decomposition
and a performance study of how the solver scales over the network.

## Contents

| File | Description |
|---|---|
| `Heat Project - Source Code.zip` | Complete source code: C++ solver (serial, strips, blocks), Makefile, tests, tools, configs and benchmark scripts. See `heat-project/README.md` inside the archive for build and run instructions. |
| `Parallel 2D Heat Diffusion Report.docx` | Project report: cluster setup, numerical method, decompositions, correctness checks and performance results. |
| `Parallel Heat Diffusion USJ.pptx` | Presentation slides. |

## Quick start

```bash
unzip "Heat Project - Source Code.zip"
cd heat-project
make
```

Then follow `heat-project/README.md` for running on one VM and across the cluster.
