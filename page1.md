**Work in progress!**

## Creating the scenario
First, click *Scenario* and *New Java Scenario...*. Then, choose where you want to create the scenario. Greenfoot will create a new folder for the scenario.

	IMAGE file browser

At this point, the right side of the window will display the following diagram:

	IMAGE class diagram

This is the scenario's class diagram. **World** and **Actor** are part of Greenfoot. We can see the utilities they provide by double-clicking or by right-clicking and going to *Open Documentation*. **MyWorld** is an auto-generated sample that we can edit. For now, it only creates a 600 pixels wide by 400 pixels tall world with a white background.

## The Ball
Let's create our first actor class, the Ball. Right-click *Actor* and click *New subclass...*.

	IMAGE new subclass

Don't forget to choose an appropriate image.

```java
public class Ball extends Actor
{
	private int speed = 4;

	public void act()
	{
		move(speed);
	}
}
```
The code above defines a Ball that moves 4 tiles per frame. The code within the act() method is called every frame on every Actor within the world.
move(n) is an Actor method that makes the actor move n tiles in its current facing direction.

You'll notice when the ball hits the wall, it won't bounce or turn at all, it'll stay there. Our first challenge is to make a ball that can bounce around the screen. For that, we need to:
0. Determine the ball's position and radius
0. Determine if it is touching any of the edges of the screen
0. Make it bounce in the correct direction, based on which edge it hit

### How to determine an Actor's position?

	IMAGE how screen coordinates work (simple X, Y axes)

You can use getX() and getY() to retrieve an Actor's vertical and horizontal coordinates respectively. The X coordinate of the left edge fo the screen is 0, and the X of the right edge is width - 1. Similarly, the Y coordinate of the top edge is 0 and the Y of the bottom edge is height - 1.

	IMAGE example of screen coordinates

| Coordinate | Value | Situation |
| --- | --- |:---:|
| X | 0 | Touching left edge |
| Y | 0 | Touching top edge |
| X | width - 1 | Touching right edge |
| Y | height - 1 | Touching bottom edge |

We can use `if(condition) { ... }` to execute some code only when the condition is satisfied. For instance,
```java
if(x == 3)
{
	move(1);
}
```
Will make the actor move if x equals 3. To compare two values, we can use the following operators:

| Operator | Meaning |
| --- | ---:|
| `a == b` | a equals b |
| `a != b` | a is not equal to b |
| `a < b` | a is less than b |
| `a > b` | a is greater than b |
| `a <= b` | a is less than or equal to b |
| `a >= b` | 6 is greater than or equal to b|

To make the actor bounce when its center touches the left or right edges, we can do:

```java
public void act()
{
	if(getX() == 0)
	{
		setRotation(180 - getRotation());
	}

	if(getX() == getWorld().getWidth() - 1)
	{
		setRotation(180 - getRotation());
	}
	
	move(speed);
}
```

	IMAGE explain why 180 - angle

```java
public class Ball extends Actor
{
	private int speed = 4;

	public Ball(int angle)
	{
		setRotation(angle);
	}
	// ...
```

```java
class Pong extends World
{
	public Pong()
	{
		// ...
```
*expand the code below into steps*
```java
public Pong()
{
	super(1000, 600, 1);
	addObject(new Ball(45), 500, 300, 1);
	GreenfootImage bg = getBackground();
	bg.setColor(Color.darkGray);
	bg.fill();
}
```



```java
public class Ball extends Actor
{
	private int radius = 11;
	private int speed  = 4;
	// ...
```

```java
if(getY() - radius <= 0)
	setRotation(-angle);
if(getY() + radius >= getWorld().getHeight() - 1)
	setRotation(-angle);
```

```java
if(getX() - radius <= 0)
	setRotation(180 - angle);
if(getX() + radius >= getWorld().getWidth() - 1)
	setRotation(180 - angle);
```


## The Paddle
```java
class Paddle extends Actor
{
	private int width  = 24;
	private int height = 104;
	private int speed  = 5;

	public void act()
	{
		// How do we check the pressed keys?
	}
}
```
