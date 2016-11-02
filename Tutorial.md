# Tutorial
## Execute functions to an existing .set and save it into a project.
1. Create a new folder for the case of study.

1. Open the toolbox and save it to this folder

1. This project is able to load files with .set extension. Just load the .set file which is going to be studied.

1. Add the preprocessing functions and select the channels which are going to be processed. You can use EEGLab's Plot scroll function in the preprocessing menu or view the channel's spectrum and map.

1. Choose the epoching function which will be used and select it's parameters clicking on 'Edit parameters'

1. Add the processing functions that will be required. It is possible to filter by epochs adding an epoch's filter (once preprocessing and epoching has run). You can add as many filters as you want, the original epochs won't be lost. The epoch's filter can be found at the processing's menu.

1. Run processing: Everything will be executed.

## Discard channels from set.
1. Load .set to the project.

1. If not sure which channels are going to be discarded, they can be checked at `Preprocessing->Plot scroll`

1. Go to `Preprocessing->Set` channels to discard

1. Add w_preprocess to Preprocessing function's list.

## Calculate channels spectra an map
1. Load .set to the project.

1. Run Preprocessing: `Preprocessing->Run`

1. Run `Preprocessing->Channels spectra and map`

## Add epoch's filter
1. Load .set to the project.

1. Run Epoching: `Epoching->Run`

1. Select `Processing->Add epochs filter` and choose the epochs that should be kept. This will remove the other epochs for the functions which are run below at processing's list. Keep in mind that if another filter is needed later, it could be added and functions which where filtered before can be recovered for later.

## Add a preprocessing function
Every preprocessing function must have at the end of their inputs EEG and data, so when preprocessing runs, after all the custom parameters, the EEG and data will be passed. EEG contains the EEG signals and data contains a lot of information. If one function depends on another, you can pass the information through data. Every preprocessing function **must** return EEG and data so it can be chained to the another one. The name should start with w_ so it is easy to identify when the function is ready to chain.

`function [eeg, data] = w_new_preprocessing_function(param_1, param_2, param_3, eeg, data)`

After the function is created, it **must** be saved at /preprocessing

Finally, it has to be added at /preprocessing/functions.txt as a new line with the following format:

`w_new_preprocessing_function| param_1= default value for param_1| param_2| param_3=foo`

Note that eeg and data shouldn't be added to this file.

That's it, create a new project and you are ready to use the new function!

## Add an epoching function
Every epoching function must have at the end of their inputs EEG and data, because when epoching runs EEG and data will be passed. EEG contains the EEG signals and data contains a lot of information. The epoching function **must** return EEG and data so it can be chained to the processing functions later on. The name should start with w_ so it is easy to identify when the function is ready to chain.

`function [eeg, data] = w_new_epoching_function(param_1, param_2, param_3, eeg, data)`

After the function is created, it **must** be saved at /epoching

Finally, it has to be added at /epoching/functions.txt as a new line with the following format:

`w_neepochching_function| param_1= default value for param_1| param_2| param_3=foo`

Note that eeg and data shouldn't be added to this file.

That's it, create a new project and you are ready to use the new function!

## Add a processing function
Every processing function must have at the end of their inputs EEG and data, so when processing runs, after all the custom parameters, the EEG and data will be passed. EEG contains the EEG signals and data contains a lot of information. If one function depends on another, you can pass the information through data. Every processing function **must** return EEG and data so it can be chained to the another one. The name should start with w_ so it is easy to identify when the function is ready to chain.

`function [eeg, data] = w_new_processing_function(param_1, param_2, param_3, eeg, data)`

After the function is created, it **must** be saved at /processing

Finally, it has to be added at /processing/functions.txt as a new line with the following format:

`w_new_processing_function| param_1= default value for param_1| param_2| param_3=foo`

Note that eeg and data shouldn't be added to this file.

That's it, create a new project and you are ready to use the new function!