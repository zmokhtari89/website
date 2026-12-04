+++
title = "Bacteria Scanning a Porous Environment"
description = "A density-sensing tumbling strategy that speeds up active particles in crowded media by up to two orders of magnitude."
date = 2026-11-13
weight = 2

[extra]
thumbnail = "demo-web.mp4"
tags = ["Python", "Statistical Physics", "Molecular Dynamics", "Active Matter", "Anomalous Transport", "Porous Material"]
+++

## Problem

Bacteria such as *E. coli* and *P. putida* behave differently in porous media than in free space: they run for long stretches through open channels and reorient mostly when they get stuck. Can a simple rule capture this, and how much does it help? We asked what an active particle gains by tuning *when* it reorients to the geometry it is currently in.

## Approach

We simulated self-propelled trimers (minimal rod-like "bacteria") moving through a random field of disk-shaped obstacles, using a run-and-tumble model. Each trimer measures a **local area fraction** $\phi_{\rm local}$: how much of a small disk around its head overlaps with obstacles. Its tumbling rate $G$ then depends on that measurement:

- **Uniform $G$** (baseline): the particle tumbles at the same rate everywhere.
- **Sigmoidal $G$** (density sensing): the particle almost never tumbles in open space and tumbles frequently when it is boxed in.

<img src="sensing_mechanism.png" alt="Local density sensing and the two tumbling-rate models" style="display:block; margin:0 auto; max-width:70%;" />

We varied the obstacle density $\phi_{\rm o}$ and the reorientation time $\tau_{\rm re}$, and characterized transport with mean-squared displacements, waiting-time and chord-length distributions, and the fraction of particles that stay localised.

<video controls width="100%">
  <source src="demo-web.mp4" type="video/mp4">
</video>

*Trimers with sigmoidal (density-sensing) tumbling at obstacle area fraction $\phi_{\rm o}=0.6$.*

## Key Finding

Density sensing lets the local geometry pick the particle's path, and **diffusion speeds up by up to two orders of magnitude** compared with uniform tumbling. For the uniform model the diffusion coefficient is **non-monotonic** in the tumbling rate: tumbling too often wastes runs, and tumbling too rarely leaves particles stuck in dead ends.

<img src="msd_diffusion.png" alt="MSD for different reorientation times; inset: diffusion coefficient for sigmoidal (S) vs uniform (U) tumbling" style="display:block; margin:0 auto; max-width:60%;" />

As obstacles get denser, a growing fraction of particles becomes trapped in finite cages, and the relaxation time diverges as the percolation threshold is approached: this is a **localisation transition**. It can also be reached at lower density by making reorientations rarer. In dense media the advantage of sensing comes from escaping cages: the particle reorients mainly at dead ends, which cuts the mean trapping time roughly in half.

## Publication

Irani, Mokhtari & Zippelius, *Dynamics of bacteria scanning a porous environment*, [Phys. Rev. Lett. 128, 144501](https://journals.aps.org/prl/abstract/10.1103/PhysRevLett.128.144501) (2022). Preprint: [arXiv:2112.00533](https://arxiv.org/abs/2112.00533).
