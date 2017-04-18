### Adding objects to iCubGui

```
yarp write /write
yarp connect /write /iCubGui/objects
object round 10 10 10 -150 -150 400 0 0 0 0 0 255 1.0
object round2 10 10 10 -150 -300 250 0 0 0 0 255 0 1.0
object round3 10 10 10 -300 -200 250 0 0 0 255 0 0 1.0
```