# UI Component Usage

This is the most simple UI element that can be rendered.  Every component and container is derived from UIComponent.  It handles user input, updates constraints and updates layouts.

# Docs


```
set_colour(colour_value)
```

Sets the colour of the genix component.  Takes an RGB value or a genix colour. 
#
```
set_image(surface)
```
Sets the component to render a pygame surface instead of a rect.  Call this with no arguments to clear any image the component might have.  This will stop rendering its rect as well.
# 
```
set_alpha(alpha_value)
```
Sets the alpha channel of a UI Component, between 0 and 255, 0 being fully transparent.  If this is a UI Container, it will only modify the container itself, not any of its children.
#
```
set_move(can_move)
```
Takes a bool that determines whether this component can be clicked and dragged around.
#
```
set_parent(parent)
```
Sets the parent of the component.  The parent determines the constraints and location of the component.  By default UI components will appear on the top left corner of their parent. 
#
```
set_visible(visibility)
```	
Takes a bool that determines whether this component should get rendered or not.
#
```
set_tooltip(surface)
```
Has not been implemented yet!
#
```
add_constraint(constraint)
```
Adds a constraint to this component.  See _Constraints Documentation_ for further information.


