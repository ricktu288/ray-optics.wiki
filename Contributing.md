Pull requests are welcome. Possible contribution includes but not limited to the following.

# Contributing a tool

1. Add a script <code><var>TOOL_ID</var>.js</code> in [`simulator/js/objs`](../tree/master/simulator/js/objs) and write the code there. See the README there for a correspondence between the id with the name of the existing tool on the toolbar. See [the structure of a tool](The-structure-of-a-tool-(obj)) for documentation.

2. Add a script tag in [`simulator/index.html`](../blob/master/simulator/index.html) for the new tool.

At this stage, you can test the new tool by executing <code>AddingObjType = '<var>TOOL_ID</var>'</code> with the developer tool to choose the tool without being on the toolbar.

**Putting the new tools into the toolbar** (not required for the PR, since we may modify the layout anyway.)

3. You can just search for an existing tool id such as `protractor` or `beamsplitter` in `simulator/js/ToolBarViewModel.js`, `simulator/index.html`, `simulator/index.js` and add the corresponding lines.

**Add locales and images** (not required for the PR)

4. Add the corresponding strings to `simulator/locales/en.js`

5. Add an exported SVG image (use the "export" button) of your tools in <code>img/<var>TOOL_ID</var>.svg</code>. You may first open an existing image as background so that the exported SVG will be cropped automatically.


# Contributing a locale

# Contributing an example

# Restrictions

If some existing tools/components are modified, make sure that:

1. If a file is saved before the modification, it should be readable by the app after the modification, with the logic unmodified.
2. After opening such a file, the appearance within the canvas when none of the objects are selected and the mouse is not over any object should be essentially the same as before the modification (with the exception that the original behavior contains a bug which is fixed by the modification.)
3. If the default appearance of a tool (the appearance of an object newly created with the tool, without selection or mouse hovering) is modified, there should be a way to recover the original appearance, such as with a checkbox in the parameter box.

For a feature marked as "beta", 2. and 3. do not apply.
