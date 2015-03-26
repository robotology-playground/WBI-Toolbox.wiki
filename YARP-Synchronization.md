You most likely need Gazebo's simulation time :clock1: to be synchronized with Matlab's simulation time :clock10:, be it due a very low real-time factor in Gazebo, or because you're doing some sort of control. How can we achieve this in the Toolbox?

The library/block **ySynchronizer** is the one in charge of performing this synchronization. For it to work, we need to do a couple of things first.

1. Define the environmental variable `YARP_CLOCK` with the  name `/clock`. To do this, open your `~/.bashrc` and add the following line:
`export YARP_CLOCK="/clock"`
2. Launch `yarpserver`. At this point, Yarp will be waiting for the port `/clock` to appear to use this time instead of the machine time (default). 
3. Launch Gazebo with the clock plugin as: `gazebo -s libgazebo_yarp_clock.so`. Once opened you will notice a new port called `/clock` has been opened. 

If you type `yarp read ... /clock` you will be reading Gazebo's simulation time with the following format: [secs] [milliseconds]

At this point Yarp is using Gazebo's simulation time, and thus, when using the `WBI-Toolbox` the block `ySynchronizer` is now **mandatory** in order to arbitrate the synchronization within Matlab's and Gazebo's simulation time. 


