These functions are in [`parameterBox.js`](../blob/master/simulator/js/parameterBox.js) and are called by [`objTypes[id].p_box`](The-structure-of-a-tool-(obj)#p_boxobj-elem) to create controls in the parameter box.

# Functions

## `createNumberAttr(label, min, max, step, value, func, elem)`

**Arguments**

  1. `label` (String): The label of the slider, usually `getMsg('locale_key')` is used.
  2. `min` (number): The minimal value of the slider.
  3. `max` (number): The maximal value of the slider.
  4. `step` (number): The step of the slider.
  5. `value` (number): The initial value of the slider. (Not the default value, but the current value when the user selects the object.)
  6. `func` (`function(obj, value)`): The callback function when the number changes, internally wrapped with `setAttr`. `obj` ([object instance](The-structure-of-a-tool-(obj))) is the object instance to update the value of (not necessary the selected object if "Apply to All" is on), and value (number) is the value of the slider/input box.
  7. `elem` (HTML element): The element where the controls are created as children.

**Description**

Create a number slider along with a label and an input box in `elem`.

## `createStringAttr(label, value, func, elem)`

**Arguments**

  1. `label` (String): The label of the text box, usually `getMsg('locale_key')` is used.
  5. `value` (string): The initial text. (Not the default text, but the current text when the user selects the object.)
  6. `func` (`function(obj, value)`): The callback function when the text changes, internally wrapped with `setAttr`. `obj` ([object instance](The-structure-of-a-tool-(obj))) is the object instance to update the text of (not necessary the selected object if "Apply to All" is on), and value (string) is the text of the text box.
  7. `elem` (HTML element): The element where the controls are created as children.

**Description**

Create a text box along with a label in `elem`.

## `createBooleanAttr(label, value, func, elem)`

**Arguments**

  1. `label` (String): The label of the text box, usually `getMsg('locale_key')` is used.
  5. `value` (boolean): The initial text. (Not the default value, but the current value when the user selects the object.)
  6. `func` (`function(obj, value)`): The callback function when the value changes, internally wrapped with `setAttr`. `obj` ([object instance](The-structure-of-a-tool-(obj))) is the object instance to update the value of (not necessary the selected object if "Apply to All" is on), and value (boolean) is the value of the checkbox.
  7. `elem` (HTML element): The element where the controls are created as children.

**Description**

Create a checkbox with a label in `elem`.

## `setAttr(func)`

**Arguments**

  1. `func` (`function(obj)`): The callback function. `obj` is an object instance

**Description**

Called `func` with the selected object if "Apply to All" is not checked. Called with all object instances of the same type as the selected object if "Apply to All" is checked.

