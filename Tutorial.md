# Tutorial
## Execute functions to an existing .set and save it into a project.
1. Create a new folder for the case of study.

1. Open the toolbox and save it to this folder

1. This project is able to load files with .set extension. Just load the .set file which is going to be studied.

1. Add the preprocessing functions and select the channels which are going to be processed. You can plot scroll in the preprocessing menu or view the channel's spectrum and map.

1. Choose the epoching function which will be used and select it's parameters clicking on 'Edit_params'

1. Add the processing function that will be required. It is possible to filter by epochs adding an epoch filter (once preprocessing and epoching has run). You can add as many filters as you want, the original epochs won't be lost.

1. Run processing: Everything will be executed.

## Add a preprocessing function
Every preprocessing function must have at the end of their inputs EEG and data, so when preprocessing runs, after all the custom parameters, the EEG and data will be passed. EEG contains the EEG signals and data contains a los of information. If one function depends on another, you can pass the information through data. Every preprocessing function **must** return EEG and data so it can be chained to the another one. The name should start with w_ so it is easy to identify when the function is ready to chain.

`function [eeg, data] = w_new_preprocessing_function(param_1, param_2, param_3, eeg, data)`

After the function is created, it **must** me saved at /preprocessing

Finally, it has to be added at /preprocessing/functions.txt as a new line with the following format:

`w_new_preprocessing_function| param_1= default value for param_1| param_2| param_3=foo`

Note that eeg and data shouldn't be added to this file.

That's it, create a new project and you are ready to use the new function!

## Add an epoching function
Every epoching function must have at the end of their inputs EEG and data, because when epoching runs EEG and data will be passed. EEG contains the EEG signals and data contains a los of information. The epoching function **must** return EEG and data so it can be chained to the processing functions later on. The name should start with w_ so it is easy to identify when the function is ready to chain.

`function [eeg, data] = w_new_epoching_function(param_1, param_2, param_3, eeg, data)`

After the function is created, it **must** me saved at /epoching

Finally, it has to be added at /epoching/functions.txt as a new line with the following format:

`w_neepochching_function| param_1= default value for param_1| param_2| param_3=foo`

Note that eeg and data shouldn't be added to this file.

That's it, create a new project and you are ready to use the new function!

## Add a preprocessing function
Every processing function must have at the end of their inputs EEG and data, so when processing runs, after all the custom parameters, the EEG and data will be passed. EEG contains the EEG signals and data contains a los of information. If one function depends on another, you can pass the information through data. Every processing function **must** return EEG and data so it can be chained to the another one. The name should start with w_ so it is easy to identify when the function is ready to chain.

`function [eeg, data] = w_new_processing_function(param_1, param_2, param_3, eeg, data)`

After the function is created, it **must** me saved at /processing

Finally, it has to be added at /processing/functions.txt as a new line with the following format:

`w_new_processing_function| param_1= default value for param_1| param_2| param_3=foo`

Note that eeg and data shouldn't be added to this file.

That's it, create a new project and you are ready to use the new function!