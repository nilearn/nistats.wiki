# New API Proposal

## Roadmap

### Stage 1
+ FirstLevelModel object, might lead to a general GLM methods check (To serve FirstLevelModel and SecondLevelModel. Likely nothing important to modify). Fix memory issues. Parallelize GLM estimation
+ SecondLevelModel object
+ Create simple example for first level and second level analysis.
+ Bids utils as in dataset utils. Handle dataset dictionary to be passed to FirstLevelModel instead of directly specifying images, paradigms and covariates. Should be able to pass dataset to FirstLevelModel as **dataset.
+ Host some bids preprocessed partial datasets for examples? So the main dataset is downloaded from openfmri and the extra preprocessed files from our hosted link?
+ Create summary() method for FirstLevelModel and SecondLevelModel

### Stage 2
+ Model formula utils
+ Contrast formula and definition dictionary utils
+ Persistence implementation (Still requires more discussion)
+ Create webpage tutorial and improve documentation. Sphinx?

### Stage 3
+ Non parametric implementation in SecondLevelModel
+ Create simple example non parametric second level. Add documentation to webpage.
+ Non parametric implementation in FirstLevelModel
+ Create simple example non parametric first level. Add documentation to webpage.
+ Handle memory in GLM, avoid possible issues with F test computation.

###General Notes
+ Persistence is translated into two questions, shall we do it? and is there a canonical way of doing it? likely bids inspired?
+ Contrast name specification should be optional. Contrast definition should be explicit and maybe passed as a list in a contrast_def arg to the compute_contrasts method.
+ Find an appropriate name for "regressors of interest" like "main and time" when constructing contrasts with the contrast utils.
+ Model formulas should agree with R and statmodels notation. Important to check how to handle categorical variables and F tests in the syntax.
+ Noise model and intercept not included in formulas?

## Simple example.

Only learn two objects: first-level and second-level models.  
Compatible with bids v 1.0 - Preprocessed Bold and covariates in derivatives folder following conventions

We set up a first level model specification. Set up GLM and design matrix parameters. One model per task

`design_matrix_glm_kwargs = {'hrf_model': 'canonical', 'drift_model': 'cosine',`  
`                            'low_pass': None, 'high_pass': None, 'noise_model': 'ar1'}`

The model specification could include model formula to know what events to extract from paradigm.
Noise and intercept are not specified in formula.

`model_formula = 'y = cond1 + cond2 + cond3'`  
`first_level = FirstLevelModel(name='task_id', formula=model_formula, mask_img=None, n_jobs=n_proc,`  
`                             **dict(design_matrix_glm_kwargs,))`

The first_level specs can be saved. Could also lead to analysis standards.

`first_level.save(firstlevel_path)`

dataset['subject_id'] and dataset['task_id'] specify list of task and subjects (strings)

`dataset = load_bids_dataset(bids_path)`

Creates design matrix and run glm

`first_level.fit(dataset)`

Alternatively, this could be done in a more low-level fashion

`first_level.fit(paradigms, epi_imgs, confounds)`

Easy to implement reports for each subject or summary statmodels style.

`glm_report(first_level)`  
`print first_level.summary()`

We pass contrast formula such that condition names or
previous contrast names get replaced by their respective contrast numpy array
and the formula is interpreted as a python command.

`first_level.compute_contrast('contrast_1', 'cond1 - cond2')`

Derivatives are handled automatically. We select combinations of main regressors and derivatives.
Regressors can be ['main', 'time', 'dispersion', 'main and time', 'main and time and dispersion']. 'main' by default

`first_level.compute_contrast('contrast_2', '0.5 * cond3 + 0.5 * cond4', regressors='time')`

Previous contrasts can be used directly to compute new contrasts

`first_level.compute_contrast('contrast_3', 'contrast_1 - contrast_2')`

can signal f tests with np.vstack

`first_level.compute_contrast('motion_test', 'np.vstack(m1, m2, m3, m4, m5, m6)')`

save everything that can be saved, including now contrast definitions.

`first_level.save()`  
`contrast_list = first_level.get_contrast_definition()`

Contrast computation takes place as needed.  
There was no need to add individual conditions as contrast definitions.  
Can get any contrast output.

`first_level.compute_contrast(contrasts='cond1', output=['effects', 'variance'])`
`first_level.compute_contrast(contrasts='contrast1', output=['effects', 'variance'])`  
`first_level.compute_contrast(contrasts='all', output=['stat', 'p_value'],`  
`                            non_parametric=True)`

