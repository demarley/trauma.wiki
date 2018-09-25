This page describes the training procedure for the track-muon correlator.  
Follow these instructions to replicate the training procedure for any myriad of reasons (different physics objects, definitions, working points, samples, etc.).

## Training

The actual training of the NN is performed in a python environment outside of CMSSW using the pacakges Asimov + HEP Plotter.   
The uproot package loads information from the ROOT file, prepared in `miniAna`,
into a Pandas dataframe that is then easily used in the framework.

Scripts | Description
------- | -----------
`python/runAsimov.py`  | Steering script that determines what options are set and runs the training
`python/plotlabels.py` | Labels (colors and binning) for samples and variables
`config/mltrauma.txt`  | Configuration text file that describes options for training

The relevant Asimov classes are called to perform all the training and plotting.  
More details on the training procedure are available in that 
[repository](https://github.com/demarley/asimov).

## Configuration

A single text file is used to set options for the machine learning procedure.  This helps to quickly prototype different configurations without having to modify python classes.

Configuration | Description
------------- | -----------
runTraining   | Boolean to run training
runInference  | Boolean to run inference
hep_data      | Path to location of physics data (ROOT file) to be used for training
treename      | TTree name in ROOT file to access
output_path   | Path to store the output
nHiddenLayers | Number of hidden layers in network
nNodes        | Number of nodes per layer (comma-separated list for each layer, or 1 value for all layers)
epochs        | Number of epochs for training
batch_size    | Number of elements to consider per batch
loss          | Loss function in the training
activation    | Activation function(s) (use comma-separated list to define different functions per layer)
optimizer     | Which optimizer to use (adam, sgd, etc.)
metrics       | Metrics to consider for performance in training
init          | Initialization of weights
output_dim    | Number of output dimensions (use `1` for binary classification)
nEntries      | *TBA* Number of entries to process (use `-1` to run All entries
verbose       | Level to set how much output to print to terminal ("DEBUG","INFO","WARNING","ERROR")
features      | Comma-separated list of features to use in the training/inference

Asimov will load these options and configure the network, setup the training, and prepare plots necessary to understand the performance of the neural network.  
The arguments in your running script, e.g., `python/runAsimov.py`, will dictate when to complete these steps.

# Questions or Comments

For more information please submit an issue or PR.