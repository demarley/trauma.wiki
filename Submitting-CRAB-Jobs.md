To generate flat ntuples from EDM files, CRAB jobs are necessary to have adequate computing resources.
The `production` directory of trauma is used to submit CRAB jobs.

A single script `crab-submit.py`, [here](https://github.com/demarley/trauma/blob/master/production/test/crab-submit.py), contains all the necessary information.
Multiple CRAB jobs can be submitted in one execution, only a few pieces of information need to be modified:

- Input text file with list of samples to process (see below)
- CMSSW config file: Argument `config.JobType.psetName` in `crab-submit.py`
- Output directory: Argument `config.Data.outLFNDirBase` in `crab-submit.py`
- Output storage site: Argument `config.Site.storageSite` in `crab-submit.py`

To run:
```
python crab-submit.py <textfile>
```
where `textfile` is a text file that contains the datasets to process (1 per line).  
Note that this should be structured as:  
`nopu /SingleMu_FlatPt-2to100/PhaseIIFall17D-L1TnoPU_93X_upgrade2023_realistic_v5-v1/GEN-SIM-DIGI-RAW`  
so that there is a 'nickname' (`nopu`) and then the primary dataset (`/SingleMu...`).  
The nickname is [used](https://github.com/demarley/trauma/blob/master/production/test/crab-submit.py#L51)
to define a CRAB directory to avoid over-writing other jobs.
See [this](https://github.com/demarley/trauma/blob/master/production/test/crab-singlemuon.txt) file for an example.

You can monitor the CRAB jobs with `crab status <directory>`.