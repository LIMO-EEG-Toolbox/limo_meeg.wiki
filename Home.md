# **Tutorial**

Details on the different functions and usage can be found on the [wiki pages here](https://github.com/LIMO-EEG-Toolbox/limo_tools/wiki) while this is a step by step tutorial.

_Important notice_

Whatever you display using LIMO, all the variables are returned in the workspace. For instance, if you plot all channels vs time (ERP results), then the raw statistical map and the significance mask are returned. If you plot a time course, that time course with confidence interval is returned, etc. 

## Getting started

The tutorial is using [Wakeman and Henson (2015)](https://www.nature.com/articles/sdata20151) face data. In short, famous, unfamiliar and scrambled faces were presented, and repeated immediately or later. Subjects had to do a judgment task orthogonal to the design to keep them engaged. The EEG channels were extracted and preprocessed. Data can be found here (to do).

This tutorial assumes you are using the lastest [EEGLAB](https://github.com/sccn/eeglab) version that uses [STUDY](https://sccn.ucsd.edu/wiki/Chapter_02:_STUDY_Creation) to link with [LIMO tools](https://github.com/LIMO-EEG-Toolbox/limo_tools).

## Tutorial pages

1. **[EEGLAB STUDY factorial design](https://github.com/LIMO-EEG-Toolbox/limo_meeg/wiki/1---EEGLAB-STUDY---factorial-design)**: set-up the STUDY and the factorial design (Faces x Repetition), precompute your measure of interest, and run LIMO tools to get each subject analyzed.
2. **[Repeated Measures ANOVA](https://github.com/LIMO-EEG-Toolbox/limo_meeg/wiki/2---Repeated-Measures-ANOVA)**: take the subjects [GLM](https://en.wikipedia.org/wiki/General_linear_model) parameter estimates to set-up the 3 (Faces) x 3 (Repetition) Repeated measures ANOVA and plot results.
3. **[Post hoc contrasts for Repeated Measures ANOVA](https://github.com/LIMO-EEG-Toolbox/limo_meeg/wiki/3---Post-hoc-contrasts-for-Repeated-Measures-ANOVA)**: run post-hoc tests to compare conditions 
4. **[Make Averages reflecting your analysis](https://github.com/LIMO-EEG-Toolbox/limo_meeg/wiki/4-Make-Averages-reflecting-your-analysis)**: Make additional plots to reflect the initial data 
5. **[EEGLAB STUDY Revised: using contrasts](https://github.com/LIMO-EEG-Toolbox/limo_meeg/wiki/5-EEGLAB-STUDY-Revised:-using-contrasts)**: what if you want to discard the repetition factor? making two new designs with contrasts - faces only or faces vs scrambled.
6. **[ANOVA for one factor vs One sample t-test on contrasts](https://github.com/LIMO-EEG-Toolbox/limo_meeg/wiki/6-ANOVA-for-one-factor-vs-One-sample-t-test-on-contrasts)**: testing two 2nd level analysis for the same question (faces different from faces)
7. ****[EEGLAB STUDY Revised again: categorical and continuous variables](https://github.com/LIMO-EEG-Toolbox/limo_meeg/wiki/7-EEGLAB-STUDY-Revised-again:-categorical-and-continuous-variables)****: Let's look at the repetition factor as a measure of distance.

 