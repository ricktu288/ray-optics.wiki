Contributions are welcome. Possible contribution includes but not limited to the following.

# Contributing a Tool

See [the structure of a tool](The-structure-of-a-tool-(obj)). The codes of the existing tools are in [`simulator/js/objs`](../tree/master/simulator/js/objs). See the README there for a correspondence with the name of the tool on the toolbar.

## A way to quickly test your own tools

After you complete the code `objTypes['id_of_your_tool'] = {...};`, a quick way to test it without modifying the toolbar is to execute the code directly in your browser's developer tool. And when you want to choose the tool, execute `AddingObjType = 'id_of_your_tool'`.

## Putting the new tools into the toolbar

You can just search for an existing tool id such as `protractor` or `beamsplitter` in `simulator/js/ToolBarViewModel.js`, `simulator/index.html`, `simulator/index.js`, and `simulator/locales/en.js` and add the corresponding lines for your tools. And also include an exported SVG image (use the "export" button) of your tools in `img/id_of_your_tool.svg` cropped to a suitable size.



# Contributing a locale

# Contributing an example