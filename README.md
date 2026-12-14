# Numerical Methods for ODEs and PDEs

Three notebooks that build up from the simplest ODE solver to a 2D partial differential equation. Each one derives the scheme, codes it with NumPy, checks it against an exact solution, and then pushes it until it breaks to find out why.

![Error against step size for Euler, midpoint and RK4, with slopes 1, 2 and 4 and a rounding-error floor](figures/ode_convergence.png)

## The notebooks

**[01 · ODE solvers](01_ode_solvers.ipynb)**: Euler, midpoint (RK2) and RK4
- Exponential growth as a test problem, with the convergence order fitted from log-log error plots (1.00, 2.00, about 4)
- Why the local error per step is one power of h better than the global error
- RK4 hitting a rounding-error floor near h = 10⁻³, where smaller steps make it worse
- A mass on a spring: Euler's energy grows by exactly (1 + ω²h²) every step, so the solution blows up. Swapping one line (Euler-Cromer) keeps the energy bounded, and RK4 and SciPy's `solve_ivp` are compared too

**[02 · Advection schemes](02_advection_schemes.ipynb)**: upwind, FTCS and staggered leapfrog for a moving Gaussian pulse
- The Courant number and von Neumann stability analysis for each scheme
- Why upwind and leapfrog are both exact at C = 1
- The upwind smearing measured against the predicted numerical diffusion, D = vΔx(1 − C)/2, which matches to three decimal places
- Why FTCS is unstable for every step size
- Leapfrog's numerical dispersion: short waves travel too slowly and trail behind the pulse

![Upwind amplitude loss and leapfrog wave speed against wavenumber](figures/advection_errors.png)

**[03 · Heat diffusion](03_heat_diffusion.ipynb)**: the heat equation in 1D, then 2D, with FTCS
- Checks against the exact heat kernel and steady state
- The stability limit r ≤ 1/2 in 1D and r ≤ 1/4 in 2D, and the checkerboard pattern that appears exactly at the limit
- Heat sources, hot walls and a cold room in 2D

![A 1D pulse spreading as a Gaussian against the exact heat kernel](figures/heat_1d.png)

## Run it

```bash
pip install -r requirements.txt
jupyter notebook
```

Each notebook runs in a minute or two.

## About

I'm Kaiden Spero, a physics student at the University of Glasgow. These started as my Numerical Methods coursework (spring 2026). I've rewritten them as standalone write-ups and added the error analysis, stability and dispersion explanations, and comparisons that I didn't have at the time.
