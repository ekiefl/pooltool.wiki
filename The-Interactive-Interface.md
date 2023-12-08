You can run the interactive interface with `run_pooltool`, which produces the following window:

<img width="970" alt="image" src="https://user-images.githubusercontent.com/8688665/218008634-c335bc66-17d7-4d52-a616-76b0028d81ed.png">


## Start a game

Select [*New Game*] → [*Play now*]. Or, you can just press *n* on your keyboard.

## Controls

The first thing you should do is press *h* to toggle some brief instructions. They are pretty bare, but hopefully they can get you started. Make sure you can:

1. **Rotate the camera**. Just move the mouse. The camera will rotate around the cue ball.

![aim](https://github.com/ekiefl/pooltool/assets/8688665/a64b0826-b8af-4b26-b564-c26c44964e2e)

2. **Zoom the camera**. If you *click-and-drag* the mouse up and down, the camera zooms in and out.

![zoom](https://github.com/ekiefl/pooltool/assets/8688665/abbb4696-a627-44ab-b0e0-45484947f9f8)

3. **Pan the camera**. Normally the camera is focused on the cue ball. But whenever you **hold** *v*, you enter *view* mode. In view mode, mouse movement changes the point that the camera is focused on. This point is marked with a small red dot. To return focus to the cue ball, press *a*, which puts you back to *aim* mode.

![pan](https://github.com/ekiefl/pooltool/assets/8688665/24be54b0-1082-4289-a2a4-02e93eb4a0e8)

4. **Apply english**. In aim mode or view mode, **hold** *e* to apply english. Your mouse movements will change the point at which you contact the cue ball.

![english](https://github.com/ekiefl/pooltool/assets/8688665/d75a7f6c-2132-4baa-8f90-299a95d0bc61)

5. **Change shot power**. In aim or view mode, you can control the speed of the shot by **holding** *x*. Your mouse movements up and down will control the power meter in the bottom right corner. To take a shot with the defined power, press *spacebar*. If you stroke the ball manually (see next step), controlling the power does nothing.

![power](https://github.com/ekiefl/pooltool/assets/8688665/3056b2ff-7ec3-43e6-b8bb-b13ac6a15287)

6. **Take a shot**. As mentioned above, you can take a shot with the currently defined power by pressing *spacebar*. But you can also manually take a shot by **holding** s when in aim or view mode, which will bring you into *stroke mode*. In stroke mode, your mouse movements control the cue stick. Pull the cue back by moving the mouse down. Then smoothly move your mouse forward until the cue hits the cue ball. Make sure you follow through. The faster you stroke, the harder the shot.

![stroke](https://github.com/ekiefl/pooltool/assets/8688665/6443d409-105a-4e73-ae02-560b3413f409)

7. **Watch a shot**. The shot will unfold in front of you. This is called *shot mode*. While the shot plays, you can move the camera around with the controls I already mentioned. To pause the shot, press *space*. When paused, you can manually advance forward and backwards with *right arrow* and *left arrow*. To resume, press *space* again. You can change the speed of the replay with *up arrow* and *down arrow*. To loop the shot replay, press *r* (to end the replay looped replay, enter aim mode by pressing *a*). Finally, you can cycle through all historical shots pressing *p* (previous shot) and *n* (next shot) -- return to current shot by pressing *a*.

8. **Undo a shot**. If you’re in shot mode and would like to take the shot again, press *z* (think: undo). If you're unhappy with your shot, be sure to press *z* before the shot terminates, otherwise you won't get another chance! 

9. **Grab a ball**. In aim mode, you can **hold** *g* to enter *grab mode*. In grab mode, you can select any ball to move by moving your mouse. The highlighted ball will float up and down in the air. To select the ball, click once. Now, moving the mouse will move the ball. To confirm the movement, click again, then release *g*. This only works if the game mode allows you to move the ball.

10. **Call shot**. In aim mode, you can **hold** *g* to enter *grab mode*. In grab mode, you can select any ball to move by moving your mouse. The highlighted ball will float up and down in the air. To select the ball, click once. Now, moving the mouse will move the ball. To confirm the movement, click again, then release *g*. This is only relevant if the game mode requires you to call shot.

11. **Exit**. Press *escape* to be brought back to the menu.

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