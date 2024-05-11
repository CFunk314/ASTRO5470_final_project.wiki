This module provides subroutines for setting up the radius and force grids. 

# make_grids
The subroutine `make_grids` sets up the radius grid by pulling parameters `rmin` and `rmax` from the input file `input.nml` under the `grid_nml` namelist. The radius grid is linear, starting at `rmin` and ending at `rmax`, with a total number of radius points `nrad` also set in the input file. The resulting grid is stored in the `rad` array. Once the radius grid is built, the code further defines important variables from the input file under than `const_nml` namelist. These include the isothermal temperature `temp_const` in Kelvin, the adiabatic index `adiabatic_index`, the planet mass `m_planet` in units of jupiter masses, and the density and the critical radius `rho_crit` in g/cm^3. Using these parameters the subroutine sets the sound speed squared `cs_squared` and the gravitational acceleration contribution `gm`. 

# make_force
The subroutine `make_force` creates the grid of additional force values in the array `force`. Currently this pulls input parameters from the `force_nml` namelist. The force is set to a second degree polynomial in radius:

$$ g_l=a_0+a_1r+a_2r^2 $$

Note that the `a1` and `a2` constants have units of force/radius and force/radius^2, respectively. These should be carefully chosen in connection with the radius domain used by the code to ensure that the force is not too large that the critical point is shifted outside of the domain of integration.
