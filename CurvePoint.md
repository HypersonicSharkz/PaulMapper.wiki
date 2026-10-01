# Curve Point
When generating a poodle from a selection, each note will be converted into a CurvePoint. These points dictate the shape of the poodle. More points can be added between the first and last by pressing the *Add Anchor Point* button ***(H by default)***.

When clicking one of these point, a secondary menu will open containing details about the Curve Point.

![alt text](image-13.png)

| Variable  | Description | Example |
| -- | -- | -- |
| X,Y Position | Position of the Curve Point |
| Color | The color of the poodle at the selected Curve Point. Lerps between each color point. | <img src="image-14.png" width=800/> |
| Width, Height, Lenght | The X,Y, and Z scale of the poodle at the Curve Point. Like Color, will Lerp between the values over the time of the poodle. **Only works for Walls.** | <img src="image-15.png" width=600/> |
| Cut Direction | Only works for Notes and when *Use Note Rotations* ---- is turned on in the Paul Mapper Menu. Sets the cut direction of the note at the selected Curve Point. | |
| Dot Point | Makes the Curve Point act as a Transition Point. More info ---- | <img src="image-16.png" width=600/> |
| Dot Length | How "many" dot notes will used for the transition. More info ---- | |
| Rotation | Only visible when selecting Walls. Like with size, the poodle will Lerp between the rotation of each Curve Point. Use the *Rotate* Buttons ***(Alt+Arrow-Keys by default)*** to change the roation of the selected Curve Point. | <img src="image-17.png" width=600/> |