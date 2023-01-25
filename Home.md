Welcome to the OpenModelica wiki!

This wiki describes  UI improvements for `OMEdit` that I'm testing on [`new-omedit-ui`](https://github.com/achary/OpenModelica/tree/new-omedit-ui) branch.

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
* [Package Management](Package-Management)
* [Keyboard Shortcuts](Keyboard-Shortcuts)
* [Navigation](Navigation)



## Questionable functionality

* "Save As" action is disabled for read-only files/model. Why?
* Impossible to turn grid on/off on read-only models, like from the standard library examples. Why?
* "File" -> "Open Directory" has an unclear purpose. I was able to open a directory with my *.mo models, but there were not visible. Other files were visible, but could not have been opened correctly, leading to a crash on an attempts. Why?
* The context menu in the Diagram View offers two actions for a selected model instance: Properties and Attributes. This split is very inconvenient way of editing all aspects of the instance. Is there a strong case for keeping this separation, rather than have a single dialog where both attributes and parameters are available (on separate table for instance)?


