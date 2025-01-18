# Rapu V4.0.0 is Here! 🎉

Over 20 revisions of the Rapu wiki, 7 versions of Rapu, and over 40 commits to the Rapu GitHub repository in just one day!

## What is Rapu?

Rapu is an extension that uses the power of **Java Reflection** to copy every component displayed on the screen. Can Rapu dynamically create components in the AI2 Distribution, just like the DynamicComponents extension? Yes, it can! Using the `Create` block, Rapu can create any component available in the AI2 Distribution. It also offers functions like `ClickListener` and `ListComponents`.

### Key Features

- **Dynamic Component Creation**: Create any AI2 Distribution component using the `Create` block.
- **Advanced Tools for Views**:
  - **Listeners**: `Click`, `LongClick`, `Focus`, and `Touch`.
  - **Property Adjustments**: Set Rotations (x/y), Elevation, Pivot (x/y), Opacity, Padding (Top/Bottom), Translations (x/y), Left & Right, Top & Bottom.
  - **Drag & Drop Functionality**.
  - **Retrieve Parent and Children** of components.
- **Component Listing**: List all components on your screen.
- **Copy Functionality**: Copy components, a unique feature not available in other dynamic component extensions.

### Limitations (and Resolution)

Initially, Rapu didn’t copy components as expected. Instead, it created blank versions of the components visible on the screen. This was resolved in version 1.5 with the introduction of the `GetComponent` block, allowing the copied component to resemble the original.

## What is Java Reflection?

Java Reflection is a feature of Java that enables the inspection and manipulation of classes, methods (purple, green, and yellow blocks), and fields (class variables). Rapu uses this capability to dynamically interact with components in ways not possible with traditional methods.

# Rapu V4.0.0 is out now!


## Download Link

[[Download Rapu.aix](https://github.com/bextdev/Rapu/raw/refs/heads/main/out/ph.bxtdev.Rapu.aix)](https://github.com/bextdev/Rapu/raw/refs/heads/main/out/ph.bxtdev.Rapu.aix)

## Credits

### Contributors to Rapu’s Success

- **Kumaraswamy**: Creator of Itoo – ListComponents block.
- **Yusuf Cihan**: Creator of DynamicComponents – Blocks for creating, copying, etc.
- **Gordon Lu**: Creator of ComponentUtil – Blocks for RotationX, RotationY, etc.
- **Kevin Kun**: Creator of CompCreator and DragAndDropAlt – Inspired listeners and drag-and-drop functionality.
- **Evan (MIT)**: Author of `GetComponentByName` block and code for `IsExtension`.
- **Hridoy**: Modified Evan’s code for component retrieval.
- **Other Contributors**: Salman, Aquib, Srikar, Cttricks, Nishyanth, Mohamed (creator of ComponentTools & RepositioningTools, the inspiration for EnableDragAndDrop & view management functions respectively), and Ken (since his extension is an inspiration for the EnableDragAndDrop block).

Thank you to everyone who contributed to making Rapu a reality! 🚀