The production and analysis of flat ntuples is described here.

## production

First, the framework requires converting EDM inputs into flat ntuples.  
This is accomplished in the `production` directory.

Using CMSSW, data is loaded from the input EDM files and written to a flat ntuples using a few classes/scripts:

File | Description
---- | -----------
`plugins/EventSaverFlatNtuple.cxx` | Loads data from input EDM file and writes specific information to flat ntuples
`test/trauma.py` | CMSSW configuration file that loads necessary modules and sets the path

At the moment, a limited set of information is written to the output ntuple due to the current requirements and known access to information.

To add information to the output ntuple, `EventSaverFlatNtuple` would need to be modified in the `beginJob()` function (to create the branches you want) and in the `analyze(...)` function (to set the values for the TTree).  
`trauma.py` will allow you to set different configurations and load different sequences.  You can modify the `EventSaverFlatNtuple` setup using the `process.tree = cms.EDAnalyzer("EventSaverFlatNtuple",...` options.

## miniAna

Using the CMSSW and C++ environment, trauma is used to prepare flat ntuples specifically for training from the flat ntuples generated in `production`.  
This is accomplished in the `miniAna` directory.  
(Ultimately, the flat ntuples from C++ framework are passed 
into the python framework using [uproot](https://github.com/scikit-hep/uproot).)

Trauma builds the `Event` for each entry in the ROOT file.
Physics objects are defined as structs within the framework (`miniAna/interface/physicsObjects.h`).
The `Event` object is passed to other classes (`histogrammer`, `eventSelection`, etc.) that need information from the event.  

**DESIGN PHILOSOPHY**: Classes that use information from the event to generate new information, e.g., kinematic reconstruction, should be called from the `Event` class.  To achieve this, pass the external classes structs of necessary information, then return the new object back to the `Event` class.  Thus, users can access all 'event-level' information from the `Event` class and do not need to instantiate extra tools in running macros.

Running macros, to perform the event loop, are stored in the `bin/` directory.  
These macros outline the basic setup of the configuration, file loop, TTree loop (if necessary), and event loop.  
The event selection and information for output files are also declared in this script.

Before running, confirm the options in `config/training.txt` (or your custom configuration file) are appropriate!  
To execute the framework:

```shell
$ source setup.csh
$ training config/training.txt
```

### Analysis Flow

1. The steering macro (see `bin/`) first initializes and sets the configurations
    - Declare settings/objects that are 'global' to all files being processed
2. File loop
    - Prepare output that is file-specific
        - Initialize output file, cutflow histograms, efficiencies, etc.
3. TTree loop (for input files that have physics information in multiple TTrees)
    - Declare objects that are 'global' to all events in the tree:
        - `Event` object
        - output ttree
        - histograms & efficiencies
4. Event Loop
    - Build the `Event` object
    - Apply a selection(s), if desired
    - Save information to TTree & histograms

Different classes are used to achieve this workflow, 
and each one can be modified or extended by the user 
(inherit from these classes to build your own!).

#### Classes

Class     | About
--------- | ---------
configuration  | Class that contains all information for organization.  Multiple functions that return basic information as well
Event          | Class that contains all of the information from the event -> loads information from TTree and re-organizes information into structs & functions, calculates weights, etc.
eventSelection | Class to apply custom event selection (defined by user)
histogrammer   | Class for generating & saving histograms (interface between TH1/TH2 and trauma)
tools          | Collection of functions for doing simple tasks common to different aspects of trauma
truthMatching  | Class for determining the matching between truth and reconstructed objects
deepLearning   | Class for calculating features and performing inference
deepLearning   | Class for handling the training/inference for machine learning tasks.  The training aspect only prepares inputs as it is assumed training is done in a python environment.
miniTree       | Class used exclusively for generating flat ntuples that are used in machine learning contexts

Additional miscellaneous functions are stored in `tools` to access across the framework.

If you add directories to the framework, ensure they will be compiled by checking `BuildFile.xml` and `bin/BuildFile.xml`.  
If there are issues, it may be necessary to clean the directory and re-compile everything: `scram b clean`

It is also possible to submit batch jobs using the script `python/submitBatchJobs.py` with the text file `batch.txt`.  For more information, please see the wiki page for batch jobs.