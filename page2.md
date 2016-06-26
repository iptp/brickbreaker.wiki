## Creating the Scenario
Click *Scenario*, then *New java Scenario...*, type 'pong' on the name field and choose the destination folder. Greenfoot will create a new folder there called pong.<br>

At the right side of the screen you can see the following diagram:<br>

[[images/class-diagram.png]]

This is the class diagram. Every class we create for this scenario, for instance, the Ball, Paddle and Pong (the world) classes, will be listed there.

## The Assets

We'll be using some public domain sprites and sound effects by [Kenney](http://kenney.nl/). The sprites can be downloaded from [here](http://kenney.nl/assets/puzzle-pack "Puzzle Pack") and the sound effects from [here](http://kenney.nl/assets/digital-audio "Digital Audio").

## The Ball class

Our first objective is creating a ball that can move foward and bounce on all four screen edges. Right-click *Actor* in the class diagram, then click *new subclass*. Name this class *Ball*. To choose the image, click the small gear on the bottom right, then *Create new image...* and choose an image from the assets, such as **ballBlue.png** or **ballGrey.png**. Now, double-click *Ball* in the class diagram to open up the editor.<br>

We'll start by creating a ball that moves foward a fixed speed:<br>

```java
import greenfoot.*;

public class Ball extends Actor
{
	private int speed = 4;

	public void act()
	{
		move(speed);
	}
}
```

An onscreen actor's **act()** method is called every frame. Within this method, we call the Actor's **move()** method with **speed** as its argument. This will make it move **speed** (4 in this case) pixels forward every frame. Now, press the *Compile* button on the top-left corner and go back to the main Greenfoot screen. Then,<br>
0. right-click *Ball* on the class diagram
0. click *new Ball()*
0. click somewhere on the world (the white rectangle)
0. click the *Run* button on the bottom-left corner

You'll notice that:
0. The ball will move left
0. It will stop moving once it hits an edge
