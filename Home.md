![](http://drive.google.com/uc?export=view&id=0B6zDGh11iY6oS25SN1NucUdra00) 


----------------------------------------------------------------------------------------------
##### How to get the dependencies of a particular model
It might be useful to know the Toolboxes and files dependencies of a particular Simulink model. If you want to check this yourself you can run in Matlab the following commands:

`[files, missing, depfile, manifestfile] = dependencies.fileDependencyAnalysis('name_of_your_model')`

`tbxes = dependencies.toolboxDependencyAnalysis(files)`

For more detailed information refer to:
http://www.mathworks.it/it/help/simulink/ug/model-dependencies.html#brz_pdq-1