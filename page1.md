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

`public MyWorld()` is a procedure that creates a MyWorld object. The numbers inside `super(600, 400, 1);` define the dimensions of the world. For instance, `super(1000, 600, 1)` will create a 1000 tiles wide by 600 tiles tall world. The third value is the width and height in pixels of a single tile.

Now, let's give our world class a better name. Replace these two instances of *MyWorld* with *Pong*:
```java
public class Pong extends World
{
	public Pong()
	{
```

## The Ball
Let's create our first actor class, the Ball. Right-click *Actor* and click *New subclass...*.

	IMAGE new subclass

Don't forget to choose an appropriate image.

```java
public class Ball extends World
{
	private int speed = 4;

	public Ball(int angle)
	{
		setRotation(angle);
	}
}
```
```java
public void act()
{
	int angle = getRotation();
	if(getX() <= 0)
		setRotation(-angle);
	if(getX() >= getWorld().getWidth() - 1)
		setRotation(-angle);
	
	move(speed);
}
```
```java
private int radius = 11;
private int speed = 4;
```
```java
if(getX() - radius <= 0)
	setRotation(-angle);
if(getX() + radius >= getWorld().getWidth() - 1)
	setRotation(-angle);
```
