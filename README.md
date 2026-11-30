# PowerPaint

A small paint program in Java Swing, written in late 2020 as a two-person assignment for a programming practicum
course.

## Features

- **Tools:** pencil, line, rectangle, ellipse and eraser, from the Tools menu or the toolbar
- **Two colors:** draw with the primary color (default purple) using the left mouse button and the secondary color
  (default gold) using the right; both can be changed from the Options menu
- **Thickness:** a 0–20 slider in Options → Thickness (0 turns drawing off)
- **Undo and redo:** Edit menu, or Ctrl+Z and Ctrl+Y
- **Clear** the canvas, and **Save** or **Load** a drawing (the list of shapes, written with Java serialization)
- **About** box under Help

## Run it

Needs a JDK (8 or newer). From the repo root:

```sh
javac -d bin $(find src -name '*.java')
java -cp bin controller.PowerPointMain
```

It also opens as an Eclipse project. The toolbar icons are loaded with Windows-style paths (`images\pencil.gif`),
so on macOS and Linux the buttons show their names instead of icons.

## Code

| Package | What's in it |
|---|---|
| `controller` | `PowerPointMain` (entry point; sets the Metal look and feel) |
| `controller.tools` | `PaintTool` interface, `AbstractPaintTool`, and one class per tool, each turning a mouse drag into a `java.awt.Shape` |
| `model` | `PaintedShape` (a shape with its color and width, kept for redraw, undo and save) and `UWColor` (the two default colors) |
| `view` | `PowerPaintGUI` (frame, menus, toolbar, shared `Action`s), `PaintPanel` (mouse handling, drawing, undo/redo stacks, save/load), `ColorIcon` (the color swatch shown in the menu) |
| `view.actions` | `ColorAction` and `ColorAction2`: the primary and secondary color pickers (`JColorChooser`) |

## Tech

Java, Swing and Java 2D (`Graphics2D`, `Shape`, `BasicStroke`), `Action` objects shared by menus and toolbar
buttons, `JColorChooser`, `JFileChooser`, object serialization.
