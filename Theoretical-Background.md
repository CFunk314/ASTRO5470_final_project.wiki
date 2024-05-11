# Background

This program attempts to solve the boundary value isothermal wind problem with an additional force term. The momentum equation for a steady-state radial wind is given by:

$$ v\frac{dv}{dr}=-\frac{GM}{r^2}+\frac{1}{\rho}\frac{dP}{dr}+g_l $$

Where $v$ is the velocity at radius $r$, $M$ the planet mass, $P$ the pressure and $g_l$ the additional acceleration term. This is supplemented by the law of conservation of mass (continuity equation):

$$ \dot{M}=4\pi r^2v\rho=\text{constant} $$

We further assume that the wind is isothermal with sound speed $c_s$ that satisfies the equation of state $P=\rho c_s^2$. With an adiabatic index $\gamma$ we have $c_s=\sqrt{\gamma kT/m}$ with temperature $T$ and particle mass $m$. Then the final equation can be written in standard form as:

$$ \frac{dv}{dr}=\frac{-GM+2c_s^2+g_lr^2}{r^2(v^2-c_s^2)/v} $$

At the sonic point where $v=c_s$ the derivative is singular, so we apply the regularity condition that the numerator also be zero, giving a critical radius at $r_s$ given by:

$$ -GM + 2c_s^2r_s+g_lr_s^2=0 $$

The boundary value problem then is to solve for the transsonic solution which passes smoothly through the sonic point, starting at subsonic velocity below the critical radius and supersonic above the critical radius. In the case where $g_l=0$, this is the usual Parker solar wind problem. The addition of $g_l$ effectively shifts the critical point away from the usual Parker sonic point at $GM/2c_s^2$. Since the equation defining the velocity is nonlinear, solution of this problem requires a numerical integration.