# Rapu V2.0.0 is here! 🎉

Over 20 revisions of Rapu wiki, 7 versions of Rapu & Over 40 commits of the Rapu github repository in 1 day!

# What is Rapu?

Rapu is an extension that uses the power of Java Reflection to copy every components shown on-screen. Can Rapu dynamically create components in the AI2 Distribution just like the DynamicComponents extension? Yes, Rapu can, Rapu can create any component available in the AI2 Distribution using the `Create` block, Rapu indeed also has functions like ClickListener & ListComponents.

Rapu has tools for views such as Listeners (Click, LongClick, Focus & Touch), Setting Rotations (x/y), Elevation, Pivot (x/y), Opacity, Padding (Top/Bottom), Translations (x/y), Left & Right, Top & Bottom, Drag & Drop, Getting Parent, Getting Children. 

It could also even list down components of your screen & Has functionality of copying components as I said above (no Dynamic Component extension ever did that). 

# What is Java Reflection?

Java Reflection is a class made by Java, that access classes, methods (purple blocks, green blocks & yellow blocks), fields (variables of class).

Unfortunately, Rapu doesn't copy every component shown on screen as expected (What it means is Rapu copies in a way that no one expects). How? It has a list/dictionary of all components then get component's class. Since the component's class is the value of the dictionary and when you click Copy button. It copies all components shown on screen **but** It's just a blank version of all components visible in your screen.

Issue solved in V1.5, You can use the GetComponent block for the Copy method to look like original component.

# News (Your Favorite Blocks)

## Rapu V2.0.0 is here! 🎉

# How to Set Property/Enable Click Listener

To set property/enable click listener, You must type the component name you want to set property/enable click listener on

# How to copy a component using Rapu:

Copying a component in Rapu is very simple! (Image here using V1 of extension)

![](https://raw.githubusercontent.com/bextdev/Rapu/refs/heads/main/assets/howtouserapu.png)

Just drag `Button1.Click()` then drag `Rapu1.Copy` then drag `VerticalArrangement1` to it also drag `get id (variable)` to id, Then Rapu will do the rest (copy the components) for you :)

the additional step is you could use the `Rapu1.GetComponent` block then drag the join block and drag the text "Button" to it and the 2nd part of join, drag `get id (variable)`

# Download Link

[Download Rapu.aix](https://github.com/bextdev/Rapu/raw/refs/heads/main/out/ph.bxtdev.Rapu.aix)

# Credits

## The people that make Rapu exist

Kumaraswamy - Creator of Itoo - ListComponents block

Yusuf Cihan - Creator of DynamicComponents - Creating, Copying, and etc. blocks

Gordon Lu - Creator of ComponentUtil - RotationX, RotationY, and etc. blocks

Kevin Kun - Creator of CompCreator, DragAndDropAlt - Inspired me to develop the listeners (although Focus listener drew inspiration of Gordon's ComponentUtil), GetParent & GetChildren, and EnableDragAndDrop.

Evan (MIT) - He wrote the modified GetComponent block & some bits code for IsExtension

Hridoy - He modified Evan's code here: [How do I get component in Java (Post 9)](https://community.appinventor.mit.edu/t/how-do-i-get-component-in-java/125378/9)

Other contributors that help Gordon (Salman, Aquib, Srikar, Cttricks, Nishyanth & Mohamed ( Creator of the extension Gordon's ComponentUtil drew inspiration, also creator of RepositioningTools, The EnableDragAndDrop block draw inspiration of) ) - RotationX, RotationY, EnableDragAndDrop (for Mohamed) etc. blocks

Other people that I drew inspiration to make EnableDragAndDrop block (Ken)