The scene editor. The code is in [`editor.js`](blob/master/simulator/js/editor.js)

# Object structures

## Mouse part (dragging part)

Describing a part of an object that the mouse interacts with. For the interaction of direct dragging and entering the x-y coordinates, this JavaScript object is stored in `draggingPart` in the global scope. When a control point is bound to a handle, the corresponding mouse part is stored in `objs[...].controlPoints[...].mousePart`. Due to this, the object is required to be able to convert to/from JSON without losing information.

**Properties**

- `part` (integer): An indication of the part. The values are chosen by the corresponding [`objTypes[id]`](The-structure-of-a-tool-(obj)). For example, `1` may indicate the mouse interaction with the first control point of the object. However, there is a special value `0` is recognized by the editor, indicating that the mouse is dragging the entire object, so that the cloning feature (when holding Ctrl) can work.
- `targetPoint` ([`graphs.point`](Graphs#graphspointx-y)): If this property is set, then the mouse part describes a control point with specific coordinates. This is recognized by the editor so that it can be used for popping up the coordinate box (when the user double-clicks or right-clicks such a point), or binding to a handle (when the user holds Ctrl and clicks such a point).
- `targetPoint_` ([`graphs.point`](Graphs#graphspointx-y)): If this property is set instead of setting `targetPoint`, then the point will not be used for the coordinate box or handle, but is still recognized by the editor when deciding which part of which object the user want to interact with.
- `snapData` ([snapping data](The-editor#snapping-data)): If the corresponding [`objTypes[id]`](The-structure-of-a-tool-(obj)) calls the `snapToDirection` function, then this is used to store the temporary data for snapping during the mouse interaction.
- `hasDuplicated` (boolean): Indicate whether the object is cloned (if the user holds Ctrl) during the dragging. Only effective if `part == 0`. This is only set by the editor.
- `originalObj` ([object instance](The-structure-of-a-tool-(obj))): The status of the object before the interacting starts.
- `byHandle` (boolean): Indicate whether the interaction is initiated because the user is dragging a handle that binds to the part, rather than directly interact with the part. This is only set by [`objTypes['handle']`](../blob/master/simulator/js/objs/handle.js).

There can also be other properties set by the [`objTypes[id]`](The-structure-of-a-tool-(obj)) for storing temporary data, but they are not recognized by the editor.

## Control point

Describing an object along with one of its mouse part.

**Properties**

- `targetObj_index` (integer): The index of the object in the global `objs` array. (Note that index-changing functions such as `removeObj` needs to modify all the control point objects in order to keep the index accurate.)
- `mousePart` ([mouse part](The-editor#mouse-part-dragging-part)): The mouse part corresponding to `objs[targetObj_index]`.
- `newPoint` ([`graphs.point`](Graphs#graphspointx-y)): The new point the bound control point is moved to when using a handle.

## Snapping data

The temporary data stored in a mouse part when using the `snapToDirection` function.

