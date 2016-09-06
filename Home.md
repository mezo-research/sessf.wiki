**SESSF Github Wiki: Automation for Stock Assessment**

This Github repository hosts a number of R scripts designed to improve the repeatability and utility of assessment models and associated analyses used for stock assessment of key SESSF fisheries. 

The scripts described here are written for use with Stock Synthesis 3 (SS3, tested on Version 3.24U) and with the R package `r4ss`, version 1.23.5, which can be downloaded from the `r4ss` Github site: https://github.com/r4ss/r4ss. Scripts have been written and tested for use with SESSF stock assessments, with specific examples given using a 2015 example model for Jackass Morwong. The model used is not a real base-case model, nor a model used for assessment, it serves only as an example for using the R scripts described here. 

Three scripts, namely, `SS_Outputs.R`, `SS_LikeProf.R`, and `SS_Retro.R`, are currently described on this Github repository. The folder `Morwong` contains an example base-case model, `BC`, and subsequent models with changes to, or additional analyses using, the base-case model. Each extra model folder is named with the format `BC_Name`. Each model folder contains a set of SS3 model files, as well as a number of batch files that can be used in Windows systems as follows:

* The `clean.bat` file can be used to remove SS output files that are not required to view key model results.
* The `output_clean.bat` file can be used to remove the `plots`, `tables`, and `compare` folders that are created using `SS_Outputs.R`.
* The `ss3run.bat` file can be used to run SS from some other location on your machine. This removes the need to save a copy of `ss3.exe` in each model folder. To use this feature, be sure to change the command within the batch file that specifies the location of SS3 to be applicable to your local setup.
* Alternatively, SS can be run from within any particular model folder, by placing a copy of `ss3.exe` within.

Each R script should be run separately, and preferably in new R working sessions. The main working directory (`folder`) is set as an object at the top of each R script and should be set first by a new user in each case.