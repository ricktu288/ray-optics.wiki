## Ray

Describing an (optical) ray in the simulator. It is a [`graphs.ray`](Graphs#graphsrayp1-p2) with some additional optical parameters.

**Properties**

- `p1` ([`graphs.point`](Graphs#graphspointx-y)): The endpoint of the ray.
- `p2` ([`graphs.point`](Graphs#graphspointx-y)): The second defining point on the ray.
- `brightness_s` (number): The intensity of the s-polarization component of the ray.
- `brightness_p` (number): The intensity of the p-polarization component of the ray. The dependence on polarization is currently only for calculating the intensity of reflected and refracted rays, and the phase between the two polarizations has no effect in the simulator. In non-color mode, the alpha value when drawn on the canvas is the sum of the two polarizations. In color mode, there is an additional transformation to avoid color satiation problem.
- `wavelength` (number): The wavelength of the ray in nanometers. Only has effect in color mode, and is currently only for simulating colors and aberration.