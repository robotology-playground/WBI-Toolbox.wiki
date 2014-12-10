![](http://drive.google.com/uc?export=view&id=0B6zDGh11iY6oS25SN1NucUdra00) 


----------------------------------------------------------------------------------------------

#### Where is the default world reference frame?

All computations are done with respect to a world reference frame that is located at the same position of the left foot reference frame as shown in http://eris.liralab.it/images/9/97/NewiCubRefFrames1.png with an additional rotation to look like:

![forwardkinematics](https://cloud.githubusercontent.com/assets/5030039/3731994/e93bfbf2-16f4-11e4-9719-a47809c39f3c.png)

The block wholeBodyModel/Set World Reference Frame can also be used to decide where to put the world either on the right or left foot.

#### MATLAB/SIMULINK WBI-Toolbox Dependencies
The following are the MATLAB/Simulink dependencies necessary for the WBI-Toolbox to work off the shelf. 

| Matlab | Simulink | Simulink Coder | 

#### How to get the dependencies of a particular model?
It might be useful to know the Toolboxes and files dependencies of a particular Simulink model. If you want to check this yourself you can run in Matlab the following commands:

`[files, missing, depfile, manifestfile] = dependencies.fileDependencyAnalysis('name_of_your_model')`

`file_name` = {'name_of_your_model_without_extension'}
`tbxes = dependencies.toolboxDependencyAnalysis(file_name)`

For more detailed information refer to:
http://www.mathworks.it/it/help/simulink/ug/model-dependencies.html#brz_pdq-1