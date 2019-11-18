# **Tutorial**

Details on the different functions and usage can be found on the [wiki pages here](https://github.com/LIMO-EEG-Toolbox/limo_tools/wiki) while this is a step by step tutorial.

_Important notice_

Whatever you display using LIMO, all the variables are returned in the workspace. For instance, if you plot all channels vs time (ERP results), then the raw statistical map and the significance mask are returned. If you plot a time course, that time course with confidence interval is returned, etc. 

## Getting started

The tutorial is using [Wakeman and Henson (2015)](https://www.nature.com/articles/sdata20151) face data. The EEG channels were extracted and preprocessed. Data can be found here (to do).

This tutorial assumes you are using the lastest [EEGLAB](https://github.com/sccn/eeglab) version that uses [STUDY](https://sccn.ucsd.edu/wiki/Chapter_02:_STUDY_Creation) to link with LIMO tools.

## Making the EEGLAB STUDY



 