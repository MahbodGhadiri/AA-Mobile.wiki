## General Idea
The project is currently made up of two main modules. The ```aa.android``` module and the ```aa.engine``` module. 

The reason behind this approach is that we aim to develop a multi-platform game that can run on all main stream operating systems (eg. windows, ios, android, macOS etc.)

```aa.engine``` is supposed to be platform independent and contain all the required logic and event handling that the game requires to function. All platform dependent code and UI features are deferred to their own specific module. Every other module correspond the an operating system and are named as ```aa.<<platform-name>>```.

## aa.engine
Engine is the heart of this project. It should remain platform independent and be simple yet powerful so that it satisfies the need of all platforms without increasing complexity of the project.

This module itself is made up of several sub-modules and classes that will be explored further.

### aa.engine.Engine
This is the main class of this module. Each instance of game should initialize this class. Each instance requires an ```aa.elements.MainCircle``` to be constructed. Each instance of Engine creates its own dedicated ```aa.helpers.ExecutionContext```, ```aa.job.JobManager```, ```aa.levels.LevelManger``` and also a ```java.util.Timer```

Engine is made up of three main functions.
1. ```play()```: creates scheduled timer that runs ```jobs``` at fixed time intervals.
2. ```stop()```: stops the timer and clears the level.
3. ```getContext()```: returns current context of the engine.

### aa.engine.config.Config
Static object that stores shared state of the entire game, with their corresponding setters and getters.

## aa.engine.Jobs
If you've ever developed a game, you probably know that almost all games work the same way: they redraw the entire screen on every frame. That's exactly what we're doing here. On each frame, we call a bunch of functions to move, edit, or remove elements on the screen. This is what the `JobManager` does. By convention, we call each of these functions a `Job`.

All jobs are managed by `JobManager`. let me give you an example: 

When you shoot a ball, it moves towards a larger ball in the center. We'll call this the APPROACHING ball. The APPROACHING ball should move closer to the target ball on each frame (until it reach's the large ball right?!). To achieve this, we call a function (so called job) that's responsible for moving the ball a few pixels closer on each frame.

So, again, All jobs are managed by the `JobManager`. This means that on every tick (think of a tick as each time the screen redraws), the `JobManager` calls all the registered jobs. This way, all jobs are executed with each engine update.


### aa.engine.jobs.Critical
Critical jobs, as the name implies, are essential for our application to function properly. Here are some examples:

1. CollisionJob: This critical job checks for collisions between balls. If a collision is detected, the engine must stop.
2. MoveUpJob: As mentioned earlier, this job moves the "approaching balls" upwards. 
3. OrbitJob: This job handles the movement of orbiting balls on each engine tick.

There are some more Critical jobs like: `SpawnJob`, `WinJob`.

### aa.engine.jobs.Optional
Leveraging the `JobManager` to handle functionalities streamlines development and allows for complex behavior without extensive coding. This approach is particularly well-suited for implementing optional features that enhance the user experience.

For instance, `OptionalJobs` can be used to introduce creative elements into the application. Currently, one such job exists: it randomly changes the orbiting direction during gameplay, adding a layer of difficulty.


### [aa.engine.level](levels)

### [aa.engine.helpers](helpers)

### [aa.engine.elements](elements)


## aa.android