For second level model. Maybe there is a second level confounds file. Like participants.tsv in a bids dataset
Like participants_confounds.json. Second level mask already in bids dataset derivatives folder.

`model_formula = 'y = contrast + age + IQ'`  
`second_level = SecondLevelModel('task_id', formula=model_formula,`  
`                                type='random effects',`  
`                                mask_img=None, n_jobs=n_proc,`  
`                                **kwargs)`

Save what can be saved  
`second_level.save(second_level_path)`

`second_level.fit(first_level, second_level_covariates)`

Save what can be saved  
`second_level.save(second_level_path)`

Reuse first level definition of contrasts.

`second_level.compute_contrast(contrast='contrast_id * intercept',`
`                              output=['stat', 'p_value'])`
`second_level.compute_contrast(contrast='contrast_id * age',`
`                              output=['stat', 'p_value'])`

`glm_report(secondlevel)`  
`print secondlevel.summary()`

## To open and interact again easily in an ipython console afterwards

`firstlevel = FirstLevelModels().fit(firstlevel_path)`  
`secondlevel = SecondLevelModel().fit(secondlevel_path)`


## More complex example/functionality

Need to load dataset files manually

`dataset = manual_dataset()`  
`dataset.add_preprocessed_data('some_subject_id', 'some_task_id',`  
`                              'some_run_id', prep_path)`  
`dataset.add_confound_regressors('some_subject_id', 'some_task_id',`  
`                                'some_run_id', confound_path)`

Preprocess paradigm

`paradigm = dataset.get_paradigm('some_subject_id', 'some_task_id',`  
`                                'some_run_id')`  
`new_paradigm = user_function_modify_paradigm(paradigm, **other_stuff)`  
`dataset.set_paradigm('some_subject_id', 'some_task_id', 'some_run_id',`  
`                     new_paradigm)`

model spec provided from json file

`firstlevel = FirstLevelModels('task_id', spec='path_to_file.json')`
`firstlevel.fit(dataset)`
`firstlevel.fit(paradigms, epi_imgs, confounds)`

For a model exception in a particular subject, simply create a new model.

`design_matrix_kwargs['drift_model'] = 'polynomial'`  
`glm_kwargs['high_pass'] = 128`  
`firstlevel_exception = FirstLevelModels(`  
`    **dict(design_matrix_kwargs, glm_kwargs))`

`reduced_dataset = dataset.mask_subjects(subjects_mask)`  
`first_level.fit(reduced_dataset)`

Utilities exist to generate certain type of common but tedious contrasts.  
For example factorial design for main effects and interactions.

`design = {'Factor1': ['cond1', 'cond2'], 'Factor2': ['cond1', 'cond2']}`  
`for name, weights in utils.factorial_design_contrasts(design, firstlevel):`  
`    firstlevel.compute_contrast(name, weights)`

Or the user wants to provide bizarre contrasts previously constructed.  
Then it will be the problem of the user to check that the vector size matches  
the current design. Can do firstlevel.get_design_matrix(...) to help himself.  

`for name, weights in user_provided_contrasts:`  
`    firstlevel.compute_contrast('some_task_id', name, weights)`

Can specify contrasts unique to some subject

`firstlevel.compute_contrast('specific_subject_contrast', 'x1 - x2',`
`                            subject='some_subject_id')`

Might be useful to get inverse contrast? , maybe other common cases options?

`firstlevel.compute_contrast(contrasts='all', output=['z_stat'], inverse=True)`

Computations can be cached or saved
Cached and saved computations are given by default instead of recomputing

`firstlevel.compute_cache_dir(cache_path)  # current directory by default`  
`firstlevel.compute_contrast(contrasts=['contrast1', 'contrast2'],`  
`                            output=['permutation_test_clusters'], cache=True)`  
`firstlevel.compute_contrast(contrasts='all', output=['stat', 'p_value'],`  
`                            write_dir=firstlevel_path)`

Can also force recomputation

`firstlevel.compute_contrast(contrasts='all', output=['stat', 'p_value'],`  
`                            write_dir=firstlevel_path, use_cache=False)`

Second level analysis handles exceptions my receiving multiple models. Models include subjects id to match in covariates file

`second_level.fit([first_level1, first_level2, first_level3],`  
`                 second_level_covariates)`

secondlevel.fit(firstlevel, seond_level_design_matrix, n_jobs=n_proc)
secondlevel.save()

Cases like permutation testing are directly implemented in the second level object as output options.

`secondlevel.compute_contrast(contrasts=['contrast1', 'contrast2'],`
`                             output=['permutation_test_clusters'])`