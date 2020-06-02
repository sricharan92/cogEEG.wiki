There are a few toolboxes that are required by this pipeline: 
1. Fieldtrip toolBox (Latest version preferred)
2. NoiseTools (Latest version)

The absolute paths for these need to be set to the variables 'ftPath', 'ntPath'. 

Please set important variables in `preprocessing.m` eg: 'subjects', 'orig_fs', 'resample_fs', 'events_req', 'trial_end', 'bp_freq' ... 

Importantly, please set 'homeDir' as well. This is the directory which should have the raw data in '/Raw/'

## Structuring Raw Data

The structure of data inside this should be
```
- Raw
-- subjectXX
---- Task (if you have many tasks per subject) OR this could be the last level
------ if Task, this will be the last level
```
In the last level, the raw data files exist. This pipeline currently works for `*.mff` files. 
The directory structure
## Current order of steps

### EGI

* Load the data
* Divide the data