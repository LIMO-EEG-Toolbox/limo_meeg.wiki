# **Tutorial**

Details on the different functions and usage can be found on the [wiki pages here](https://github.com/LIMO-EEG-Toolbox/limo_tools/wiki) while this is a step by step tutorial.

_Important notice_

Whatever you display using LIMO plotting functions, all the variables are returned in the Matlab workspace. For instance, if you plot all channels vs time (ERP results), then the raw statistical map and the significance mask are returned. If you plot a time course, that time course with confidence interval is returned, etc. You may type "who" on the Matlab command line to see these variables.

## Getting started

The tutorial is using [Wakeman and Henson (2015)](https://www.nature.com/articles/sdata20151) face data. In short, famous, unfamiliar and scrambled faces were presented, and repeated immediately or later. Subjects had to do a judgment task orthogonal to the design to keep them engaged. The EEG channels were extracted and preprocessed. [DOWNLOAD THE DATA FOR THIS TUTORIAL HERE](https://openneuro.org/datasets/ds002718/versions/1.0.2) in BIDS format.

This tutorial assumes you are using the latest [EEGLAB](https://github.com/sccn/eeglab) version (2020.0 or later) that uses [STUDY](https://sccn.ucsd.edu/wiki/Chapter_02:_STUDY_Creation) to link with [LIMO tools](https://github.com/LIMO-EEG-Toolbox/limo_tools).

## Tutorial pages

The tutorial is split into 4 main sections (see also tab on the right for direct access to subsections)
- [Preprocessing - STUDY integration](https://github.com/LIMO-EEG-Toolbox/limo_meeg/wiki/1.-Preprocessing)
- [Within Subject Categorical Designs](https://github.com/LIMO-EEG-Toolbox/limo_meeg/wiki/2.-Within-Subject-Categorical-Designs)
- [Between subject designs](https://github.com/LIMO-EEG-Toolbox/limo_meeg/wiki/Between-Subjects-Categorical-Designs)
- [Design that includes continuous regressors at the 1st and/or 2nd level](https://github.com/LIMO-EEG-Toolbox/limo_meeg/wiki/Designs-with-Continuous-variables)


 