[`graphs.js`](blob/master/simulator/js/graphs.js) defines some geometric figures and some geometric functions, and [`canvasPainter.js`](blob/master/simulator/js/canvasPainter.js) provides a method to draw such figures on the view.

These were originally from a separate project (also by Yi-Ting Tu but not on GitHub), intended to be a straightedge-and-compass construction library for geometric education purpose, and were only used by Ray Optics Simulation as a convenient toolbox. As a result, the objects and functions are not tailored for this app, looks very incomplete, and like some remnants of that project. In particular, many geometrical calculations are directly implemented elsewhere in this app and most of the canvas-paintings are not done in `canvasPainter.js`.

Since that original project has been discontinued for a long time, now it will be great to move other things currently in the simulator and tools code to here.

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

