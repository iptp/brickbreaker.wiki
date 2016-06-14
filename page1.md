**Work in progress!**

## Creating your first project
First, click *Scenario* and *New Java Scenario...*. Then, choose where you want to create the scenario. Greenfoot will create a new folder for the scenario.

    IMAGE file browser

At this point, the right side of the window will display the following diagram:

    IMAGE class diagram
**World** and **Actor** are part of Greenfoot. We can see the utilities they provide by double-clicking or by right-click -> *Open Documentation*.
**MyWorld** is an auto-generated example that we can edit.

## Changing the world
Double-click **MyWorld** to open the code editor.

    IMAGE MyWorld

**TODO** describe how to change dimensions and class name here

## Creating the Ball
Right-click **Actor** and click **New subclass...**. In **New class name** type Ball, and choose **ball.png** as the default image.

    IMAGE new subclass screen

Greenfoot will create some sample code for us again. This time, let's erase everything and start from scratch.
```java
import greenfoot.*;
```
This statement gives us access to Greenfoot's utilities, such as World and Actor.
```java
class Ball extends Actor
{
    void act()
    {
        move(3);
    }
}
```
Here we declare **Ball** as a kind of **Actor**
