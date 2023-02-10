# The Interactive Interface

You can run the interactive interface with `run_pooltool`, which produces the following window:

<img width="970" alt="image" src="https://user-images.githubusercontent.com/8688665/218008634-c335bc66-17d7-4d52-a616-76b0028d81ed.png">


## Start a game

Select [*New Game*] → [*Play now*]. Or, you can just press *n* on your keyboard.

## Controls

The first thing you should do is press *h* to toggle some brief instructions. They are pretty bare, but hopefully they can get you started. Make sure you can:

1. **Rotate the camera**. **** Just move the mouse. The camera will rotate around the cue ball.
2. **Zoom the camera**. If you *click-and-drag* the mouse up and down, the camera zooms in and out.
3. **Pan the camera**. Normally the camera is focused on the cue ball. But whenever you **hold** *v*, you enter *view* mode. In view mode, mouse movement changes the point that the camera is focused on. This point is marked with a small red dot. To return focus to the cue ball, press *a*, which puts you back to *aim* mode.
4. **Apply english**. In aim mode, **hold** *e* to apply english. Your mouse movements will change the point at which you contact the cue ball.
5. **Take a shot**. In aim mode, whenever you **hold** *s*, you enter *stroke* mode. In stroke mode, your mouse movements control the cue stick. Pull the cue back by moving the mouse down. Then smoothly move your mouse forward until the cue hits the cue ball. Make sure you follow through.
6. **Watch a shot**. Your shot will play in loop. This is called *shot mode*. While the shot plays, you can move the camera around with the controls I already mentioned. To pause the shot, press *space*. To resume, press *space* again. To slow the shot down, press *down arrow*. To speed the shot up, press *up arrow*.
7. **Undo a shot**. If you’re in shot mode and would like to take the shot again, press *z* (think: undo). You will be brought back to aim mode.
8. **Advance to next shot**. If you’re in shot mode and would like to advance to the next shot, press *a*, to bring you to aim mode.
9. **Grab a ball**. In aim mode, you can **hold** *g* to enter *grab mode*. In grab mode, you can select any ball to move by moving your mouse. The highlighted ball will float up and down in the air. To select the ball, click once. Now, moving the mouse will move the ball. To confirm the movement, click again, then release *g.*
10. **Exit**. Press *escape* to be brought back to the menu.

Make sure you play a game or two to get comfortable with the controls. We will use this interface more than you think.

## Graphics

You can change the graphics by opening up `./pooltool/config/settings`, which looks like this:

```
[graphics]
room = 1
floor = 1
table = 1
lights = 1
shadows = 1
shader = 1
physical_based_rendering = 0
debug = 0
angular_vectors = 0
fps = 60
fps_inactive = 5

[gameplay]
cue_collision = 1
```

* `floor` - Whether to render the room’s floor

<img width="876" alt="image" src="https://user-images.githubusercontent.com/8688665/218008722-74e21c4d-a2f3-4b8e-bc83-a54f3eb531a4.png">

<img width="876" alt="image" src="https://user-images.githubusercontent.com/8688665/218008770-6da0eac4-d54e-40ee-b8c4-54690a70aff2.png">

* `room` - Whether to render the room

<img width="876" alt="image" src="https://user-images.githubusercontent.com/8688665/218008824-6195dd0a-d8c8-41a8-be01-9e376170603c.png">

<img width="876" alt="image" src="https://user-images.githubusercontent.com/8688665/218008865-fd40d4df-afb2-4b05-9e93-9753de6699c3.png">


* `table` - Whether to render the table model. If set to `0`, the table model will be replaced with a boring planar surface.

<img width="876" alt="image" src="https://user-images.githubusercontent.com/8688665/218008924-615a33e5-4da3-4756-8f01-4202931c9c3d.png">

<img width="876" alt="image" src="https://user-images.githubusercontent.com/8688665/218008956-6f60e1f6-ad8b-4e61-a19a-251f3d1cb6dc.png">

* `shader` - Makes everything beautiful (look at the balls):

<img width="876" alt="image" src="https://user-images.githubusercontent.com/8688665/218009015-88d7e682-6a4e-41e3-88d1-1e1683345f78.png">

<img width="876" alt="image" src="https://user-images.githubusercontent.com/8688665/218009049-49400d98-0efc-4d04-81b7-6e2d1afcd117.png">

* `lights` - Whether to render lights. Without this, everything is equally bright with a very cartoony vibe.

<img width="876" alt="image" src="https://user-images.githubusercontent.com/8688665/218009121-4b778288-bc18-490f-88c9-a8e30884e2e0.png">


<img width="876" alt="image" src="https://user-images.githubusercontent.com/8688665/218009145-17bf9eb0-3cbf-4e5e-ba0a-7e5475bb40f3.png">

* `shadows` - This is a rather inconsequential parameter. It controls whether the room’s objects can cast shadows, but doesn’t control cushion and ball shadows. Keep it at `0` or your frame rate may suffer.

<img width="876" alt="image" src="https://user-images.githubusercontent.com/8688665/218009181-70571815-b604-4a6f-a8e6-474ec6cfe2d0.png">

<img width="876" alt="image" src="https://user-images.githubusercontent.com/8688665/218009199-1859ce68-deec-40f9-9f93-bf7d666191bc.png">

* `physical_based_rendering` - This is more expensive than it’s worth, but it does give a nice touch of realism (compare the glare off the floor). Keep this to `0`.

<img width="876" alt="image" src="https://user-images.githubusercontent.com/8688665/218009262-0dbcd950-ea00-4cb1-b0e2-6bc0b2a43250.png">

<img width="876" alt="image" src="https://user-images.githubusercontent.com/8688665/218009285-6604e839-0b56-408e-847c-0c2a5a3d1251.png">

If you’re noticing your FPS (in the top right corner) is significantly less than the target FPS (default 60), your graphics are probably too high. I can reliably run at 60 FPS using the config file I pasted above.

## Define a custom table

Maybe you want to create a custom table. For example, let’s make a square table.

1. Select [*New Game*] → [*New table*].
2. Change [*Type*] to *billiard*. This means the table will have no pockets (and therefore all pocket-related parameters do nothing).
3. Change [*length*] and [*width*] to 1 (units are meters).
4. [*Name]* the table “square”. Press enter to confirm the selection.
5. Click [*Save*].

You can now go back to the prior menu (click the arrow in the top left), select the table named “square” and then click [*Play now*]. You should have a square table:


<img width="1156" alt="image" src="https://user-images.githubusercontent.com/8688665/218009395-f43c70cd-041f-47fd-9b67-f36141b2c3a7.png">

This table doesn’t have a corresponding 3D model, so it renders as a simple plane. The only table with a model is called *7_foot* (it is a nearly perfect replica of my own table 😄).

If you open up `./pooltool/config/tables` you can see the new table you’ve created.