Welcome to the OpenModelica wiki!

This wiki describes  UI improvements for `OMEdit` that I'm testing on `new-omedit-ui` branch.

Having some past experience with developing desktop GUI apps with Qt, I've noticed OMEdit's UI being slightly less intuitive than in could be as well as having certain details not exactly following de-facto standards.

These small edges contribute to:

* longer learning time for new users to explore the overall functionality and master the app
* making visual appearance less pleasant, causing the OpenModelica look like a "poorer" option when compared to commercial solutions.
* making working with the editor less efficient

Here are the grouped list of the ideas/proposals to address by refactoring UI slightly.

* [Main Menu](Main-Menu)
* [Dialog Windows](Dialog-Windows)
* [Context Menus](Context-Menus)
* [Main Toolbar](Main-Toolbar)
* [Document Windows](Document-Windows)

## Package Management

* Three separate actions from "File"->"Manage Libraries" should actually be collapsed down to a single action that opens A package manager dialog, with all the actions: update index, install library, upgrade library etc. A list of externally installed libs, vs uninstalled should be visible there. This would be more in line with a typical way of handling such a list (external libs/add-ons/plugins etc) across many different desktop apps.

## Keyboard navigation

* Check Model, Simulation etc. are actions that are executed frequently. They deserve having a direct key shortcuts.
* Most widgets in dialogs don't have their "accelerator" key assigned. Making navigation with keyboard harder than necessary for advanced users.

## Questionable functionality

* "Save As" impossible on read-only files. Why?
* Ipossible to turn grid on/off on read-only models, like from the standard library examples. Why?
* "File" -> "Open Directory" has an unclear purpose. I was able to open a directory with my *.mo models, but there were not visible. Other files were visible, but could not have been opened correctly, leading to a crash on an attempts. Why?
* The context menu in the Diagram View offers two actions for a selected model instance: Properties and Attributes. This split is very inconvenient way of editing all aspects of the instance. Is there a strong case for keeping this separation, rather than have a single dialog where both attributes and parameters are available (on separate table for instance)?

## Navigation
The action 
![image](https://user-images.githubusercontent.com/1964880/214630828-d9efcbff-b003-4295-9e37-d12863e058c0.png) (does not have its name BTW)
 is not that helpful in getting in/out when working with hierarchical models. Breadcrumbs bar would be better.

The OMEdit lacks explicit Back/Forward navigation buttons that would allow to move between previously visited models etc. However, the functionality like that is surprisingly available from within the "Documentation Browser" side-panel via buttons:

![image](https://user-images.githubusercontent.com/1964880/214638765-d4358ba5-7959-4aed-a39d-07af937f9d52.png)

It should be promoted to be an app-level visible navigation actions, rather than hidden just there in the panel that may or may not be visible to the user.

