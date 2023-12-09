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

9. **Grab a ball**. In aim mode, you can **hold** *g* to enter *grab mode*. In grab mode, mouse movement moves the cue ball. Click to confirm the ball's new position, then **release** _g_. If the cue ball is not moveable (due to the game rules), holding *g* will do nothing. (_If you're playing a game where multiple balls can be moved, you'll first have to move the mouse to highlight the ball you want to move. The highlighted ball will float up and down in the air. Click once to select the highlighted ball, then mouse movement will move the ball. Click to confirm the ball's new position_).

![grab](https://github.com/ekiefl/pooltool/assets/8688665/c00853e1-730a-44c3-ae9f-a1b7933a71f5)

10. **Call shot**. Some games (like 8-ball and snooker) require one to call the shot, and you _won't be able to take a shot until you call a ball and pocket_. To do this, **hold** *c*. Then move the mouse to highlight the ball you want to call (highlighted ball will float up and down). Click to confirm, and then move the mouse to highlight the pocket you want to call (ball will hover above the highlighted pocket). Click to confirm, then **release** *c*. The log message in the bottom left will confirm that you've called the ball into the pocket. **Note** Suggestions for improving the UX are welcomed.

![call_shot](https://github.com/ekiefl/pooltool/assets/8688665/0c559fe9-3b33-4376-b6af-118e7cea731e)

11. **Exit**. Press *escape* to be brought back to the menu.

Make sure you play a game or two to get comfortable with the controls.