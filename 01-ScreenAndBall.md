**This is work in progress!**
## Topics
* Creating a new project
* Changing the world
  * Width and height
  * Background image
  * Name
* Ball class
  * Moving foward
  * Bouncing around the screen
  * ~~Prevent image from rotating~~ (unnecessary, complex)

## Creating your first project
First, click *Scenario* and then *New Java Scenario...*<br>
    IMG scenario/new java scenario...

Then, choose the folder where you want to create the scenario. Greenfoot will create a new folder for your scenario.<br>
    IMG file browser
At this point, the right side of the window will display the following:<br>
    IMG class diagram



## Creating the Ball
Right-click **Actor** and click **New subclass...**. In **New class name:** write Ball, and choose **ball.png** as the default image.<br>
    IMG new subclass screen
Greenfoot will create some sample code for us again. This time, let's erase everything and start from scratch.
```java
import greenfoot.*;
```
This statement gives us access to Greenfoot's utilities, such as World and Actor.
```java
class Ball extends Actor
{

}
```

```java
class Ball extends Actor
{
    void act()
    {
        move(3);
    }
}
```
