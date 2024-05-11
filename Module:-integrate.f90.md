This module contains subroutines for integrating the velocity equation using a Runge-Kutta 4-5 method with adaptive stepsizing. 

# run_integrate
The subroutine `run_integrate` performs the majority of the work by implementing the adaptive stepsizing using step doubling. It takes as inputs the start and ending radius indices `istart` and `iend`, the initial velocity `v0`, and the maximum allowed integration error `eps`, and writes outputs to the array `vout`. For each radius bin `rad(i)`, the subroutine call `rk4` once over the full stepsize `dr`, and twice over half the stepsize to get 4th and 5th order accurate results, respectively. The results are compared in `err`; if `err` is less than the predefined maximum `eps` (provided in `solve.f90`) then the stepsize is halved and the process repeated. Once the error is within `eps`, the integrator actually takes a step forward the resulting stepsize. This process continues until the radius has surpassed that of the next radius bin `rad(i+incr)`, at which point it saves the velocity in `vout(i+incr)`. The maximum number of step doublings is set in the code by the `itermax` variable as 10; if this is surpassed the code will output a warning. The `incr` variable is set to either 1 or -1, depending on if the integration should proceed outwards (to larger radius) or inwards (to smaller radius).

# rk4
The subroutine `rk4` takes one 4th order Runge-Kutta step at radius `r` and stepsize `dr`. The input `g` is the force at the given radius, used in the call to `derivs` to calculate the derivative term. The initial velocity is provided in the input `v`, and the ouput velocity in `vout`.

# derivs
The subroutine `derivs` evaluates the derivative of the velocity at radius `r` and velocity `v` given force `g`. The result is stored in `dvdr`. Note that this routine can produce a singularity when the velocity is too close to the sound speed.
