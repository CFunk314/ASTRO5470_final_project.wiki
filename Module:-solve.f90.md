This module provides subroutines for finding the critical radius and solving the resulting boundary value problem.

# initialize
The subroutine `initialize` sets parameters for the integration given in the `integ_nml` namelist. Currently the only parameter is `eps`, the maximum error allowed in each RK45 step. 

# find_rcrit
The subroutine `find_rcrit` finds the critical radius through rootfinding by bracketing. The equation to be solved for the critical radius is:

$$ g_lr^2+2c_s^2r-GM=0 $$

Where the array `force` stores the values of $g_l$ at each radius `rad`. The code loops through each radius interval and determines if the function flips sign within the interval by looking at the endpoints. Once a root is found, the code exits and returns the root in the variable `rcrit`. If no root is found, the code stops the program and returns an error message. The subroutine also prints a comparison of the critical radius with the usual Parker sonic radius.

# solve_bvp
The subroutine `solve_bvp` solves the boundary value problem by integrating from the critical radius `rcrit` to the boundaries `rmin` and `rmax`. It first finds the closest indexed radius to the critical radius as `icrit`, then integrates inward from `icrit` to `iend` at 1, the index for `rmin`. The initial velocity is set to the sound speed times `1.0-1.d-2`, a small deviation below 1, to ensure that the code bypasses the singularity.

A similar technique is used for the integration outwards in the second step, which integrates from `icrit+1` out to `nrad` given an initial velocity that is `1.0+1.d-2` above the sound speed. The result should be a velocity array `finvel` that is subsonic below the sonic point and supersonic above.

