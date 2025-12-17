# IRKGaussLegendre.jl

[![Build Status](https://github.com/SciML/IRKGaussLegendre.jl/workflows/CI/badge.svg)](https://github.com/SciML/IRKGaussLegendre.jl/actions?query=workflow%3ACI)


IRKGaussLegendre.jl provides an efficient Julia implementation of a 16th-order implicit Runge–Kutta method based on 8-stage Gauss–Legendre collocation.

The solver is fully integrated into the **DifferentialEquations.jl ecosystem** and supports **adaptive time stepping** and **SIMD vectorization**, enabling fast and highly accurate solutions of non-stiff ODE systems.

Gauss–Legendre IRK methods are symplectic and superconvergent (order 
2s for s stages), making them well suited for high-precision Hamiltonian dynamics. For general non-stiff ODEs, the fixed-point IRKGL16 implementation can compete with (and sometimes outperform) high-order explicit Runge–Kutta schemes, especially when vectorized.

Required Julia 1.5 version or higher

## Installation

This package can be installed using

```julia
julia>using Pkg
julia>Pkg.add("IRKGaussLegendre")
julia>using IRKGaussLegendre
```

## Solver options

### Available common keyword arguments

- **dt**: stepsize
- **saveat**: denotes specific times to save the solution at, during the solving phase. If saveat is given a number, then it will automatically expand to tspan[1]:saveat:tspan[2]. For methods where interpolation is not possible, saveat may be equivalent to tstops. The default value is [].
- **save_everystep**: saves the result at every step. Default is true (see keyword argument mstep)
- **adaptive**: =true (adaptive timestepping); =false (fixed timestepping)
- **maxiters**: maximum number of fixed-point iterations before stopping
- **abstol**: absolute tolerance in adaptive timestepping
- **reltol**: relative tolerance in adaptive timestepping


### Solver-specific keyword arguments

- **s**: the number of stages of the method, which determines its order 2s. Valid choices are s=8 (default value), s=6, s=4 and s=2.

- **second_order_ode** (boolean):

      - false (default): for a first-order form ODEProblem 
      - true: for a second-order form ODEProblem 

- **simd** (boolean):

      - true: SIMD-vectorized implementation (only  for Float32 or Float64)
      - false (default):  use the sequential implementation (works with arbitrary number types) 

- **fseq** (boolean):

      - true (default): user-supplied function evaluations are not SIMD-vectorized
      - false: user-supplied function evaluations are SIMD-vectorized


- **initial_extrapolation**: initialization method for stages.

        - false: basic initialization method
        - true (default): extrapolation from the stage values of the previous step


- **maxtrials**: maximum number of attempts to accept adaptive step size


### Available IRKGL16 variants:

These presets determine how much of the computation is SIMD-vectorized.

- **Fully vectorized implementation**: (simd=true, fseq=false)
- **Fully sequential implementation**: (simd=false, fseq=true)
- **Hybrid implementation** : (simd=true, fseq=true)
(all computations except the user-supplied function evaluations are SIMD-vectorized)

## Return Codes

The solver uses the standard ReturnCode symbols from SciMLBase for compatibility.

## Quick Start example: Hamiltonian System

This example solves the Hamiltonian system,

$$H(q,p) = \tfrac12(p_1^2 + p_2^2 + q_1^2 + q_2^2)$$

whose equations of motion are
$$
\dot{q} = p, \qquad \dot{p} = -q.
$$


```julia
using IRKGaussLegendre
function harmonic!(du, u, p, t)
    q1, q2, p1, p2 = u
    du[1] = p1
    du[2] = p2
    du[3] = -q1
    du[4] = -q2
end

u0 = [1.0, 0.0, 0.0, 1.0]
tspan = (0.0, 100.0)

prob = ODEProblem(harmonic!, u0, tspan)
sol = solve(prob, IRKGL16(); dt = 0.1, adaptive = false)
```

## Extended Example: Pythagorean Three-Body Problem

A full demonstration of IRKGL16 on the Pythagorean three-body problem  
(including performance comparisons and energy error plots) is available here:

**[Pythagorean three-body example](docs/src/examples/pythagorean_three_body.md)**


## More Examples

[Benchmark examples](https://github.com/mikelehu/Implicit_symplectic_can_outperform_explicit_symplectic/tree/main/Other%20Benchmarks)

## Implementation details

- [Antoñana, M., Makazaga, J., Murua, Ander. "Reducing and monitoring round-off error propagation
for symplectic implicit Runge-Kutta schemes."  Numerical Algorithms. 2017.](https://doi.org/10.1007/s11075-017-0287-z)

- [Antoñana, M., Murua, Ander. "SIMD-vectorized implicit symplectic integrators
can outperform explicit symplectic ones."  2025.](https://github.com/mikelehu/Implicit_symplectic_can_outperform_explicit_symplectic)



## Contact

If you have any questions or suggestions, feel free to open an issue or contact us at mikel.antonana@ehu.eus.

Updated December 05th, 2025
