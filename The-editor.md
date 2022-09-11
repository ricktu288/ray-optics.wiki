## Mouse part (dragging part)

Describing a part of an object that the mouse interacts with.

**Properties**

- `part` (integer): An indication of the part. The value is set by the corresponding `objTypes`. For example, `1` may indicate the mouse interaction with the first control point of the object. The special value `0` is recognized by the editor, indicating that the mouse is dragging the entire object.
- targetPoint ([`graphs.point`](Graphs#graphspointx-y)): If this property is set, then the mouse part describes a control point with specific coordinates. This is recognized by the editor so that it can be used for popping up the coordinate box (when the user double-clicks or right-clicks such a point), or binding to a handle (when the user holds Ctrl and clicks such a point).

## Control point


## Snapping data

