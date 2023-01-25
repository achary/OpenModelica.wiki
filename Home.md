Welcome to the OpenModelica wiki!

This wiki describes  UI improvements for `OMEdit` that I'm testing on `new-omedit-ui` branch.

Having some past experience with developing desktop GUI apps with Qt, I've noticed OMEdit's UI being slightly less intuitive than in could be as well as having certain details not exactly following de-facto standards. These small edges contribute to:
* longer learning time for the users to master the app
* making visual appearance less pleasant
* making practical working slightly less efficient

Here are the grouped list of the ideas/proposals to address by refactoring UI slightly.

## Main menu

* Not all actions available in the main menu
* Non-standard `Windows` (sub)menu location
* "Fit to Diagram" action is an editing action.
* "File" menu items have non-standard namings. They should be simple: New..., Open..., Save etc.
* "File" menu misses Close action.
* "File" -> "New Composite Model" should be in the File->New submenu.
* "File" -> "System libraries" and "File" -> "Manage libraries" fit better to the "Tools" menu.
* "File" -> "Clear recent files" is too technical to be there at the top level.
*  Unclear what "File" -> "Save Total" stands for.
* "Data Reconciliation" and "Sensitivity Optimisation" menus have a single items

## Dialog windows

* "Sensitivity Optimisation" has non-standard, non-ergonomic dialog.
* Many Dialog windows have large font header in the dialog.
* "Debug Configurations" window looks weird in an empty state.
* Options window is too small and cannot be resized. It opens in a size that cannot fully display all options. So by default there are scrolls-bars within the right-hand-side section of the dialog. Very unergonomic.

## Main toolbar

* "Bitmap" action has a weird icon as for an image.
* Simulate with... actions can be grouped into a drop-down button.
* "Check toolbar" and "Simulate toolbar" are too fine-grained as separate ones - they should be one.

# Questionable functionality

* "Save As" impossible on read-only files. Why?

## Working with hierarchical models
The action 
![image](https://user-images.githubusercontent.com/1964880/214630828-d9efcbff-b003-4295-9e37-d12863e058c0.png) (does not have its name)
 is not that helpful in getting in/out when working with hierarchical models. Breadcrumbs are missing.
