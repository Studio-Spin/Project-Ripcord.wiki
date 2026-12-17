# UI Style Guide - Project Ripcord

## Color Palettes

Full color palette can be found on [coolors.co](https://coolors.co/fffdea-353a3b-e6a161-52d86b-56c7d8-e289da-000105-ff4141-98000d-2f0004)
<img alt="range-color-palette" src="https://github.com/user-attachments/assets/8317e1ab-0e42-4069-b8dd-53f9aba9a6b9" />
### Main Color Palette
<img alt="main color palette" src="https://github.com/user-attachments/assets/4d562579-08e4-488b-9cbd-01ece3676bf1" />

We want to make this palette as contrast heavy as we can to match the vibe of the game (low-poly and action-packed).

### Primary Color
Ivory (#FFFDEA) will be our text/foreground. 

#### Full Range
Use gunmetal if text needs to react to user input in any way. 

<img alt="full range of primary color" src="https://github.com/user-attachments/assets/fba4a470-c313-4978-b566-8f3e48f4de4e" />


### Secondary Color
Strawberry Red (#FF4141) will be our accent color for important elements.

Links to all reds can be found here: [coolors.co](https://coolors.co/fffdea-000105-ff4141-ec171e-98000d-2f0004)
#### Full Range
<img alt="full range of secondary color" src="https://github.com/user-attachments/assets/21a4d6e6-3444-4214-abd5-42ffb8362dd3" />

### Background Color
Black will be our background/outlines. We are to only use the black provided.

### Secondary Color Palette
If we need alternative colors for any item, we should pick from the following colors.

<img alt="secondary color palette" src="https://github.com/user-attachments/assets/d9d52141-d019-4115-aaff-c5793f260dbc" />

Red will exist as our enemy indicator.

Green, orange, and red should be used for health indication.

Blue and Violet can be used for alternative bits of information or for more in-world information like waypoints/interaction markers/rail-slide markers.

## Typography
<img alt="example image pairing" src="https://github.com/user-attachments/assets/0742dabb-178e-40fd-ada5-117a3228b6ed" />


### Headers / Buttons / Important Information
Right now, we are in an in-between state for typography. Currently in the project we have [Galindo Regular](https://fonts.google.com/specimen/Galindo?preview.script=Latn) as our font of choice. However, we want the typography to resemble more of a style of graffiti tagging with more jagged letters. In the meantime, we will use Galindo.
<img alt="example of Galindo Regular" src="https://github.com/user-attachments/assets/d6d03d58-8351-45ff-915b-08a7749ea32e" />

Currently, all text is size 60 for Galindo Regular

### Body text (still undecided)
For body text, the move might be to use [BBH Hegarty](https://fonts.google.com/specimen/BBH+Hegarty?preview.script=Latn) since it pairs well in terms of face but is overall cleaner than Galindo Regular.
<img alt="example of BBH Hegarty" src="https://github.com/user-attachments/assets/fc8e8f64-2067-4468-b794-65b0c82e287b" />

An ideal font size would be size 22 for BBH Hegarty.

## Decoration

### Animation
Every piece of decoration should be moving in some capacity or react to the player's input. 
<img alt="animation for player input" src="https://github.com/user-attachments/assets/8dc0e968-008c-488a-8796-ad026533681b" />
*note: the colors are not correct to the palette. This was for the test build for the animation.*

### Jagged Shapes

Jagged Lines should be used to convey importance in the information. For instance, button backgrounds will be jagged to convey that they are clickable. Speech bubbles will also be jagged to draw the user towards the section of the screen (if we have those).

#### Regarding Animation
Jagged Shapes should have a set framerate. A framerate can be imposed via shader if the animation is set up to update animations on a fixed FPS (like the buttons). Jagged Shapes should update at 4 FPS.

#### Example of Jagged Shapes
<img alt="example of jagged shapes" src="https://github.com/user-attachments/assets/0ffb5157-a70c-44d6-b523-cd442d1c08b5" />

### Smooth Curves

Smooth Curves should be used to convey a continuity in movement. Smooth curves are used mostly in the menus.

#### Example of Smooth Curves
<img alt="example of smooth curves" src="https://github.com/user-attachments/assets/f8dfe0ce-93d7-4f1e-be11-e8f6b63e5581" />

#### Regarding Animation (could change later)
Smooth curves should be continuously animated. A framerate should not be imposed on these animations as this would break fluidity of movement and make it feel choppy. 

## Example Components

### Button
<img alt="example of button" src="https://github.com/user-attachments/assets/aaf3328b-cd52-4be0-afaf-8ae2f3149e2e" />
