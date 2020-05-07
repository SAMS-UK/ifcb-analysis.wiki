# Manual annotation documentation
These are internal notes to run the IFCB analysis manual annotation step by step. 
Tested with: 

* MATLAB                                                Version 9.8         (R2020a) 

* Simulink                                              Version 10.1        (R2020a) 

* Curve Fitting Toolbox                                 Version 3.5.11      (R2020a) 

* DIPUM Toolbox                                         Version 2.0.2                

* Image Processing Toolbox                              Version 11.1        (R2020a) 

* Parallel Computing Toolbox                            Version 7.2         (R2020a) 

* Statistics and Machine Learning Toolbox               Version 11.7        (R2020a) 

* Symbolic Math Toolbox                                 Version 8.5         (R2020a) 


## Initial set up

1. Clone the repo:

     `git clone https://github.com/hsosik/ifcb-analysis.git`

1. Add the ifcb-analysis folder with subfolders to the Matlab path (click on Set path)

1. Add the **DIPUM toolbox** to the Matlab path (click on Set path)


## Manual annotation first steps

Just follow these steps the first time you are annotating images.

1. Create an empty config file

     `startMC(‘default’)`

1. In the startMC window, click on **Edit Configuration**.

1. Set paths
   1. Set **Manual result path**: e.g manual\2014
   1. Set **Image path** (where roi files are): e.g data\2014\D20141117
   1. Click on **All files in chosen path** or **Browse to select files**. 
   1. **Selected files **section (green on the right) displays the Manual result files (one output file for each selected file) and Image files (only selected files on the previous step). File paths must be displayed in black if successful.
   1. In the **Category List** section, click on Load/Edit. Add class labels and click on **Save to file**: e.g 'manualclassify\config\class2use.sample.mat'. Exit after 
   1. Click on File -> Save configuration: e.g 'manualclassfiy\config\sample.mcconfig.mat'

## Manual annotation 

To load this saved configuration in the future just type:

`mcconfig = fullfile(pwd, '.\manualclassfiy\config\sample.mcconfig.mat');`

`startMC(mcconfig )`

Now click on the **Start Manual Classify** button and images will be loaded.