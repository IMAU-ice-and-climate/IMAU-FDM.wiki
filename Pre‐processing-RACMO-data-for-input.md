# Introduction to pre-processing

The scripts to pre-process 3-hourly RACMO data into files that can be used as input are in `IMAU-FDM/init` ([link](https://github.com/IMAU-ice-and-climate/IMAU-FDM/tree/main/init)). Currently these are separated by domain (`FGRN055_era055` and `ANT27`) but this is being updated.  

# Pre-processing file structure

The structure of the pre-processing expects one directory that includes the raw RACMO output (`raw`) and where the processed output will be stored (`input`), along with folders for the logfiles (`logfiles`) and processing steps (`process-RACMO`).

```
|- base_dir
	|- input
		|- averages
		|- timeseries
	|- logfiles
		|- process-RACMO
	|- process-RACMO
		|- jobs
		|- years
	|- raw
		|- historical
		(|- future)
```

# Pre-processing steps

0. *Most* filepaths and settings (e.g., start and end years) are set in `run_sc_job.sc`. Filepaths to the raw RACMO data and the prefixes for those files need to be set in `makeFDMyears_FGRN055` (see below).
1. Decadal files for each variable are divided into years using `makeFDMyears_FGRN055` and `all_makeFDMyears_FGRN055`.
2. The years are then split into longitudinal strips, and then a timeseries from all years are stitched together for each variable in `makeFDMfiles_FGRN055` and `all_makeFDMfiles_FGRN055`.
3. Averages from the timeseries for the given period in `makeFDMaveragess_FGRN055` and `all_makeFDMaverages_FGRN055.

In the `all_*` files, the job name, variable list, and script name (see below) are set, and `run_sc_job` is called for each variable in the list.

All `all_*` files call `run_sc_job.sc`, which sets paths, settings, creates and writes the jobfile with the given SLURM batch instructions, and submits the job. 

The `make*` files are the work is done.