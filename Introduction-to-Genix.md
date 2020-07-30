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

Genix provides support for its own window.  It has more features than a default Pygame Window such as fullscreen binding and maximizing the window.


# Creating an instance of UIMain

To do anything in Genix you need to create an instance of `UIMain`. This will handle all of the events and updates for each UI component.  

`genix_main.do_events(e)` will 



