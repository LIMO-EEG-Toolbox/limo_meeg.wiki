In the between subjects’ ANOVA with repeated factor, we artificially split subjects by into young and old subjects. Such post-hoc splitting is not recommended and typically create spurious results. Instead, we could test how much age influences face perception. For this, we will use the contrast faces vs scrambled computed previously in the one sample t-test. Note that linearity means the data equal the sum of regressors scaled, and normality of residuals is necessary for valid inference, not that regressors need to have some special shape, so here we will use age and age^2. 

You can either create the age variable from the participants.tsv file, or we can load values from STUDY (which read the participants.tsv during data import). Don’t worry about the missing values, LIMO will simply remove those subjects for which there are no values.  

In command window type:  
`age_regressor = cell2mat(arrayfun(@(x) [x.age;x.age^2],STUDY.datasetinfo,'UniformOutput',false))';`  
`save('age_regressor.mat','age_regressor')`  



