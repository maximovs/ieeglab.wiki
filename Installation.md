# Download required libraries

To use all of the scripts available in the project, you must have installed:

## EEGLab
1. Download [EEGLab 13_5_4b](ftp://sccn.ucsd.edu/pub/daily/eeglab13_5_4b.zip)
1. Unzip the EEGLab zip file in the folder of your choice
1. Start Matlab
1. Add EEGLab folder you have just uncompressed to Matlab's permanent path adding it to [startup.m](http://www.mathworks.com/help/matlab/ref/startup.html?searchHighlight=startup.m) file:
`addpath(genpath('path_to_eeg_folder/eeglab13_5_4b'));`

1. Restart Matlab
1. Type "eeglab" and press enter on the Matlab prompt to check it is correctly working.

## Fieldtrip
1. Download [Fieldtrip](http://www.fieldtriptoolbox.org/download)
1. Unzip the Fieldtrip zip file in the folder of your choice
1. Start Matlab
1. Add Fieldtrip folder you have just uncompressed to Matlab's permanent path adding it to [startup.m](http://www.mathworks.com/help/matlab/ref/startup.html?searchHighlight=startup.m) file:
`addpath('path_to_fieldtrip_folder/fieldtrip-20160726');`
`ft_defaults`
1. Restart Matlab

## BrainNetViewer
1. Download [BrainNetViewer](https://www.nitrc.org/frs/download.php/7877/BrainNetViewer_20150807.zip)
1. Unzip the BrainNetViewer zip file in the folder of your choice
1. Start Matlab
1. Add BrainNetViewer folder you have just uncompressed to Matlab's permanent path adding it to [startup.m](http://www.mathworks.com/help/matlab/ref/startup.html?searchHighlight=startup.m) file:
`addpath(genpath('path_to_BrainNetViewer_folder/BrainNetViewer_20150807'));`
1. Restart Matlab

# Install iEEGLab
1. Download [iEEGLab](https://github.com/maximovs/ieeglab/archive/master.zip)
1. Unzip the iEEGLab zip file in the folder of your choice
1. Start Matlab
1. Add iEEGLab folder you have just uncompressed to Matlab's permanent path adding it to [startup.m](http://www.mathworks.com/help/matlab/ref/startup.html?searchHighlight=startup.m) file:
`addpath('path_to_iEEGLab_folder/iEEGLab');`
1. Restart Matlab
1. Run: `ieeglab`

