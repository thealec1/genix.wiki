# Basic Pygame Program

To start creating a UI with Genix you need to have a basic Pygame Program setup.

```python
import pygame as pg

pg.init()

clock = pg.time.Clock()

run = True
while run:
    for event in pg.event.get():
        if event.type == pg.QUIT:
            run = False

    clock.tick(60)

pg.quit()
```

# Creating a Genix Window

Genix provides support for its own window.  It has more features than a default Pygame Window such as fullscreen binding and maximizing the window.

* By default, `win` will be a resizable display that is the size of the display screen, and is maximized.  
* If you want the display to be a fixed size, then simply add those in as arguments when creating the window.  For example: `win = genix.UIWindow(800,600)`
* `win.screen` is the actual pygame window surface.  

```python
import pygame as pg
import genix

pg.init()

win = genix.UIWindow()

clock = pg.time.Clock()

run = True
while run:
    for event in pg.event.get():
        if event.type == pg.QUIT:
            run = False

    clock.tick(60)

    win.screen.fill((0, 150, 0))

    pg.display.update()

pg.quit()
```

# Creating an instance of UIMain

To do anything in Genix you need to create an instance of `UIMain`. This will handle all of the events and updates for each UI component.  

* `UIMain` Takes in a window instance.
* `genix_main.do_events(event)` Requires a pygame event for an argument, and handles user input for the UI components, as well as keeping track of things like the display changing size. 
* `genix_main.main()` Will draw the UI components to the screen.  It also handles more user input stuff like keeping track of mouse hovers and changing the location and size of the UI Components when the display changes size.

*Once this is done, try pressing `F11` (or `Fn+F11` on Mac) to toggle the window to fullscreen!*

```python
import pygame as pg
import genix

pg.init()

win = genix.UIWindow()
genix_main = genix.UIMain(win)

clock = pg.time.Clock()

run = True
while run:
    for event in pg.event.get():
        if event.type == pg.QUIT:
            run = False

        genix_main.do_events(event)

    clock.tick(60)

    win.screen.fill((0, 150, 0))

    genix_main.main()

    pg.display.update()

pg.quit()
```

# Creating a Basic UI Component

Now that you have the window and genix_main setup, you can create your first UI component.  This will be a simple square that is constrained to the center of the screen.  
Four constraints are added to this component: `RelativeWidth` `HeightRatio` `CenterX` and `CenterY`

* `box = genix.UIComponent()` A UI component is the most basic UI thing that can be created.  The more advanced UI components derive from this simple component.
* `box.add_constraint(genix.RelativeWidth(0.1))` This adds the RelativeWidth constraint to the box.  This will make the box's width 10% of the display size.  
* `box.add_constraint(genix.HeightRatio())` This will make the height of the component equal to its width.
* `box.add_constraint(genix.CenterX())` This will center the component along the X
* `box.add_constraint(genix.CenterY())` This will center the component along the Y

```python
import pygame as pg
import genix

pg.init()

win = genix.UIWindow()
genix_main = genix.UIMain(win)

clock = pg.time.Clock()

box = genix.UIComponent()
box.add_constraint(genix.RelativeWidth(0.1))
box.add_constraint(genix.HeightRatio())
box.add_constraint(genix.CenterX())
box.add_constraint(genix.CenterY())

run = True
while run:
    for event in pg.event.get():
        if event.type == pg.QUIT:
            run = False

        genix_main.do_events(event)

    clock.tick(60)

    win.screen.fill((0, 150, 0))

    genix_main.main()

    pg.display.update()

pg.quit()
```