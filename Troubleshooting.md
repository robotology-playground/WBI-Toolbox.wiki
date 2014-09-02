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