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