Trauma supports batch job submission in `miniAna` through a collection of python scripts/classes and text files.  
The framework is specifically tailored for submitting batch jobs at the LPC.

Per [this](https://uscms.org/uscms_at_work/computing/setup/batch_systems.shtml#condor_good_ex2) 
recommendation, the CMSSW repository is uploaded to EOS as a tarball.  
Then, the batch job retrieves the tarball, unpacks it, and runs the framework.

## Scripts

File | About
---- | -----
`python/submitBatchJobs.py`       | Steering script for submitting batch jobs
`python/batch/batchSubmission.py` | Class that contains information for generating condor & shell scripts, submitting batch jobs
`python/batch/batchScripts.py`    | Templates for condor and shell scripts
`config/batch.txt`                | Configuration file for batch jobs (this is just an example, user can write their own)
`config/tarCMSSW.sh`              | Shell script used to tar the CMSSW directory for submitting batch jobs

## Procedure

1. commit all code & push any necessary changes
2. Open the tar script (`config/tarCMSSW.sh`) and ensure the arguments are correct, e.g., `eos_path`. 
3. Copy the tar script to `$CMSSW_BASE/..` (one directory above the CMSSW release)
4. execute `source tarCMSSW.sh` to tar the CMSSW directory & upload it to EOS
    - During this step watch the verbose output of the tarball being created to catch if any large and unnecessary files are being included!  If there is extra material, either delete it or exclude that path from the tar process.
5. Return to the goldilocks directory (`$CMSSW_BASE/src/Analysis/goldilocks`) and submit batch jobs via `python python/submitBatchJobs.py config/batch.txt`

## Configuration
The configuration requires a certain set of arguments be defined to successfully submit batch jobs.  
Here is an example configuration file (`config/batch.txt`):

```
eos_path /store/user/demarley/correlator/trauma/flatNtuples/singlemuon-pu140
subdir singlemuon-pu140
eos_tarball_path /store/user/demarley/correlator/trauma/flatNtuples/
date today
output_dir eos
username demarley
executable training
test False
submit True
verbose True
config config/training.txt
files config/listOfSingleMuon_PU140.txt
```

The different options are defined below.

Argument | Description
-------- | -----
date     | The date to be used in the EOS directory for saving the output.  Can be any arbitrary string. The default (`today`) uses the current day the jobs are submitted in the format `30Apr2018`.
output_dir | Output directory.  Only `eos` is supported for now.
eos_path   | Path to store the samples on LPC EOS.
subdir     | Subdirectory to place the batch files needed to monitor the jobs, e.g, log, error, out, etc.
eos_tarball_path | Where the tarball of trauma exists to use in batch job
files      | The flat ntuples to process into smaller flat ntuples for training.
username   | LPC username
executable | The executable you want to process (`training`)
test       | Boolean: If `True`, only one job will be submitted to batch, else all jobs will be submitted.
submit     | Boolean: If `True`, jobs will be submitted to batch, otherwise all batch scripts are prepared, but none are submitted.
verbose    | Lots of print statements -- recommended to be `True` so you can catch crashes.
config     | The configuration file you want to use with all proper options defined (see `config/training.txt`)

The configuration is processed using [utils.py](https://github.com/demarley/trauma/blob/master/miniAna/python/utils.py) 
which will read the file and store the `<arg> <value>` information in a dictionary
(some values are converted from `string` to `boolean`).  
Then, arguments define different attributes of the `batch/batchSubmission.py` class `BatchSubmission`.
In the `config` option, e.g., `config/training.txt`, the `output path` and `input file` arguments are not necessary, they will be overwritten by the options presented in the batch configuration file.