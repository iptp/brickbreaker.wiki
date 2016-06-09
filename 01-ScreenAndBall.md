# The Screen and the Ball
## Creating your first project
First, click *Scenario* and then *New Java Scenario...*
	IMG scenario/new java scenario...
Then, choose the folder where you want to create the scenario. Greenfoot will create a new folder for your scenario.
	IMG file browser
At this point, the right side of the window will display the following:
	IMG class diagram
The **World** and **Actor** classes are part of the Greenfoot framework. They provide utilities for creating game screens and adding objects to them.
Greenfoot also created a sample world classes for us, called **MyWorld**. Right-click it and click *Open editor*
	IMG sample MyWorld
The two numbers indicated by ~~indicator~~ determine the width and height of the world, respecively. We are not going to use the third number for now.

## Creating the Ball
Right-click **Actor** and click **New subclass...**. In **New class name:** write Ball, and choose **ball.png** as the default image.
	IMG new subclass screen
Greenfoot will create some sample code for us again. This time, let's erase everything and start from scratch.
```java
import greenfoot.*;
```
This is needed to use Greenfoot's utilities such as World and Actor.
```java
class Ball extends Actor
{

}
```
This declares the Ball class as a kind of Actor. Everything we code for the ball will be within those two { } curly braces.
```java
class Ball extends Actor
{
	private int speed = 3;

	void act()
	{
		move(speed);
	}
}
```
