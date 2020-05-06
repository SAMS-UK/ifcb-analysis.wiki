# Manual annotation documentation
These are internal notes to run the IFCB analysis manual annotation step by step. Tested with Matlab 2020a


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
   1. Set **Manual result path**: e.g C:\ifcb-analysis\manual\2014
   1. Set **Image path** (where roi files are): e.g C:\ifcb-analysis\data\2014\D20141117
   1. Click on **All files in chosen path** or **Browse to select files**. 
   1. **Selected files **section (green on the right) displays the Manual result files (one output file for each selected file) and Image files (only selected files on previous step). File paths must be displayed in black if successful.
   1. In the **Category List** section, click on Load/Edit. Add class labels and click on **Save to file**: e.g 'T:\ifcb-analysis\config\sams.class2use.mat.' 
   1. Click on File -> Save configuration: e.g 'T:\ifcb-analysis\config\sams.mcconfig.mat'

## Manual annotation 

To load this saved configuration in the future just type:

`startMC('C:\Users\SA04PA\Documents\PROJECTS\IFCB\repos\ifcb-analysis\config\sams.mcconfig.mat')`

Now click on the **Start Manual Classify** button and images will be loaded.