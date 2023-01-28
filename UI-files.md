## Where are *.ui files?

It looks like most of `OMEdit` UI components (dialogs, widgets etc) has been
developed "by hand", writing UI layout code and fine-tuning its parameters.
This resulted with various dialog windows looking inconsistent one to another.
There are various size buttons, event fonts used across UI. Spacing and sizes
look pretty arbitraty. This creates overall not a great first impression when
launching and learning OMEdit.

First question that comes to mind is why the UI coding process is not leveraged
by *.ui files and QtDesigner application offerring support for that? IMO
introducing *.ui files would separate process of fine-tuning visual UI parts
from it's code-behind logic better and would allow to re-editing and testing
look & feel of those individual UI elements without neccesity of compiling and
runnning the app itself - thus much speeding the iteration loop.

