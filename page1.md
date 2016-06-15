**Work in progress!**

## Creating the scenario
First, click *Scenario* and *New Java Scenario...*. Then, choose where you want to create the scenario. Greenfoot will create a new folder for the scenario.

    IMAGE file browser

At this point, the right side of the window will display the following diagram:

    IMAGE class diagram
This is the scenario's class diagram. **World** and **Actor** are part of Greenfoot. We can see the utilities they provide by double-clicking or by right-clicking and going to *Open Documentation*. **MyWorld** is an auto-generated sample that we can edit. For now, it only creates a 600 pixels wide by 400 pixels tall world with no background image.

*NOTE copy images to scenario's image folder*

## Modifying the sample world
Double-click **MyWorld** to open the code editor.

    IMAGE MyWorld

`public MyWorld()` is a procedure that creates a MyWorld object. The numbers inside `super(600, 400, 1);` define the dimensions of the world. For instance, `super(900, 600, 1)` will create a 900 tiles wide by 600 tiles tall world. The third value is the width and height in pixels of a single tile.

To change the background image, we can use `setBackgroundImage`:
```java
public MyWorld()
{
	super(900, 600);
	setBackgroundImage("background.png");
}
```
You can replace *background.png* for any other file inside the scenario's *images* folder. We can also change the default background image by going to the main window, right-clicking *MyWorld* and then going to *Set Image...*. The *Scenario images* panel lists the images that are inside the *images* folder. The other panels lists the sample images that come with Greenfoot.

Now, let's rename the world class to fit our game more. Replace these two instances of *MyWorld* with *BrickBreaker*:
```java
public class BrickBreaker extends World
{
	public BrickBreaker()
	{
```

*NOTE explain comments?*

## The Paddle
Let's create our first actor. Right-click *Actor* and click *New subclass...*. Type Paddle in the *New class name* field, and choose paddle.png image.

We can add a paddle to our world by right-clicking *Paddle* in the class diagram, choosing *new Paddle()* and clicking somewhere on the world. However, even if we press *Run*, the paddle won't move at all. 
