The ray simulator. The code is in [`simulator.js`](../blob/master/simulator/js/simulator.js)

# Object structures

## Ray

Describing an (optical) ray in the simulator. It is a [`graphs.ray`](Graphs#graphsrayp1-p2) with some additional optical parameters.

**Properties**

- `p1` ([`graphs.point`](Graphs#graphspointx-y)): The beginning point of the ray.
- `p2` ([`graphs.point`](Graphs#graphspointx-y)): The second defining point on the ray.
- `brightness_s` (number): The intensity of the s-polarization component of the ray.
- `brightness_p` (number): The intensity of the p-polarization component of the ray. The dependence on polarization is currently only for calculating the intensity of reflected and refracted rays, and the phase between the two polarizations has no effect in the simulator. In non-color mode, the alpha value (between 0 and 1) when drawn on the canvas is the sum of the intensity of the two polarizations. In color mode, there is an additional transformation to avoid color satiation problem.
- `wavelength` (number): The wavelength of the ray in nanometers. Only has effect in color mode, and is currently only for simulating colors and aberration.
- `gap` (boolean): Whether the ray is the first ray in a bunch of "continuous" rays. This is for the detection of images to work correctly. The intersection of two rays is considered as a candidate of an image only if the second ray has `gap == false`.
- `isNew` (boolean): Whether the ray is just emitted by a source. This is to avoid drawing trivial initial extensions in the "Extended rays" mode.
- `exist` (boolean): Whether the ray has not been absorbed (when interact with some object).

# Functions

## `addRay(ray)`

**Arguments**

  1. `ray` ([ray](The-simulator#ray)): The ray to be added.

**Description**

Add a ray for simulation. Called by [`objTypes[id].shoot`](The-structure-of-a-tool-(obj)#shootobj) of light sources and [`objTypes[id].shot`](The-structure-of-a-tool-(obj)#shotobj-ray-rayindex-rp-surfacemerging_objs) of passive optical elements that generate more rays when being shot by a ray. 

## `getRayDensity()`

**Description**

Get the ray density set by the user depending on the modes (by default, the image-related modes have a higher density than ray-related modes, since image detection only works at high density).

**Return**

The value (number) is in linear scale. There is no specific physical interpretation of this number used in this app, and the relationship between linear densities and angular densities is chosen arbitrarily.