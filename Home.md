Welcome to the OpenModelica wiki!

This wiki describes  UI improvements for `OMEdit` that I'm testing on [`new-omedit-ui`](https://github.com/achary/OpenModelica/tree/new-omedit-ui) branch.

Having some past experience with developing desktop GUI apps with Qt, I've noticed OMEdit's UI being slightly less intuitive than in could be as well as having certain details not exactly following de-facto standards.

These small edges contribute to:

- longer learning time for new users to explore the overall functionality and master the app
- making visual appearance less pleasant, causing the OpenModelica look like a "poorer" option when compared to commercial solutions.
- making working with the editor less efficient

Here are the grouped list of the ideas/proposals to address by refactoring UI slightly.

- [Main Menu](Main-Menu)
- [Dialog Windows](Dialog-Windows)
- [Context Menus](Context-Menus)
- [Main Toolbar](Main-Toolbar)
- [Document Windows](Document-Windows)
- [Package Management](Package-Management)
- [Keyboard Shortcuts](Keyboard-Shortcuts)
- [Navigation](Navigation)


## Questionable functionality

- "Save As" action is disabled for read-only files/model. Why?
- Impossible to turn grid on/off on read-only models, like from the standard
  library examples. Why?
- "File" -> "Open Directory" has an unclear purpose. I was able to open a
  directory with my `*.mo` models, but there were not visible. Other files were
  visible, but could not have been opened correctly, leading to a crash on an
  attempts. Why?
- The context menu in the Diagram View offers two actions for a selected model
  instance: Properties and Attributes. This split is very inconvenient way of
  editing all aspects of the instance. Is there a strong case for keeping this
  separation, rather than have a single dialog, where both (attributes and
  parameters) are available at one go (e.g. on separate tabs for instance)?

## Where are *.ui files?

It looks like most of `OMEdit` UI components (dialogs, widgets etc) has been developed "by hand", writing UI layout code and fine-tuning its parameters. This resulted with various dialog windows looking inconsistent one to another. There are various size buttons, event fonts used across UI. Spacing and sizes look pretty arbitraty. This creates overall not a great first impression when launching and learning OMEdit.

First question that comes to mind is why the UI coding process is not leveraged by *.ui files and QtDesigner application offerring support for that? IMO introducing *.ui files would separate process of fine-tuning visual UI parts from it's code-behind logic better and would allow to re-editing and testing look & feel of those individual UI elements without neccesity of compiling and runnning the app itself - thus much speeding the iteration loop.


## Diagram View improvements

- It's quite hard to pin-point the connectors precisely with mouse. A snap-to-connector feature would be helpful.
- It's quite hard to zoom to a vicinity of a small connector. Zooming with mouse scroll does not keep the zooming center point where the mouse cursor is, causing the point of interest escaping the cursor and leading to frustrating need of re-adjusting the view.
- When moving components (model instances) around the Diagram View, as well as when routing connections, a snap-in guides for sibling components should appear to enhance the overall layout consistency. This is inspired by editors like [Lucid](https://www.lucidchart.com/) or [Diagrams.net](https://app.diagrams.net/) as well as some CAD/drawing programs.


