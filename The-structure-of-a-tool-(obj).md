A tool is described by a JavaScript object stored in <code>objTypes['<var>TOOL_ID</var>']</code> in the global scope, defined by <code><var>TOOL_ID</var>.js</code> in [`simulator/js/objs`](../tree/master/simulator/js/objs). See the README there for a correspondence with the name of the tool on the toolbar. This page describes the general methods of such a JavaScript object.

Not all of the methods are implemented in a single tool (e.g. [`mirror`](../blob/master/simulator/js/objs/mirror.js) does not emit rays, so no `shoot` method), and some methods are "inherited" from another tool or from a "prototype" tool (e.g. the mouse interaction of [`mirror`](../blob/master/simulator/js/objs/mirror.js) is exactly the same as a [`beamsplitter`](../tree/master/simulator/js/objs/beamsplitter.js), so are both from the [`lineobj`](../blob/master/simulator/js/objs/lineobj.js) prototype.)

An "instance" object created by the tool (called "tool instance" below), which contains coordinates and other data, will be stored (by the editor) in the array `objs` in the global scope, containing all of the objects currently in the scene. The instance object is converted to/from JSON during save/open/restore/undo/redo/cloning, so should be a pure object without class instance, methods, and multiple references. If some temporary data is to be stored in the tool instance, the prefix `tmp_` in the property name is used so that they will not be exported as JSON.

# Initialization

## `create(mouse)`

