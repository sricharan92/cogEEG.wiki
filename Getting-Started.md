There are a few toolboxes that are required by this pipeline: 
1. Fieldtrip toolBox (Latest version preferred)
2. NoiseTools (Latest version)

The absolute paths for these need to be set to the variables 'ftPath', 'ntPath'. 

Please set important variables in `preprocessing.m` eg: 'subjects', 'orig_fs', 'resample_fs', 'events_req', 'bp_freq' ... 

Importantly, please set 'homeDir' as well. This is the directory which should have the raw data in '/Raw/'

## Structuring Raw Data

The structure of data inside this should be
```
- Raw
-- subjectXX
---- taskName (if you have many tasks per subject) OR this could be the last level
------ blockXX (if you don't have task, this will be right after subjectXX) 
```
In the last level, the raw data files exist. This pipeline currently works for `*.mff` files. The assumption with the folder hierarchy is that all `*.mff` files under blockXX are files from the same block and the trials from these will be concatenated while preprocessing. 

## Current order of steps

1. **Read and store events** : This step also lists events using `listEventsEGI.m` and converts all your events into the `127DIN` system for homogeneity. If you don't want to display events or convert them, change the flags `dispEvts` and `flag128` respectively in `create_blocks_filter_resample.m` 
2. **Downsample, filter and rereference the data** : This is done using fieldtrip functions `ft_resampledata` and `ft_preprocessing`
3. **Create and return `trl`** : Based on the events given by you, `trl` is created. Right now we handle giving two events elegantly but for one event, *we might have to use `cfg.prestim` and `cfg.poststim`*

The above two steps are performed by `create_blocks_filter_resample.m`

4. **Epoch the data** : The data is then epoched using `trl` and `ft_redefinetrial` for each mini-block (if a block broken down into many smaller blocks and saved) 
5. **Append the miniblocks for a block** : This is for experimenters who have run the task with data from 1 session chunked into smaller blocks for any reason. The data is now appended into one whole set of trials
6. **Finding bad elecs** : `nt_find_bad_channels` used for this. We apply bad channel rejection on the epoch-concatenated data across all the mini-blocks for a block. Sanchit does this for each mini-block separately.
7. **Jump artifacts temporarily removed** : This is only for a better ICA processing. Done using `ft_artifact_zvalue`. Presently, `partial` removal is not completely understood. It makes new trials!
8. **Apply ICA** : Apply ICA using `ft_componentanalysis` on the epoched data. It concatenates the epochs internally
9. **Visualize and Identify bad ICs** : Visualize, note down and label the bad ICs. This is done in `visualizeICAcomponents`
10. **Back project after removing bad ICs** : Use good channel data to get data after removing components. 
11. **Interpolate the bad electrodes** : This interpolation is done using `ft_channelrepair`. Right now we are doing spline interpolation. Can be changed any time. 
12. **Flagging and visual rejection** : Flag trials based on 2 measure -- Peak-to-peak amplitude, step artifact in 250 ms. If any of this is true for ANY electrode in a trial, the trial is flagged
13. **Visual inspection** : The flagged trials are then inspected using `ft_databrowser` and the trials noted from here will be completely removed. The remaining flagged trials will be partially removed i.e. the bad electrodes will be removed.  

## Issues

- After doing the ICA, we have dat and comp which have been concatenated for hte whole block. It's possible that the size of all this exceeds 2 GB and then we might have a problem
- Handling of 1 event with `cfg.prestim` and `cfg.poststim`
- What happens when there's no neighbors to interpolate from? What does `ft_channelrepair` do in this case? 

## Notes

- Be wary of the contents of the file `create_blocks_filter_resample.m`. This is where subject-specific handpicking of trials are hardcoded, for instance, in the case of missing triggers/trials