The production and analysis of flat ntuples is described here.

## production

Convert EDM inputs into flat ntuples.

## miniAna

Processing flat ntuples to prepare inputs for machine learning.

## Ntuple Production

Using the CMSSW and C++ environment, trauma is used to prepare ntuples specifically for training.
(The flat ntuples from C++ framework are passed 
into the python framework using [uproot](https://github.com/scikit-hep/uproot).)

The two languages are used because of the tools available in their respective ecosystems: 
C++ (speed, ROOT libraries) & Python (advanced ML tools).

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

#### Standard classes:

Class     | About
--------- | ---------
configuration  | Class that contains all information for organization.  Multiple functions that return basic information as well
Event          | Class that contains all of the information from the event -> loads information from TTree and re-organizes information into structs & functions, calculates weights, etc.
eventSelection | Class to apply custom event selection (defined by user)
histogrammer  | Class for generating histograms (interface between TH1/TH2 and CyMiniAna)
tools          | Collection of functions for doing simple tasks common to different aspects of CyMiniAna
truthMatching  | Class for determining the matching between truth and reconstructed objects
deepLearning   | Class for calculating features and performing inference

Additional miscellaneous functions are stored in `tools` to access across the framework.