You most likely need Gazebo's simulation time :clock1: to be synchronized with Matlab's simulation time :clock10:, be it due a very low real-time factor in Gazebo, or because you're doing some sort of control. How can we achieve this in the Toolbox?

The library/block **ySynchronizer** is the one in charge of performing this synchronization. For it to work, we need to do a couple of things first.

1. Define the environmental variable `YARP_CLOCK` with the  name `/clock`. To do this, open your `~/.bashrc` and add the following line:
`export YARP_CLOCK="/clock"`
2. Launch `yarpserver`. At this point, Yarp will be waiting for the port `/clock` to appear to use this time instead of the machine time (default). 
3. Launch Gazebo with the clock plugin as: `gazebo -s libgazebo_yarp_clock.so`. Once opened you will notice a new port called `/clock` has been opened. 

If you type `yarp read ... /clock` you will be reading Gazebo's simulation time with the following format: [secs] [milliseconds]

At this point Yarp is using Gazebo's simulation time, and thus, when using the `WBI-Toolbox` the block `ySynchronizer` is now **mandatory** in order to arbitrate the synchronization within Matlab's and Gazebo's simulation time. 

# The Code
The code for `ySynchronizer` can be found in `$CODYCO_SUPERBUILD_ROOT/main/WBIToolbox/libraries/ySynchronizer`
## Order of execution:
1. `mdlInitializeSizes`  In this method the following things are specified:
 * Number of function parameters. Currently 1, corresponding to the time scale factor and with value of 1 by default as we are interested in being as close as possible to real time.
 * A `PWork` vector is allocated to store the pointer to the data structure called `InternalData` (to be explained later).
 * A `DWork` vector which will carry simply a pointer to a flag. 
 * The `PWork` and `DWork` vectors are necessary to "pass" data from one **mdl** method to another (just Simulink specific stuff).
 * Different options are set with `ssSetOptions()`. Two important options are: `SS_OPTION_PLACE_ASP` which gives the block with this mex file the top priority of execution in the Simulink model where it's placed. `SS_OPTION_CALL_TERMINATE_ON_EXIT` allows calling `mdlTerminate` when interruptions happen, thus aborting in a clean way.
2. `mdlStart`   Is where the real initialization of the block happens. 
 * The `DWork` vector is first used here to store a flag value that will later be used to   pause the simulation (via an rpc command) only the first time we enter `mdlOutputs` (more on this later).
  ```cpp
      int_T* flag = (int_T*) ssGetDWork (S, 0);
      flag[0] = 0;
  ```
 * Yarp initialization follows next along with a check up of the network.
 * An object of type `InternalData` is instantiated:
  ```cpp
      InternalData *internalData = new InternalData();
  ```
  The fields `clientPortName` and `serverPortName` of this new object are filled with the name of the clock port opened by the block (`clientPortName`)  and the name of the clock rpc port `/clock/rpc` opened by the clock plugin. These ports are then connected. If this connection is not successful, most likely Gazebo was not launched with the clock plugin.
 * The structure `InternalData` has another field called `clockServer` of type `ClockServer`, which defines the RPC interface for this module through the Thrift Interface Descriptive Language. The source files and headers of these files have been generated in the `gazebo-yarp-plugins` project and directly copied in this project. For more information check this [introduction](http://wiki.icub.org/yarpdoc/thrift_tutorial.html) to the use of Thrift in Yarp in addition to this simple [tutorial](http://wiki.icub.org/yarpdoc/thrift_tutorial_simple.html).
 * The client port previously defined is attached to this object to stream its YARP state.
  ```cpp
      internalData->clockServer.yarp().attachAsClient(internalData->clientPort);
  ```
 * The variable `numberOfSteps` of the struct field `configuration` is filled with the number of steps that the simulation would need to advance for a desired period (currently hard-coded to 10ms), given the time step size of the Gazebo simulator.
