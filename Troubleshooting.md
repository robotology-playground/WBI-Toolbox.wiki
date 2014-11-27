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
