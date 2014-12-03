Before reporting any issue please check this page to troubleshoot and diagnose your problems.

# ERROR during installation **install: 1: eval: Permission denied**
You might run into this error related to Matlab's Java permissions. 

```bash
"Preparing installation files ...
Installing ...
./install: 1: eval: /tmp/mathworks_7219/sys/java/jre/glnxa64/jre/bin/java: Permission denied
Finish"
```

In order to fix it do the following from your MATLAB installation root files:

```bash
sudo chmod +x ./sys/java/jre/glnxa64/jre/bin/java
sudo ./install
``` 

This way turning the shipped Java into an executable.

# Error in Simulink
Sometimes you might get this error (Matlab 2012b):

```bash
 To ensure consistent initialization of conditionally executed subsystem output ports in the block diagram 'impedanceControlNewWBI', you must enable strict bus modeling by setting both of the options 'Mux blocks 
used to create bus signals' and 'Bus signal treated as vector' in the Connectivity Diagnostics pane of 
the Configuration Parameters dialog box to 'error'. Note that you may need to make modifications to the 
block diagram to conform to the modeling standards set by these diagnostics. For more information on how
 to make such modifications, see Simulink documentation under 'Diagnostics Pane: Connectivity' or run
 the Model Advisor check 'Check for proper bus usage'
``` 

To fix this error just follow the instructions. This should fix this issue.


###### Matlab 2012 on new version of OS X
If you are using an old version of Matlab, e.g. 2012b, on newer version of OS X (> 10.6), the mex compiling is not officially supported.
Nevertheless a partial support is achievable with the following modifications:

1. Run `mex -setup` so that matlab creates your local copy of `mexopts.sh`
2. Go to the OS X configuration section (starting with `maci64`).
3. Change the variables `CC` to `gcc` or `clang` and the variable `CXX` to `g++` or `clang++`.
4. Update the deployment target to your current version of OS X, e.g. `10.9` for Mavericks
5. Update the SDK root variable to point to the correct location: e.g. `/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX10.9.sdk`
6. Add the `-std=c++11` flag to `CXXFLAGS`
