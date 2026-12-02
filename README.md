# JavaFX Paint

JavaFX Paint is a desktop drawing editor with line, freehand, rectangle,
square, circle, oval, triangle, and polyline tools. It supports on-canvas
previews, a grid, copy and paste, erasing, undo and redo, and editable fill,
stroke, and opacity. Drawings can be saved and loaded from the application.

## Project layout

- [Paint source](Assignment2/src/main/java/ca/utoronto/utm/assignment2/paint)
  contains the editor, canvas, tools, and model.
- [Maven configuration](Assignment2/pom.xml) targets Java 22.
- The paint entry point is
  `ca.utoronto.utm.assignment2.paint.Paint`. The supplied Maven launcher
  points to the separate `HelloApplication` example. To run the editor from
  an IDE, import `Assignment2`, select `Paint` as the main class, and provide
  the JavaFX Swing module required by [module-info.java](Assignment2/src/main/java/module-info.java).
