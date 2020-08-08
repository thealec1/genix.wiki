# Constraints and Layout Usage

**Constraints**: determine the location and scale of UI components.  They are updated automatically whenever the display changes size.  They can also be updated manually with: `genix_main.ui_element.update("constrain")`.


**Layout**: Only UI Containers can have a layout.  The layout determines the style the UI components are drawn in.  It is updated _after_ the UI Constraints are updated.  `UIGrid` is currently the only UI Container that uses layouts. 


# Docs

### Scale Constraints:
The following are constraints that change a component's width/height.
#
```
RelativeWidth(width_percent)
```
Constrains the width of the component to be a certain percent of its parent's width. 
#
```
RelativeHeight(height_percent)
```
Constrains the height of the component to be a certain percent of its parent's height.
#
```
WidthRatio()
```
Constrains the width of the component to be equal to its height.
#
```
HeightRatio()
```
Constrains the height of the component to be equal to its width.
#

### Location Constraints:
The following are constraints that change a component's x/y.
#
```
CenterX()
```
Center the component along the X-axis to its parent.
#
```
CenterY()
```
Center the component along the Y-axis to its parent.
#
```
Horizontal(width_percent)
```
Constrains the X value of this component over by a certain percentage of its parent's width.
#
```
Vertical(height_percent)
```
Constrains the Y value of this component down by a certain percentage of its parent's height.

