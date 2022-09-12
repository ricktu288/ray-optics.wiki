These functions are in [`parameterBox.js`](../blob/master/simulator/js/parameterBox.js) and is called by [`objTypes[id].p_box`](The-structure-of-a-tool-(obj)#p_boxobj-elem) to create controls in the parameter box.

## `createNumberAttr(label, min, max, step, value, func, elem)`

**Arguments**

  1. `label` (String): The label of the slider, usually `getMsg('locale_key')` is used.
  2. `min` (number): The minimal value of the slider.
  3. `max` (number): The maximal value of the slider.
  4. `step` (number): The step of the slider.
  5. `value` (number): The initial value of the slider. (Not the default value, but the current value when the user selects the object.)
  6. `func` (`function(obj, value)`): The callback function when the number changes, internally wrapped with `setAttr`. `obj` is the object instance to update the value of (not necessary the selected object if "Apply to All" is on), and value is the value of the slider/input box.
  7. `elem` (HTML element): The element where the controls are created as children.

**Description**

Create a number slider along with a label and an input box in `elem`.

## `createStringAttr`
## `createBooleanAttr`
## `setAttr`