**Arguments**

  1. `mouse` ([`graphs.point`](Graphs#graphspointx-y)): The position of the mouse, snapped to grid if "snap to grid" is on.

**Description**

Called when the user click the view to create a new instance of this type of object. After this, the object (initial state) will be drawn in the view, and the mouse interaction enters the "construction" stage.

**Return**

An object (the "tool instance") with a property `type` being the id of the tool, and other custom data. The data are not required to be created at this stage, and can be added at later interaction.

# Add controls to the parameter box

If the tool has some parameters to be adjusted by the user, the following method is implemented.

## `p_box(obj, elem)`

**Arguments**

  1. `obj` ([tool instance](The-structure-of-a-tool-(obj))): The object
  2. `elem` (HTML element): The parameter box.

**Description**

Called when the user selects `obj` (it is selected automatically when the user creates it, so the construction may not be completed at this stage). Create the controls in the parameter box `elem`. The global boolean variable `colorMode` is used to decide whether some color-related parameters are to be shown.

The functions in [`parameterBox.js`](The-parameter-box#createnumberattrlabel-min-max-step-value-func-elem) are called to create the control. It is also possible to directly append child to `elem`.
The events of the control will be bound to some callback functions here, but is wrapped as
```javascript
setAttr(function(obj) {
  // Modify obj here
});
```
(For `createNumberAttr`, etc., the `setAttr` is called internally.)
If the user turn on "Apply to All", then the `obj` argument of the callback may not be the same instance "`obj`", but are of the same type.


For values with different convention (e.g. the sign of the focal length of a curved mirror), the settings is also created on the parameter box, even if they are actually global settings rather than a parameter of the object.

# Mouse interactions during the construction stage

In the construction stage, all mouse events from the editor are passed to here, so that the user can click on several point, or drag on the view, to construct the object.

## `c_mousedown(obj, mouse, ctrl, shift)`

**Arguments**

  1. `obj` ([tool instance](The-structure-of-a-tool-(obj))): The object.
  2. `mouse` ([`graphs.point`](Graphs#graphspointx-y)): The position of the mouse, snapped to grid if "snap to grid" is on.
  3. `ctrl` (boolean): Whether the user is holding the Ctrl key.
  3. `Shift` (boolean): Whether the user is holding the Shift key.

**Description**

Called when `mousedown` occurs on the view during the construction stage of `obj`. The `obj` can be modified here (e.g. adding a control point). The point where the construction starts is available as `constructionPoint` in the global scope.
If the construction is done, set:
```javascript
isConstructing = false;
```
then the construction stage will end.
## `c_mousemove(obj, mouse, ctrl, shift)`

Similar to `c_mousedown`. Called when `mousemove` occurs on the view during the construction stage of `obj`.

## `c_mouseup(obj, mouse, ctrl, shift)`

Similar to `c_mousedown`. Called when `mouseup` occurs on the view during the construction stage of `obj`.

# Binding control points from other objects

These methods are currently only implemented by the [`handle`](../tree/master/simulator/js/objs/handle.js) tool (which is not on the toolbar, but is created with the user holds Ctrl and clicks some control points). There may be other point-binding tools in the future, but the editor is not yet extended to support this.

## `c_addControlPoint(obj, controlPoint)`

**Arguments**

  1. `obj` ([tool instance](The-structure-of-a-tool-(obj))): The object.
  2. `controlPoint` ([control point](The-editor#control-point)): The control point to be bound.

**Description**

Called when the user binds a control point from another object (may not be of the same type) to `obj`.

## `c_finishHandle(obj, point)`

**Arguments**

  1. `obj` ([tool instance](The-structure-of-a-tool-(obj))): The object.
  2. `point` ([`graphs.point`](Graphs#graphspointx-y)): The point where the user clicks.

**Description**

Called when the user ends the binding stage for `obj` by clicking the empty space.

# Interactions with the user after the construction is done

## `move(obj, diffX, diffY)`

**Arguments**

  1. `obj` ([tool instance](The-structure-of-a-tool-(obj))): The object.
  2. `diffX` (number): The shift in x-coordinate
  3. `diffY` (number): The shift in y-coordinate

**Description**

Called when the user use arrow keys to move the object. Move the position of `obj` by (`diffX`, `diffY`).

## `clicked(obj, mouse_nogrid, mouse, draggingPart)`

**Arguments**

  1. `obj` ([tool instance](The-structure-of-a-tool-(obj))): The object.
  2. `mouse_nogrid` ([`graphs.point`](Graphs#graphspointx-y)): the real position of the mouse (without snapping to grid).
  3. `mouse` ([`graphs.point`](Graphs#graphspointx-y)): the position of the mouse, snapped to grid if "snap to grid" is on.
  4. `draggingPart` ([mouse part](The-editor#mouse-part-dragging-part)): The mouse part, originally and empty object, to be set by this function in case that the mouse can interact with that part of `obj`.

**Description**

Called when the editor needs to check whether the mouse can interact with `obj`, and if so, which part of it the user would be dragging if the user really clicked it. Despite the name, this method may be called even if no click is actually performed (due to the highlighing feature not in the original version).
`mouseOnPoint(mouse_nogrid, some_point)` and `mouseOnSegment(mouse_nogrid, some_segment)` can be used to test if the mouse is on the point or the segment.

In case that the mouse can interact with some part of `obj`, `draggingPart` should be set by this function to tell the editor about the information of the part. See [mouse part](The-editor#mouse-part-dragging-part) for the properties to be set.

**Return**

A boolean indicating whether some interaction can happen

## `dragging(obj, mouse, draggingPart, ctrl, shift)`

**Arguments**

  1. `obj` ([tool instance](The-structure-of-a-tool-(obj))): The object.
  2. `mouse` ([`graphs.point`](Graphs#graphspointx-y)): the position of the mouse, snapped to grid if "snap to grid" is on.
  3. `draggingPart` ([mouse part](The-editor#mouse-part-dragging-part)): The mouse part, the data previously set in `clicked` will be passed to here and can be modified here.
  4. `ctrl` (boolean): Whether the user is holding the Ctrl key.
  5. `Shift` (boolean): Whether the user is holding the Shift key.

**Description**

Called when the user is really dragging `obj`. Modify `obj` here according to the `draggingPart` set in `clicked`, the coordinate of the mouse, and whether the user is holding ctrl or shift. `draggingPart` can also be modified here.

# Draw the object

## `zIndex(obj)`

**Arguments**

  1. `obj` ([tool instance](The-structure-of-a-tool-(obj))): The object.

**Description**

Called before the simulator starts to draw the scene. Decide the sequence of the objects for which `draw` is called. If not implemented, the behavior is the same as if it returns `0`.

**Return**

A number. The smaller the number is, the earlier `draw` is called.

## `draw(obj, canvas, aboveLight)`

**Arguments**

  1. `obj` ([tool instance](The-structure-of-a-tool-(obj))): The object.
  2. `canvas` (HTML element): The canvas to be drawn on. However, the `ctx` from the global scope is used instead for the zooming feature to work properly.
  3. `aboveLight` (boolean): Indicating whether the rays has been rendered on the canvas.

**Description**

Called once before the simulator renders the light with `aboveLight == false` and once after with `aboveLight == true`. Draw the object on the canvas. The `ctx` in the global scope should be used. `getMouseStyle(obj, regular_color)` is used to get highlighted color automatically, and `obj == mouseObj` is used to test whether the hidden control points should be drawn.

When the scene is being exported to SVG, `ctx` is temporarily replaced by that provided by `canvas2svg.js`, which does not support certain commands and some behaviors are different from the real `ctx`. `ctx.constructor == C2S` is used to detect and do some workaround if needed.


# Interactions with the simulator

If the object is an optical element, some of the followings are implemented.

## `shoot(obj)`

**Arguments**

  1. `obj` ([tool instance](The-structure-of-a-tool-(obj))): The object.

**Description**

Called when the simulator is to start the rendering of rays. Creates the initial rays and add them to the simulator with [`addRay`](The-simulator#addrayray). Implemented only by light sources.

The ray density is accessed with [`getRayDensity`](The-simulator#getraydensity), and the global boolean variable `colorMode` is used to decide whether the wavelength should be set of the rays.

## `rayIntersection(obj, ray)`

**Arguments**

  1. `obj` ([tool instance](The-structure-of-a-tool-(obj))): The object.
  2. `ray` ([ray](The-simulator#ray)): The ray to be tested.

**Description**

Called when ray is to be tested whether it intersects with obj. Find whether they interset and find the nearset intersection if so. Implemented only by optical elements that affects or detect rays.

**Return**

If `obj` and  `ray` intersects, return a [`graphs.point`](Graphs#graphspointx-y) of the nearset intersection (the point at which `ray` will first shoot on assuming that there are no anything other than `obj` in the scene). Otherwise, return nothing.

## `supportSurfaceMerging`

A boolean property indicating whether the surfaces of this type of object can be merged with other objects with `supportSurfaceMerging == true`. Currently, only the refractor-typed objects has this set to `true`.

## `shot(obj, ray, rayIndex, rp, surfaceMerging_objs)`

**Arguments**

  1. `obj` ([tool instance](The-structure-of-a-tool-(obj))): The object.
  2. `ray` ([ray](The-simulator#ray)): The ray shot on `obj`
  3. `rayIndex` (integer): The index of the ray in the array of all rays currently in the scene in the simulator.
  4. `rp` ([`graphs.point`](Graphs#graphspointx-y)): The point of `obj` at which `ray` is shot on (which has been calculated in `rayIntersection`).
  5. `surfaceMerging_objs` (array of tool instances, not necessarily of the same type): The objects with at least one surfaces to be merged with the surface of `obj` where `rp` is on. This argument is set only if `supportSurfaceMerging == true`.

**Description**

Called when `ray` has been calculated to be shot on `obj` at the intersection `rp`. Perform the interaction between `ray` and `obj`. Implemented only by optical elements that affects or detect rays.

`ray` must be motified here. If `ray` is to be absorbed, set:
```javascript
ray.exist = false;
```
If ray is to be shoot out again, `ray` is motified to become the outgoing ray. Note that even when `obj` only detect the ray without changing its direction (such as in a detector), `ray` is still modified so that `ray.p1` is the same as `rp`.
If some other rays is generated (such as in a beamsplitter), [`addRay`](The-simulator#addrayray) to add the additional rays to the simulator.

Sometimes keeping tracks of all the rays may result in infinite loop (such as in a glass). Depending on the situation, some rays with brightness below a certain threshold (such as 0.01) may be neglected. In this case, the following is used so that the "detector" tool can estimate the error:
```javascript
totalTruncation += neglected_intensity_of_s_polarization + neglected_intensity_of_p_polarization;
```
If the incoming rays are in a "continuous" bunch and that the intensity of the outgoing rays becomes too small, such that the color rendering will be inaccurate, the rays may be re-grouped according to `!ray.gap && rayIndex % n == 0`.

If two or more objects with `supportSurfaceMerging == true` has overlapping surfaces (often acheived by using the grid), and if a ray shot on those surfaces together, only one of the object will be have the `shot` being called, and the other objects will be in the `surfaceMerging_objs` argument. In this case, this function must also deal with the combination of the surface before calculate the actual interaction (see below). Note that treating them as two very close surfaces does not work. This is an essential discontinuity of ray optics. In reality, this discontinuity is smoothed out at the scale of the wavelength, but this is not the purpose of this simulation.

# Interactions with surface-merging objects

If the object has `supportSurfaceMerging == true` (currently only for refractors), the following is implemented.

## `getShotType(obj, ray)`

**Arguments**

  1. `obj` ([tool instance](The-structure-of-a-tool-(obj))): The object.
  2. `ray` ([ray](The-simulator#ray)): The ray shot on `obj`.

**Description**

Called by `shot` of another object with `supportSurfaceMerging == true` and is merging the surface of `obj` to that object. Calculate whether the direction of the ray is from inside or from the outside (of `obj`, a refractor).

**Return**

Return `1` if from inside to outside, `-1` if from outside to inside, `0` if equivalent to not shot on the obj (this is the case if two surfaces from `obj` itself overlap at the shot point), `2` for problematic situation (such as the ray is parallel to the surface or shot as a cusp point).

