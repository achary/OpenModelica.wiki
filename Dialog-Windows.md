
- "Sensitivity Optimisation" has non-standard, non-ergonomic dialog window.
- Many dialog windows have large font header in the dialog.
- "Debug Configurations" window looks weird in an empty state.
- Options window is too small and cannot be resized. It opens in a size that
  cannot fully display all options. So by default there are scrolls-bars within
  the right-hand-side section of the dialog. Very unergonomic.
- Some dialog windows have "OK" button but not cancel, even if it's possible to
  cancel them by closing or Esc key. Examples are: `File->Import->FMU` dialog.
- Some dialog have non-standard acceptance button. For example
  `File->Export->Figaro` has button titled "Export Figaro" instead of "OK" which
  would play exactly the same function, but would have the advantage of being
  consistent with the rest of modal dialog windows.
- The context menu in the Diagram View offers two actions for a selected model
  instance: Properties and Attributes. This split is very inconvenient way of
  editing all aspects of the instance. Is there a strong case for keeping this
  separation, rather than have a single dialog, where both (attributes and
  parameters) are available at one go (e.g. on separate tabs for instance)?
