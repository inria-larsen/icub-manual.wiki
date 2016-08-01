Starting up the robot is easy. 

See this video tutorial (with iCubDarmstadt01) to see the steps.

<p align="center">
<a href="https://www.youtube.com/watch?v=rPZHEElMepE
" target="_blank"><img src="http://img.youtube.com/vi/rPZHEElMepE/3.jpg" 
alt="Starting iCub" width="480" height="360" border="10" /></a>
</p>


# Some preliminary notes
- We can keep the PC104 open all the day.  
- You have to be at least two guys to launch the robot with one of you near to the robot to maintain it if it fall.  
TODO: Give a picture with the location to maintain the robot.  
- You can connect your laptop on the server by taking a Ethernet cable branched on the iCub Network and by using the command "yarp namespace /iCubNancy01". When the server from the _ICUB01_ computer is launched, you can join it with the command line: `yarp detect --write`. If it not works, you have to use the command line `yarp conf 10.0.0.1 10.000`. Now if you use the command `yarp namelist` you should see the server.  
- The left leg of the robot seems to be badly parametrized (this member often shake). You might need to stop the PID controller that seems to provoke this problem. To do that, use the yarpmotorgui, go to the left-leg tab and click the IDLE button.  
- At any step, if there is some errors (motor or communication problems with the robot), you have t describe them in the notebook near to the _ICUB01_ computer. Don't forget the date and put a little description of what happened. The best should be to put an issue in the Github with the detail of the problem, to have a clean utilization of our robot.  
- To avoid mistakes, the terminal background of the robot's head computer is white (otherwise, they are black).

# How to launch the robot
1. Power on the two power supplies of the robot and wait a little until they stabilize (power supplies information [here](http://wiki.icub.org/wiki/Power_supply)).
2. Login into the PCs.
3. When the network is perceived on the _ICUBSERV_ PC, switch on the CPU button (not the second one) and wait a little. If you cannot open yarpserver and so on, stop the _PC104_ (sudo power off) and switch off the CPU button. Wait a little and switch it on again.
4. Double click on the PC104 logo from the _ICUBSERV_ PC. It will open the terminal of the PC104 (the one in the robot's head). Wait a little (~ 40s) during the boot of the robot.
5. Switch on the motor button and wait until the light of the DEL are stabilized. Be patient, because often there are some errors during the boot of the controller cards of the motors.  
If there are some errors during these boots, switch off the second button, wait a little and switch on again.  
6. On the _ICUB01_ computer, open a terminal in the folder referenced by the short cut _icub_script_, and run the following command: `sh iucb_launchApplicationGUIS.sh`
This script will launch some functionalities. It uses clusterConfig.xml wich will connect all computers (PC104, ICUBSERV and ICUB01) on the server. The clusterManager and the yarpmodule manager are also launched.  
7. On the clusterManager, check the server (click the check button). Then, if the check-box is not checked, click the run button. Check the server again, the connexion should be successful (check-box checked). Then, the yarpserver exists. Then click on the "run selected" button to connect other machines and check them to verify the connection. That's all for the manager.
8. On the _ICUBSERV_ computer, open a terminal (caution, not the PC104). Launch the yarpmanager. Then, you can try the predefined application. Often, you should launch the yarplogger to see all the errors and warnings that happens. This yarplogger is in the application _IcubStartup_thread_V2_. **Be careful to launch only this module** (click right on yarplogger, and run). If you click on the button play in the menu bar, you will launch all things without control. So don't do it. You might need to launch the iKinCartesianSolver if you use Cartesian position controller.  
Remark: on the _PC104_ terminal (the white one), you can read some information and see if there is errors. The yarplogger GUI gives some other information to complete it. I advise you to keep selected only the error information (not the warning and so on) because otherwise, there are too much information to be readable.  
9. Verify that the emergency button (red button) is not pressed. If it is pressed you will have a lot of errors.  
10. On the _PC104_, launch robotInterface. Some error messages might appeared. In that case, stop robotInterface, use the command `yarp clean`, then position the robot manually in a equilibrium state before switching off the motors. Wait a little and launch it again.  
11. Now, you can launch yarpmotorgui on the _ICUB01_ PC. Thanks to this interface, you can delete the order that are given to the robot's motors to avoid some errors.  
12. Now, you can launch what you want. Often, you will need to launch the _iKinCartesianSolver_ for the member you have to control. Moreover, if you want to have information about the couple launch the _wholebodyDynamics_ and the _imufilter_ programs. To do that, select one by one the programs, click right on it and click on "run". Then, click on "connect". **Warning: Don't click on "play" on the menu bar, because it will not launch only the selected program but all program at the same time.**  
You should also launch _icubGui_ on the _ICUBO1_ PC, to see the robot in simulation. Thanks to this simulation, you will see if there are problems with the robot (visible if the simulated robot doesn't do the same movement than the real robot. Moreover, if the arrow above the robot head is not totally vertical, you have a problem with the inertial information).

# How to stop the robot
1. Verify the robot is in a good position (if not, do it with the motorgui on _ICUB01_).  
2. _ICUB01:_ Close the motorgui.  
3. _ICUB01, ICUBSERV:_ Disconnect all the modules in the yarpmanager and stop them before closing this manager. Normally, the yarplogger is not killed but it is not a problem.  
4. _PC104:_ Use the signal `CTRL+C` if there are some things that are still running on _PC104_ and if there are errors write them in the notebook.  
5. _ICUB01:_ Close the cluster manager (stop selected to disconnect machines with the server and then use the stop button to stop the server). Use the command `yarp clean`, to clean all ports for the next connections.  
6. _PC104:_ On the icub terminal (white one), run the command `sudo power off`. Wait the end of the motors noises.  
7. Switch off the motors and CPU. Activate the emergency button (red button).  
8. Close the two sources of voltage.