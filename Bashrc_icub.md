This is the copy-paste from the bashrc in icub01. It is to provide a template for people installing the robot...

```
#BASHRC_ICUB:

echo "Exporting iCub environment variables from specific file.."

# MATLAB
#----------------------------------------
export PATH=$PATH:/home/icub/Documents/MATLAB/bin


#GAZEBO VARIABLES
#----------------------------------------
export GAZEBO_PLUGIN_PATH=$GAZEBO_PLUGIN_PATH:/home/icub/software/lib

if [ -z "$GAZEBO_MODEL_PATH" ]; then
    export GAZEBO_MODEL_PATH=/home/icub/software/src/icub-gazebo
else
    export GAZEBO_MODEL_PATH=$GAZEBO_MODEL_PATH:/home/icub/software/src/icub-gazebo
fi

#IPOPT
#----------------------------------------
export IPOPT_DIR=/home/icub/software/src/Ipopt/build

#YARP
#----------------------------------------

#choose your icub robot by commenting the robot that you do not use
#by default you can use iCub in gazebo
#export YARP_ROBOT_NAME=icubGazeboSim
#un-comment this if you are compiling for iCubNancy
export YARP_ROBOT_NAME= iCubNancy01

export YARP_DIR=/home/icub/software/src/yarp/build

#not sure why needed - leave comment for the moment
#export YARP_CONF=/home/icub/.yarp

# comment if not using pyhton bindings
#export PYTHONPATH=/home/icub/software/src/yarp/build/lib/python:~/software/yarp/build/bindings:$PYTHONPATH


#ICUB
#----------------------------------------
export ICUB_DIR=/home/icub/software/src/icub-main/build/


#ICUB-CONTRIB-COMMON
export ICUBcontrib_DIR=/home/icub/software
export CMAKE_PREFIX_PATH=$CMAKE_PREFIX_PATH:/home/icub/software

#CODYCO
#----------------------------------------
export CODYCO_SUPERBUILD_ROOT=/home/icub/software/src/codyco-superbuild
export CODYCO_SUPERBUILD_DIR=/home/icub/software/src/codyco-superbuild/build


# YARP_DATA_DIRS
#----------------------------------------

export YARP_DATA_DIRS=$YARP_DATA_DIRS:/home/icub/software/share/yarp:/home/icub/software/share/iCub:/home/icub/software/share/iCUBcontrib
export YARP_DATA_DIRS=$YARP_DATA_DIRS:$CODYCO_SUPERBUILD_ROOT/build/install/share/codyco
export YARP_DATA_DIRS=$YARP_DATA_DIRS:/home/icub/software/share/speech

# LD_LIBRARY AND PATH
#----------------------------------------


export PATH=$PATH:/home/icub/software/bin
export PATH=$PATH:$CODYCO_SUPERBUILD_ROOT/build/install/bin 

export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/home/icub/software/lib:/home/icub/software/src/Ipopt/build/lib
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:$CODYCO_SUPERBUILD_ROOT/build/install/lib/

export LD_RUN_PATH=$LD_RUN_PATH:/home/icub/software/src/Ipopt/build/lib

echo "Welcome $YARP_ROBOT_NAME!"

```