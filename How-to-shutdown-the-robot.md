Shutting down the robot is easy but you need to be careful. First, stop any demo or program that you are running and that may still be moving the robot. Then close the basic applications with the gyarpmanager, until closing the robotInterface.

See this video tutorial (with iCubDarmstadt01) to see the steps.

<p align="center">
<a href="https://www.youtube.com/watch?v=SzaL2TCrPL8
" target="_blank"><img src="http://img.youtube.com/vi/SzaL2TCrPL8/0.jpg"
alt="Starting iCub" width="480" height="360" border="10" /></a>
</p>

# How to stop the robot
1. Ensure that the robot is in a good position (if not, do it with the yarpmotorgui on _ICUB01_).  
2. _ICUB01:_ Close the yarpmotorgui.  
3. _ICUB01, ICUBSRV:_ Disconnect all the modules in the yarpmanager and stop them before closing this manager. Normally, the yarplogger is not killed but it is not a problem.  
4. _PC104:_ Use the signal `CTRL+C` if there are some things that are still running on _PC104_ and if errors appear write them down in the notebook.  
5. _ICUB01:_ Close the cluster manager (stop selected to disconnect machines with the server and then use the stop button to stop the server). Use the command `yarp clean`, to clean all ports for the next connections.  
6. _PC104:_ On the icub terminal (white one), run the command `sudo poweroff`. Wait the end of the motors noises.  
7. Switch off the motors and CPU. Activate the emergency stop button (red button).  
8. Close the two power supplies