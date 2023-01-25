Welcome to the OpenModelica wiki!

This wiki describes  UI improvements for `OMEdit` that I'm testing on `new-omedit-ui` branch.

Having some past experience with developing desktop GUI apps with Qt, I've noticed OMEdit's UI being slightly less intuitive than in could be as well as having certain details not exactly following de-facto standards.

These small edges contribute to:

* longer learning time for new users to explore the overall functionality and master the app
* making visual appearance less pleasant, causing the OpenModelica look like a "poorer" option when compared to commercial solutions.
* making working with the editor less efficient

Here are the grouped list of the ideas/proposals to address by refactoring UI slightly.

## Main menu

* Not all actions available in the main menu
* Non-standard `Windows` (sub)menu location and content
* "Fit to Diagram" action is an *editing* action that modifies the data of the document. It should be in Edit menu instead of View.
* "File" menu items have non-standard namings. They should be simple: New..., Open..., Save etc.
* "File" menu misses Close action.
* "File" -> "New Composite Model" should be in the File->New submenu.
* "File" -> "System libraries" and "File" -> "Manage libraries" fit better to the "Tools" menu.
* "File" -> "Clear recent files" is too technical to be there at the top level.
*  Unclear what "File" -> "Save Total" stands for.
* "Data Reconciliation" and "Sensitivity Optimisation" menus have a single items
* Some actions (like for instance View->Window->Cascade windows) are active in the menu even when they cannot perform (e.g. no windows are opened in this case). Others seem to be grayed out when unavailable. Consistency is missing throughout the UI behaviour.


## Dialog windows

* "Sensitivity Optimisation" has non-standard, non-ergonomic dialog.
* Many Dialog windows have large font header in the dialog.
* "Debug Configurations" window looks weird in an empty state.
* Options window is too small and cannot be resized. It opens in a size that cannot fully display all options. So by default there are scrolls-bars within the right-hand-side section of the dialog. Very unergonomic.
* Some dialog windows have "OK" button but not cancel, even if it's possible to cancel them by closing or Esc key. Examples are: File->Import->FMU dialog.
* Some dialog have non-standard acceptance button. For example File->Export->Figaro has button titled "Export Figaro" instead of "OK" which would play exactly the same function, but would have the advantage of being consistent with the rest of modal dialog windows.


## Context Menus

* "Library Browser" context menu (empty part of the tree) has actions New File and New Directory. Very confusing what these are for and how useful is a functionality that an OS/Filesystem native apps do much better. Suggestion - remove it.
* "Library Browser" as well as "Diagram View" context menus have option "Open Class". This is confusing because it looks like it applies to other types from Modelica, like Blocks, Types, Packages Icons etc. which are not strictly speaking "classes". Some other actions however, to same selected elements have naming "Check Model" or "Instantiate Model", also available for elements that are not of "Model" type. I guess they should be named simply "Open" or "Check" and that would remove the inconsistency.

## Main toolbar

* "Bitmap" action has a weird icon as for an image. I think sticking to de-facto standard of 
![image](https://user-images.githubusercontent.com/1964880/214665128-60f049ee-3609-493b-b0a5-03b7804a9653.png)
 would make it immediately clearer what this is about.
* Simulate with... actions can be grouped into a drop-down button.
* "Check toolbar" and "Simulate toolbar" are too fine-grained as separate ones - they should be one.

## Document windows

I refer to child windows with models opened as "document" windows, to match the terminology Qt is using for MDI paradigm used in OMEdit.

* They have strange header with three-view mode toolbar 
![image](https://user-images.githubusercontent.com/1964880/214665567-e4f1c6d9-8dea-439d-9f97-be14b345c810.png)
 (custom look & feel) plus an Info icon which duplicates the "View"->"Window"->"Documentation browser" action. Suggesting replacing with tabbed view like in excel (tabs on the bottom).
* document properties listed in the header should go to status bar. It's for exactly this kind of informations.
* in Subwindow mode, opening a model from a diagram opens new document window in degenerated state (zero height of the client area) looking like this: 
![image](https://user-images.githubusercontent.com/1964880/214657435-f11e820a-7223-4f91-bd60-c6742250b534.png). A user has to manually stretch this window in order to see anything at all.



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

