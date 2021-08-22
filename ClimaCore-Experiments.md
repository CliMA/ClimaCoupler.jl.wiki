# Table of Contents
1. [1D Heat Diffusion + Slab](#experiment1)
1. [Atmos + Richards/Bucket Eqns](#experiment2)
1. [Richards Eq + Root Model](#experiment3)

# 1D Heat Diffusion + Slab <a name="experiment1"></a>

## Model 1: Diffusive Column
The heat diffusion equation is 

![formula](https://render.githubusercontent.com/render/math?math=\color{lightgray}\partial_t%20T=\nabla\mu\nabla%20T)

$$
\partial_t T = \nabla \mu \nabla T
$$
with boundary conditions of 
$\partial_t T =  - n \cdot \nabla F$   at the bottom of the column and
$\partial_t T = 0$ at the top, and isothermal initial conditions. 
We also use this model to calculate  fluxes, $F$, as sescribed below.

## Model 2: Slab
The slab solves for temperature in a single layer, whose tendency is the accumulated fluxes divided by the coupling timestep plus a parameterisation of the internal processes, $G$.
$$
\rho h c \, \partial_t T_{sfc} = \phi_{sfc} / \Delta t_c  + G
$$

## Flux Calculation and Accumulation
Coupler request this to be done in Model 1 (assumed to have a shorter timestep). THe calculation for surface fluxes, $F$, is:

$$
F = R_{SW} - R_{LW} - SH 
$$
The zeroth order representation of the short (SW) and long (LW) wave radiation fluxes, sensible heat flux (SH) and storage (G) are calculated as:  
    $$SH = cp_d g_a (T_{sfc} - T_a) = cp_d g_a (T_{sfc} - T_a)$$
    $$R_{SW} = F_{sfc}^d - F_{sfc}^u = (1-\mu)\tau F_{sol} * (1 + \sin(2 \pi \tau_d^{-1} t))$$
    $$R_{LW} = F_{sfc}^u - F_{sfc}^d = \epsilon \sigma T_{sfc}^4 - \epsilon F_{a}$$
    $$G = \kappa_s (T_{sfc}-T_h)/h_s$$
The fluxes are accumulated by the model 1's timestepper as the prognostic equation
$$
\partial_t \phi_{sfc} = - \nabla n \cdot F.
$$

For the discrete formulation, please go here [add link], and (here)[add link] for parameter definition.

## Conservation Checks

# Atmos + Richards/Bucket Eqns <a name="experiment2"></a>

# Richards Eq + Root Model <a name="experiment3"></a>