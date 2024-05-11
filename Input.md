The `input.nml` namelist file provides input parameters that the code will use. The namelists are separated into four blocks.

# grid_nml
This namelist provides parameters for the radius grid:

- `nrad`: integer, number of radius bins to use. Higher numbers result in greater accuracy but longer computation time.
- `rmin`: float, minimum radius to use in the domain, in cm.
- `rmax`: float, maximum radius to use in the domain, in cm.

# const_nml
This namelist provides various constants to be used by the code:

- `temp_const`: float, isothermal temperature to use, in Kelvin.
- `adiabatic_index`: float, value of the adiabatic index.
- `m_planet`: float, planet mass in units of Jupiter masses.
- `rho_crit`: float, density at the critical radius in g/cm^3.

# integ_nml
This namelist provides parameters for the integration:

- `eps`: float, maximum allowed relative error in each Runge-Kutta integration step.

# force_nml
This namelist provides parameters for the force function:

- `a0`: float, value of the constant force contribution, as an acceleration in cgs.
- `a1`: float, value of the force contribution proportional to radius, as an acceleration/radius in cgs.
- `a2`: float, value of the force contribution proportional to radius^2, as an acceleration/radius^2 in cgs.

