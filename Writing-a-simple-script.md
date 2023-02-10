## Introduction

What does the pooltool API look like? What if you want to construct and simulate shots from within a script rather than through the interactive interface?

That’s the theme of this lesson: How can we use the modules and objects of pooltool to construct, simulate, and visualize a shot?

## Construct a script that simulates a shot

Let's focus our attention on the *simulation* and essentially ignore how visualization and interaction work. So let’s start with a very basic script that sets up a `System` and then evolves the system state from the moment the cue ball is struck (t_i​) to the moment the last ball stops rolling (t_f​):


```python
"""Two balls, a cue, and a table"""

import pooltool as pt

# Create a system
shot = pt.System(
    table=pt.PocketTable(model_name="7_foot"),
    cue=pt.Cue(),
    balls={
        "cue": pt.Ball("cue", xyz=[0.5, 1]),
        "1": pt.Ball("1", xyz=[0.16, 1.4]),
    },
)

# Let's make sure the balls are not overlapping:
assert not shot.is_balls_overlapping()

# The balls are not in motion, so there is no energy in the system. Let's change that...
assert shot.get_system_energy() == 0

# Let's set the cue-stick parameters. Let's strike the cue ball with a strike of 1.5m/s
# (V0), with bottom english (b), a bit of left spin (a), and a level cue (theta)
shot.cue.set_state(
    cueing_ball=shot.balls["cue"],
    V0=1.5,
    b=-0.1,
    a=0.2,
    theta=0,
)

# The direction of the shot (phi) is still the default of 0
assert shot.cue.phi == 0

# So let's Aim at the 1-ball, with a 30 degree cut to the left
shot.cue.aim_at_ball(ball=shot.balls["1"], cut=-30)

# Now the direction is set!
assert shot.cue.phi != 0

# The energy of the system is still zero though, because we haven't struck the cue ball,
# we've only set the parameters that we would like to use.
assert shot.get_system_energy() == 0

# Let's strike the cue ball, giving the system some initial energy
shot.cue.strike()
assert shot.get_system_energy() > 0

# The shot hasn't been simulated yet, so time doesn't exist
assert shot.t is None

# Let's simulate the shot
shot.simulate()

# The shot has been simulated. Here are the series of events that took place:
print(shot.events)

# We can visualize the shot like so (press r to replay):
interface = pt.ShotViewer()
interface.show(shot)

# Oh no! it's a scratch. Try avoiding the scratch by modifying the cue ball's spin in
# the code above
```


As you can see, most of the lines in the above script are spent creating a `System` and setting up the initial system state. We create a dictionary of balls, a table, and a cue, pop them into a new `System` that we call `shot`, and then set the cue parameters and strike the cue ball.

The real magic happens in this line:

```
shot.simulate()
```

This method essentially populates `shot` with all of the events that took place and a history of the system state (*i.e.* the ball trajectories as a function of time). The way it does this is with the *continuous event-based shot evolution algorithm*. I won’t jump into the full details, but you should read up on the algorithm by reading the following sections of the second blog (they are brief):


1. [Continuous event-based evolution](https://ekiefl.github.io/2020/12/20/pooltool-alg/#continuous-event-based-evolution)
2. [Bird’s eye view](https://ekiefl.github.io/2020/12/20/pooltool-alg/#1-birds-eye-view)
3. [What are events?](https://ekiefl.github.io/2020/12/20/pooltool-alg/#2-what-are-events) 
    1. Just read the different *kinds* of events (the inner details don’t matter much)
    2. Note: airborne events are not implemented


So that’s how you can create a `System` and then simulate it. There are lots of other examples that can be found in `sandbox/`.
