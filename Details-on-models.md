In this page you can find more details about the controllers found `$CODYCO_SUPER_BUILD_ROOT/main/WBIToolbox/controllers/`

***
**/torqueBalancing/controllerWithHandControl.slx** The following video is a quick guide on how to launch and configure things for this model to run with iCub on Gazebo.

<p align="center">
<a href="https://www.youtube.com/watch?v=71U0jMzKUgA" target="_blank"><img src="http://img.youtube.com/vi/71U0jMzKUgA/0.jpg" 
alt="iCub balancing via external force control" width="480" height="360" border="10" /></a>
</p>

***
**/torqueBalancingV2/balancingControl.mdl**

**/wholeBodyImpedance/impedanceControl.mdl** 
* Launch a `yarpserver`.
* Open `gazebo` and load the `icub (fixed)` model.
* By default the simulation config file `icubGazeboSim.ini` in `$CODYCO_SUPERBUILD_ROOT/build/install/share/codyco/contexts/wbit` comes with the flag `icub_fixed` set to `true`. If this is not the case change it accordingly. Control as well that the path to the `urdf` file has been set correctly since this is changed during the CMake configuration. It should be something like: `$CODYCO_SUPERBUILD_ROOT/main/WBIToolbox/libraries/wbInterface/conf/wbit/gazebo_models/iCubGenova03/icub_simulation.urdf`
* Open in Matlab the model `impedanceControl.mdl`. You should first set the variables `robotName` to `icubGazeboSim`, `localName` to `simulink` or whatever you like (This is for the name of the ports the interface opens), `Ts` to `0.010`. You can do this either in the Matlab `command window` or double-clicking on the outermost mask of the model and setting the variables accordingly. 
* Run the simulation. 