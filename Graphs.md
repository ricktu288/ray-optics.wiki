[`graphs.js`](blob/master/simulator/js/graphs.js) defines some geometric figures and some geometric functions, and [`canvasPainter.js`](blob/master/simulator/js/canvasPainter.js) provides a method to draw such figures on the view.

These were originally from a separate project (also by Yi-Ting Tu but not on GitHub, discontinued for a long time), intended to be a straightedge-and-compass construction library for geometric education purpose.
Ray Optics Simulation was originated in 2010 as an "example" of that project, using straightedge-and-compass to simulate the reflection of a single ray by a linear mirror.
After Ray Optics Simulation became an independent project, these codes were continued used by it as a convenient toolbox, but rarely got updated as the original project gradually discontinued.

As a result, the objects and functions are not tailored for this app, looks very incomplete, and like some remnants of that project. In particular, many geometrical calculations are directly implemented elsewhere in this app, and only the canvas-paintings of the rays and some images are done by `canvasPainter`.

There is no reason to keep the original project now, and it would be great to move some other things currently in the simulator and tools code to here, making the code cleaner.

# Object structures

## `graphs.point(x, y)`
Describing a point in the scene.

**Properties**

- `x` (number): The x-coordinate of the point.
- `y` (number): The y-coordinate of the point.

## `graphs.line(p1, p2)`
Describing a straight line in the scene, defined by two points on the line.

**Properties**

- `p1` ([`graphs.point`](Graphs#graphspointx-y)): The first defining point.
- `p2` ([`graphs.point`](Graphs#graphspointx-y)): The second defining point.

## `graphs.ray(p1, p2)`
Describing a (geometrical) ray in the scene, defined by its endpoint and another point on the ray.

**Properties**

- `p1` ([`graphs.point`](Graphs#graphspointx-y)): The endpoint of the ray.
- `p2` ([`graphs.point`](Graphs#graphspointx-y)): The second defining point of the ray.

## `graphs.segment(p1, p2)`
Describing a line segment in the scene.

**Properties**

- `p1` ([`graphs.point`](Graphs#graphspointx-y)): The first endpoint of the segment.
- `p2` ([`graphs.point`](Graphs#graphspointx-y)): The second endpoint of the ray.

## `graphs.circle(c, r)`
Describing a circle in the scene.
- `c` ([`graphs.point`](Graphs#graphspointx-y)): The center of the circle.
- `r` (number): The radius of the circle.

