# User Interface Documentation

There are many moving parts to the user interface, and Zach the younger will not always be available to fix UI bugs.

## Up-to-date UI Snapshots

### Start Menu
<img alt="start menu UI v1.0" src="https://github.com/user-attachments/assets/112c19c2-8d1c-48f2-aa23-8a9951e441e1" />


## Concept UI

Here's a collection of the concept art thus far!

### Initial Start Menu
<img alt="initial image for the start menu" src="https://github.com/user-attachments/assets/b9c91488-1ceb-4d5b-9c1a-e3e6f70f61e8" />

### HUD

### Pause / Options

### Individual Assets

#### Buttons
<img alt="buttons" src="https://github.com/user-attachments/assets/1b653e61-2e54-4ec0-a94e-ae73a0eda4d4" />



## Buttons
So, the buttons in Project Ripcord are comprised of many nodes. However, you can always find your base component at res://components/ui/game_button.tscn

### Quick notes about the Button
In Project Ripcord, since a lot of our animations needed to be separate, the button's text actually never renders. The text on a base button is transparent and will stay transparent, since regular Labels as children are more helpful for our animations.

### How does the animation work?
The wobble animation is from two Polygon2D nodes that render underneath a Label. There is a shader material applied to both Polygons that mildly distorts the VERTEX positions. The inner background actually has a less drastic shader applied to it, so that the inner color never bleeds past the background. The Label underneath has an even less drastic shader applied to it.

### How do I make a new Button?
First make sure editable children is on for the buttons. Second, move the background vertices to the shape you want. Then, for the inner background, try to match those vertices for the background, but move them inward. Lastly, update the text in the Label to the text you want.

Signals should remain intact.


 
