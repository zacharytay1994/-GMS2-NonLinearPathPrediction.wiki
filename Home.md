Welcome to the -GMS2-NonLinearPathPrediction wiki!

Just a short script used to fire a straight projectile to hit a target moving on a random non linear path! The script you will be looking for is s_aim!

**How To Use:**
Assign your **target** object any path and Initialize these variables.

In the Create Event **[Target]**:
```
pathspeed_ = 3 // This is the speed you want you target to travel
path_start(path_random, pathspeed_, path_action_stop, true) // path_random is the path ID
lengthofpath_ = path_get_length(path_random)
faralong_ = 0
faralongin0and1_ = 0
```
In the Step Event **[Target]**:
```
faralong_ += pathspeed_
faralongin0and1_ = faralong_ / lengthofpath_
```
Call the script in any object you want to use to aim, for example **Turret** object.
In the Step Event **[Turret]**:
```
s_aim(target, 12) 
// 12 is the speed of your bullet, it can be anything,
// just make sure your bullet is travelling at that speed.
// target is your [Target] instance id.
```

Progress Playlist from start to finish here:
https://www.youtube.com/playlist?list=PLbWFLXf_CnsE71YcjEEGqQQ5zf19fyWNl

Check out my blog for more info among other things!
zactzy.weebly.com


