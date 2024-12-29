# What is Rapu?

Rapu is an extension that uses the power of Java Reflection to copy every components shown on-screen. Can Rapu dynamically create components in the AI2 Distribution just like the DynamicComponents extension? Yes, Rapu can, Rapu can create any component available in the AI2 Distribution using the `Create` block, Rapu indeed also has functions like ClickListener & ListComponents.

# What is Java Reflection?

Java Reflection is a class made by Java, that access classes, methods (purple blocks, green blocks & yellow blocks), fields (variables of class).

Unfortunately, Rapu doesn't copy every component shown on screen as expected (What it means is Rapu copies in a way that no one expects). How? It has a list/dictionary of all components then get component's class. Since the component's class is the value of the dictionary and when you click Copy button. It copies all components shown on screen **but** It's just a blank version of all components visible in your screen.

Issue solved in V1.5, You can use the GetComponent block for the Copy method to look like original component.

# News (Your Favorite Blocks)

Rapu now has the features you promised!

<img src="https://raw.githubusercontent.com/bextdev/Rapu/refs/heads/main/assets/GetComponentByNameBlock.png">


<img src="https://raw.githubusercontent.com/bextdev/Rapu/refs/heads/main/assets/MoveBlock.png">


<img src="https://raw.githubusercontent.com/bextdev/Rapu/refs/heads/main/assets/CreateBlock.png">


<img src="https://raw.githubusercontent.com/bextdev/Rapu/refs/heads/main/assets/RemoveBlock.png">


# How to Set Property/Enable Click Listener

To set property/enable click listener, You must type the component name you want to set property/enable click listener on

The Correct Way (✅):

<img src="https://raw.githubusercontent.com/bextdev/Rapu/refs/heads/main/assets/correctWay.png">

The Wrong Way (❌):

<img src="https://raw.githubusercontent.com/bextdev/Rapu/refs/heads/main/assets/wrongway.png">

# How to copy a component using Rapu:

Copying a component in Rapu is very simple! (Image here using V1 of extension)

![](https://raw.githubusercontent.com/bextdev/Rapu/refs/heads/main/assets/howtouserapu.png)

Just drag `Button1.Click()` then drag `Rapu1.Copy` then drag `VerticalArrangement1` to it also drag `id number (variable)` to id, Then Rapu will do the rest (copy the components) for you :)

# Download Link

[Download Rapu.aix](https://github.com/bextdev/Rapu/raw/refs/heads/main/aix/ph.bxtdev.Rapu.aix)

# Credits
Kumaraswamy - Creator of Itoo

YusufCihan - Creator of DynamicComponents
