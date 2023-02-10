# Tutorial: The Interactive Interface

You can run the interactive interface with `run_pooltool`, which produces the following window:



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

[Image: image.png][Image: image.png]
* `room` - Whether to render the room

[Image: image.png][Image: image.png]
* `table` - Whether to render the table model. If set to `0`, the table model will be replaced with a boring planar surface.

[Image: image.png][Image: image.png]
* `shader` - Makes everything beautiful (look at the balls):

[Image: image.png][Image: image.png]
* `lights` - Whether to render lights. Without this, everything is equally bright with a very cartoony vibe.

[Image: image.png][Image: image.png]
* `shadows` - This is a rather inconsequential parameter. It controls whether the room’s objects can cast shadows, but doesn’t control cushion and ball shadows. Keep it at `0` or your frame rate may suffer.

[Image: image.png][Image: image.png]
* `physical_based_rendering` - This is more expensive than it’s worth, but it does give a nice touch of realism (compare the glare off the floor). Keep this to `0`.

[Image: image.png][Image: image.png]If you’re noticing your FPS (in the top right corner) is significantly less than the target FPS (default 60), your graphics are probably too high. I can reliably run at 60 FPS using the config file I pasted above.

## Define a custom table

Maybe you want to create a custom table. For example, let’s make a square table.

1. Select [*New Game*] → [*New table*].
2. Change [*Type*] to *billiard*. This means the table will have no pockets (and therefore all pocket-related parameters do nothing).
3. Change [*length*] and [*width*] to 1 (units are meters).
4. [*Name]* the table “square”. Press enter to confirm the selection.
5. Click [*Save*].

You can now go back to the prior menu (click the arrow in the top left), select the table named “square” and then click [*Play now*]. You should have a square table:
[Image: image.png]
This table doesn’t have a corresponding 3D model, so it renders as a simple plane. The only table with a model is called *7_foot* (it is a nearly perfect replica of my own table 😄).

If you open up `./pooltool/config/tables` you can see the new table you’ve created.


## **Conclusion**

Thanks [Evan Kiefl](https://quip.com/eGNAEAj1Qux)! Was able to run the game, played a few games, missed many balls and honestly quite sucked :) but that got me starting quite nicely :)

Awesome [ido david](https://quip.com/WKcAEA2iqX7). You are now almost certainly the second best pooltool user. Next lesson will be more technical and will discuss the codebase. By the way, the physics does not include cut- or spin-induced throw (both are effects of ball-ball friction) which you consciously or subconsciously account for when playing real pool. What I’m saying is, if you play too much of this, it might throw you off your real pool game!

[Evan Kiefl](https://quip.com/eGNAEAj1Qux) Proud to be the second best pooltool user :) I did a first going-over-the-code session yesterday, didn’t fully understand the code flow yet. I think though that I can hack a setup of a table with a few balls on it to start trying to calculate shotmaking angles and speeds. Going to give it a go on the weekend, so I’m ready for a technical lesson :)

[ido david](https://quip.com/WKcAEA2iqX7) Ok nice. Yeah I’ll try and have something for you by the weekend.
