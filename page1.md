**Work in progress!**
jv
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
```java
public void act()
{
	int angle = getRotation();
	if(getY() <= 0)
		setRotation(-angle);
	if(getY() >= getWorld().getHeight() - 1)
		setRotation(-angle);
	
	move(speed);
}
```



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
