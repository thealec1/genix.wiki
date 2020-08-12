# UI Container Usage

A UI container is a component that can hold child components.  An example might be an inventory with slots or a main menu with buttons.  UI containers can also contain sub-containers.

# Docs

```
add_x(transform_value=0)
```
Overrides the UI Component add_x by changing the x value of itself and all of its children.  All of the child components will move along relative to their parent.  
#
```
add_y(transform_value=0)
```
Overrides the UI Component add_y by changing the y value of itself and all of its children.  All of the child components will move along relative to their parent. 
#
```
self.components = []
```
The list which stores all of the UI components.  
#
```
add_component(component)
```
This is called in `set_parent()` and will add a child component to this container.  However, it is not recommended to add components this way because this can result in improper layouts.  Use `your_component.set_parent(your_container)` instead.
#
_UIGrid Documentation_ covers a built-in UI Container that has functionality for displaying components in a grid layout.