This page describes the training procedure for the track-muon correlator.  
Follow these instructions to replicate the training procedure for any myriad of reasons (different physics objects, definitions, working points, samples, etc.).

## Training

The actual training of the NN is performed in a python environment outside of CMSSW using the pacakges Asimov + HEP Plotter.   
The uproot package loads information from the ROOT file, prepared in `miniAna`,
into a Pandas dataframe that is then easily used in the framework.

Scripts | Description
------- | -----------
`python/runAsimov.py`  | Steering script that determines what options are set and what order to call the functions.
`python/plotlabels.py` | Labels (colors and binning) for samples and variables


The relevant Asimov classes are called to perform all the training and plotting.

# Questions or Comments

For more information please submit an issue or PR.