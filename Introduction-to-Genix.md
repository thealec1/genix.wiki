# Basic Pygame Program

To start creating a UI with Genix you need to have a basic Pygame Program setup:

```python
import pygame as pg

pg.init()

clock = pg.time.Clock

run = True
while run:
    for event in pygame.event.get():
        if event.type == pg.QUIT:
            run = False

    clock.tick(60)

    pg.display.update()

pg.quit()
```

# Creating a Genix Window

* Genix provides support for its own window.  It has more features than a default Pygame Window such as fullscreen binding and maximizing the window.
* By default, `win` will be a resizable display that is the size of the display screen, and is maximized.
* `win.screen` is the actual pygame window surface.  

```python
import pygame as pg
import genix

pg.init()

win = genix.UIWindow()

clock = pg.time.Clock

run = True
while run:
    for event in pygame.event.get():
        if event.type == pg.QUIT:
            run = False

    clock.tick(60)

    pg.display.update()

pg.quit()
```

# Creating an instance of UIMain

To do anything in Genix you need to create an instance of `UIMain`. This will handle all of the events and updates for each UI component.  

* `UIMain` Takes in a window instance.
* `genix_main.do_events(event)` Requires a pygame event for an argument, and handles user input on UI components, as well as keeping track of things like the display changing size. 
* `genix_main.update()` Will draw the UI components to the screen
```python
import pygame as pg
import genix

pg.init()

win = genix.UIWindow()

clock = pg.time.Clock

run = True
while run:
    for event in pygame.event.get():
        if event.type == pg.QUIT:
            run = False

    clock.tick(60)

    pg.display.update()

pg.quit()
```


