# MASH-sm-FRET 

**MASH-sm-FRET** (**M**ultifunctional **A**nalysis **S**oftware for **H**eterogeneous **sm-FRET** data ) is a MATLAB-based software designed for the processing and analysis of single molecule FRET (sm-FRET) videos and trajectories with the purpose of characterizing thermodynamically the system under study. MASH can also be used to process data out of other experiments that require the analysis of single molecule images and/or of trajectories. It covers the entire workflow from movie processing to histogram and dwell time analysis.

## Table of Contents
1. [Installation](#install)
1. [MASH workflow](#mash-workflow)
1. [Simulation tool](#introduction)
1. [Movie processing](#paragraph1)
1. [Trace processing](#subparagraph1)    
1. [Histogram analysis](#paragraph2)
1. [Transition analysis](#paragraph3)

## Installation <a name="install"></a>

Download the folder "MASH-FRET" into the directory of your choice. Then within MATLAB go to file >> Set path... and add the directory containing "MASH-FRET" to the list (if it isn't already). That's it.

## MASH workflow <a name="mash-workflow"></a>

The graphical user interface (GUI) is organized into five tabs:

### [Simulation](Simulation-Tool)<a name="simulation"></a>

SMVs and trajectories are created from setup- and molecule-specific parameters.

### [Movie processing](Movie-processing) <a name="movie-proc"></a>

Input single molecule videos (SMVs) are treated in order to localize single spots and build the corresponding intensity trajectories.

### [Trace processing](Trace-Processing) <a name="trace-proc"></a>

Input intensity trajectories are manually selected and corrected from cross-talks, quantum yield variations and background intensities prior being converted into FRET trajectories and discretized.

### [Histogram analysis](Histogram-Analysis) <a name="hist-proc"></a>

Input trajectories are used to build fluorescence intensity and FRET distributions that are subsequently subjected to statistical treatment to identify the overall FRET states and quantify the state populations.

### [Dwell time and Transition analysis](Transition-analysis) <a name="dT-proc"></a>

Input discretized trajectories are reported into a transition density plot (TDP) which is subsequently subjected to statistical treatment to identify the overall FRET states and the state transition rates.

### Output-file structure 
