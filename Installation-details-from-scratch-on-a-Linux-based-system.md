## Installing from Scratch on Ubuntu/Debian ##
1. Install YARP and iCub
 * Install YARP & iCub dependencies on Debian and Ubuntu:
    1. On Ubuntu, get the Adjective part of your release, e.g. for Ubuntu 14.04:
       `sudo sh -c 'echo "deb http://www.icub.org/ubuntu trusty contrib/science" >   /etc/apt/sources.list.d/icub.list'`
       While for Debian Squeeze this would be: 
       `sudo sh -c 'echo "deb http://www.icub.org/debian squeeze contrib/science" > /etc/apt/sources.list.d/icub.list'`
    2. `sudo apt-get update`
    3. `sudo apt-get install icub-common` 
 * Get the source code:
    1. Install `git`: `sudo apt-get install git`
    2. Switch to where you store your code or software, e.g. `cd ~/software`
    3. `pull` the YARP source code: `git clone https://github.com/robotology/yarp.git`
    4. `cd` back to `~/software`.
    5. `pull` the iCub source code: `git clone https://github.com/robotology/icub-main.git`
 * At this point if you type `ls` in `~/software` you should get among other software you might have the directories: `icub-main` and `yarp`.
 * Let us first configure `yarp` by going to its root directory: `cd ~/software/yarp`, creating a `build` directory  `mkdir build` and using `cmake`/`ccmake` to configure and compile the project. To install `ccmake` (graphical interface of `cmake`) enter `sudo apt-get install cmake-curses-gui`. Once installed, to configure `yarp` for compilation, move to the build directory `cd build`, enter `ccmake ../` and hit `c` to do a first configuration of the project. In the list of options that appear make sure the following options are `ON` (by hitting `Enter`): `CREATE_GUIS`, `CREATE_LIB_MATH`, `CREATE_SHARED_LIBRARY`, `INSTALL_WITH_RPATH`. Again hit `c` until no stars `*` appear and finally `g` to generate the `cmake` files for compilation.
 * Finally compile `YARP` by issuing the command `make` (always in the `build` directory).
 * Proceed in the same way to compile `iCub`, by going to its root directory, creating a `build` directory and entering `ccmake ../` from there with the following options `ON`: 



      