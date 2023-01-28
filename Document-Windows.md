I refer to child windows with models opened as "document" windows, to match the
terminology Qt is using for MDI paradigm used in OMEdit.

- They have strange header with three-view mode toolbar
  ![image](https://user-images.githubusercontent.com/1964880/214665567-e4f1c6d9-8dea-439d-9f97-be14b345c810.png)
  (custom look & feel) plus an Info icon which duplicates the
  "View"->"Window"->"Documentation browser" action. Suggesting replacing with
  tabbed view like in excel (tabs on the bottom).
- document properties listed in the header should go to status bar. It's for
  exactly this kind of informations.
- in Subwindow mode, opening a model from a diagram opens new document window
  in degenerated state (zero height of the client area) looking like this:
  ![image](https://user-images.githubusercontent.com/1964880/214657435-f11e820a-7223-4f91-bd60-c6742250b534.png).
  A user has to manually stretch this window in order to see anything at all.
