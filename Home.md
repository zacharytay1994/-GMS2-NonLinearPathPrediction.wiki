Welcome to the -GMS2-NonLinearPathPrediction wiki!

Just a short script used to fire a straight projectile to hit a target moving on a random non linear path! The script you will be looking for is s_aim!

**How To Use:**
Assign your target object any path. Initialize these variables in your object.

In the Create Event:
```
pathspeed_ = 3
path_start(path_random, pathspeed_, path_action_stop, true)

lengthofpath_ = path_get_length(path_random)
faralong_ = 0
faralongin0and1_ = 0
```

Progress Playlist from start to finish here:
https://www.youtube.com/playlist?list=PLbWFLXf_CnsE71YcjEEGqQQ5zf19fyWNl

Check out my blog for more info among other things!
zactzy.weebly.com


