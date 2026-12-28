# Thin film mixing simulator

An interactive simulation of four elements (copper, indium, gallium and selenium) mixing inside a thin solar-cell film.

![Preview of the simulated film](preview.png)

## What you can do

- Play the mixing over time and see the share of each element at each depth.
- Change how fast each pair of elements swaps places. The film is solved again as you drag.
- Check four rules live: element totals are conserved, the film stays full, no share is negative, and the relative entropy does not increase.
- Compare a standard implicit scheme (2,000 steps) with an exponential one-step form (32 steps), both timed in your browser.

## Run it

Open `index.html` in a browser. There is nothing to install. An internet connection is only needed to load the font.

## Model

Four-species cross-diffusion on a closed one-dimensional film, with 70 finite-volume cells and dimensionless depth and time. The fast solver treats the linearization at equilibrium exactly and integrates the nonlinear remainder with a fourth-order exponential Runge-Kutta scheme (Krogstad, 2005). A correction after each step preserves element totals, filling and positivity.

This is a simulation, not a measured film. The swap rates are not fitted to a material. The learned initial trajectory and the sweep-based form are not included here.

## Authors

Jad Dabaghi and Jinan Charafeddine
De Vinci Higher Education, De Vinci Research Center, Paris La Défense

## References

- J. Dabaghi and V. Ehrlacher (2024). Structure-preserving reduced order model for parametric cross-diffusion systems. *ESAIM: M2AN* 58, 1201–1227. https://doi.org/10.1051/m2an/2024026
- S. Krogstad (2005). Generalized integrating factor methods for stiff PDEs. *Journal of Computational Physics* 203, 72–88. https://doi.org/10.1016/j.jcp.2004.08.006
