First of all, go to Edit -> Preferences, check `Display line numbers` and press Ok. This might be handy later. Then, in the Greenfoot main window, go to Scenario -> New Java Scenario, then choose where you want to create the project and name the directory hello-world.
The Greenfoot Framework uses worlds and actors to create games and simulations. When we made a new scenario, it already made for us an empty "kind" of world named MyWorld.

Let's take a look at it. Double-click MyWorld to open it on the editor. Now, please delete the bit after the semicolon in line 1, lines 3 to 8, 11 to 15 and 18. These have no use now, but will be explained later.  This leaves us with:
```java
import greenfoot.*;

public class MyWorld extends World
{
    public MyWorld()
    {    
        super(600, 400, 1); 
    }
}
```
The first line, `import greenfoot.*;`, gives us access to Greenfoot's programming features.

The rest of the code defines a "kind" (or "class") called MyWorld. Press Compile, then go to the main window. Greenfoot created a object of that kind for us. If you change the numbers in ``super(600, 400, 1);`, you can change the dimensions of our world, but let's keep it this way for now.



