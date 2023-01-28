Here is a list of various "weird" finding when inspecting main OMEdit menu:

- Not all actions available in the main menu. Some are available only in the
  toolbar, some only via context menus.
- Non-standard `Windows` (sub)menu location and content
- "Fit to Diagram" action is an *editing* action that modifies the underling
  data of the document. It should be in "Edit" menu instead of the "View".
- "File" menu items have non-standard namings. They should be simple: New...,
  Open..., Save etc.
- "File" menu misses Close action. This action is available in the document
  headers (from their context menu).
- "File" -> "New Composite Model" should be in the "File"->"New" submenu.
- "File" -> "System libraries" and "File" -> "Manage libraries" fit better to
  the "Tools" menu.
- "File" -> "Clear recent files" is too technical to be there at the top level.
  This action is anyway available as a button in the "Welcome" perspective
  (which is always available). So no need to bring this directly to the "File"
  menu.
-  Unclear what "File" -> "Save Total" stands for.
- "Data Reconciliation" and "Sensitivity Optimisation" menus have a single
  items
- Some actions (like for instance View->"Window"->"Cascade windows") are active
  in the menu even when they cannot perform (e.g. no windows are opened in this
  case). Others seem to be grayed out when unavailable. Consistency is missing
  throughout the UI - it's look & feel and its behaviour.
- "File" -> "Open Directory" has an unclear purpose. I was able to open a
  directory with my `*.mo` models, but there were not visible. Other files were
  visible, but could not have been opened correctly, leading to a crash on an
  attempts. Why?
- "Save As" action is disabled for read-only files/model. Why?
- Impossible to turn grid on/off on read-only models, like from the standard
  library examples. Why?

