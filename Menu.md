# Menu Settings

Open the Menu by pressing the *Paul Mapper Menu* button ***(F10 by default)***. Or in the TAB menu.

<table>
<tr>
<td width="50%" valign="top">

<img src=PaulMapperSettings.png width="500" />

</td>
<td width="50%" valign="top">

## General Settings
<details>
<summary>

### 1 - Selection Information
</summary>

**Lenght** - Shows the time between first and last note in selection.

**Swing Speed** - Average swing speed calculated as sum of distances over the length of the selection.

- Can be used to keep a consistent swing speed across poodles.

Both will change color from green to red based on what generally works well, but this is intended only as a guideline.

</details>

<details>
<summary>

### 2 - Precision

</summary>

Changes the distance between each note of the generated poodle.

**NPS** - Density of the poodle in Notes Per Second

</details>

<details>
<summary>

### 3 - End Precision
</summary>

If the checkbox is ticked, the poodle's density will change linearly from the initial value to this value over the length of the poodle.

Example with Start Precison 16 and End Precision 8 |
:-------------------------:|
<img src="image-2.png" width="400">

</details>

<details>
<summary>

### 4 - Note Rotation
</summary>

If unticked, all notes in the poodle will keep the rotation of the first note, instead of dynamically rotating to point towards the next note.

Without Rotation             |  With Rotation
:-------------------------:|:-------------------------:
<img src="image.png" width="200">  |  <img src="image-1.png" width="200">

</details>

## Note Settings

<details>
<summary>

### 5 - Vibro
</summary>

If ticked, will make every note alternate between up and down. Best used with "**Rotate**" turned off.

Example |
:-------------------------:|
<img src="image-3.png" width="400">

</details>

<details>
<summary>

### 6 - Use Note Rotations
</summary>

Will linearly interpret between the rotation of the curve points instead of dynamically rotating to point towards the next note. **Will only work with Rotate on**

The curve point rotations can be modified while editing, see ----

Selected Notes             |  The Generated Poodle
:-------------------------:|:-------------------------:
<img src="image-4.png" width="200"> | <img src="image-5.png" width="200">

</details>

<details>
<summary>

### 7 - Scale Notes
</summary>



</details>

<details>
<summary>

### 8 - Create Arc
</summary>

Creates an arc between two or more selected notes. This, unlike the default CM arc button, works for precision rotated notes as well, such as end of poodles.

Holding down shift will make the arc straight between the selected notes. Useful for adding arcs between all notes of a poodle. 

> [!NOTE]
> Arcs remove post and pre-swing scoring for notes.

</details>

<details>
<summary>

### 9 - World Rotation
</summary>

When using 90° or 360° mapping, the notes "actual" position depends on the world rotation as well. Having this ticked will try to adjust the dynamically calculated note rotation to accomondate the world rotatation changes during the poodle.

Only used for 90° or 360° mapping.

</details>

## Tansition Settings

<details>
<summary>

### 10 - Transistion Time
</summary>

When creating a poodle using one or more dot notes, some notes before and after each dot note will be turned into dot notes, giving the player time to change swing direction without bad-cutting. 

The transition time is how "many" dot notes will used for the transition.

A curve point can always be turned into a dot point, and transition time change per point, see ----.


Selected Note           |  Generated Poodle
:-------------------------:|:-------------------------:
<img src="image-7.png" width="200"> | <img src="image-6.png" width="200">

</details>

<details>
<summary>

### 11 - Transition Rotation
</summary>

Whether to rotate the dot notes during the transition, or force them to all be the same. Rarely used, but can help the player identify when they can begin changing swing direction.

Without Rotation          |  With Rotation
:-------------------------:|:-------------------------:
<img src="image-8.png" width="200"> | <img src="image-6.png" width="200">

</details>

<details>
<summary>

### 12 - Transition Arcs
</summary>

Whether to add arcs from start of transition till end of poodle. Arcs disable post and pre-swing scoring, making the change in swing direction less impactful on fullswinging.

</details>

## Wall Settings

<details>
<summary>

### 13 - Fake Walls
</summary>

Will give all wall poodles have the noodle extensions "fake" custom data. Walls marked as fake do not damage the player.

</details>

<details>
<summary>

### 14 - Rotation Precision
</summary>

The degrees to rotate (a) selected wall(s) or wall curve point when using the Rotate keybinds, ***default: alt+arrow-keys***.

</details>

<details>
<summary>

### 15 - Quick Menu
</summary>

If ticked, another menu will open when selecting exactly two notes or walls. 

> [!WARNING]
> This should usally be avoided for notes, but perfectly fine for some wall art.

Contains a few different "presets" for generating a poodle between the notes.
If rotate is set to false, both notes must have the same cut direction.

![alt text](image-9.png)

To get an idea of how these curves behave take look at: https://easings.net/



</details>


</td>
