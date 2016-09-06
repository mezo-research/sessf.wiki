### General Batch Files (Windows)

* The `clean.bat` file can be used to remove SS output files that are not required to view key model results.
* The `output_clean.bat` file can be used to remove the `plots`, `tables`, and `compare` folders that are created using `SS_Outputs.R`.
* The `ss3run.bat` file can be used to run SS from some other location on your machine. This removes the need to save a copy of `ss3.exe` in each model folder. To use this feature, be sure to change the command within the batch file that specifies the location of SS3 to be applicable to your local setup.
* Alternatively, SS can be run from within any particular model folder, by placing a copy of `ss3.exe` within.

The three R scripts should be run separately, and preferably in new R working sessions. The main working directory (`folder`) is set as an object at the top of each R script and should be set first by a new user in each case.

<br>

### 1. SS Outputs

The `SS_Outputs.R` script is used to read in SS output files and create results summary tables, as well as folders of relevant plots using the `r4ss` package. Multiple models can be read in series, and comparison plots and tables can be generated on demand. The name of each model of interest (the name of each model's folder) should be assigned as a list to the `model_names` object. It is important that the base-case model be listed first for the purposes of producing model summary tables and comparison plots.

#### Instructions
The top section of the script requires a series of inputs from the user. Each required input is commented, so should be easy to follow. The TRUE/FALSE control section determines which options will be applied to which models:

1. `include`: specify for each model listed whether that model should be included for the collection of model outputs and creation of plots, and summary tables.
2. `compare`: specify for each model whether that model should be compared by way of comparison plots and tables. Any number of models can be compared, and the models compared can be a sub-set of the models listed in `include`. With this is mind, the script can be used, for example, to compare two models, without the need to adjust the entire list of models being examined. 
3. `hessian`: specify for each model whether that model includes uncertainty (hessian) calculations.
4. `forecast`: specify for each model whether or not forecasting was used (or, for example, if forecasting was turned on but is not required for output plots).
5. `show_plots`: specify for each model whether or not plots should be printed to screen.
6. `print_plots`: specify for each model whether or not plots should be printed to file. 

Printed plots are saved to a folder called `plots` in the relevant model folder, summary tables are saved to a folder called 'tables' in the base-case model folder, and comparisons plots and tables are saved to a folder called `compare`, which is created in the model folder of the last model selected for comparison.

#### Example
In the example presented, using the Morwong folder, three alternative models are examined. The first is the base-case model, listed first for the purposes of comparison plots and summary tables. The second model, `BC_EstM` is the base-case model, but with natural mortality *M* estimated rather than fixed. The third model, `BC_R3` is a retrospective model, where the model end year is three years less than the base-case model end year. 

In the example script presented, each model has been included for the purposes of collecting and creating model outputs. As such, each model folder contains a `plots` subfolder, and the base-case model contains summary tables in a `tables` folder with information for each of the three models listed. Additionally, the base-case model has been 'compared' to the `BC_EstM` model, thus the `BC_EstM` model folder contains both a `plots` and `compare` subfolder.  Any number of models can be compared; in each case, comparison plots and tables will be produced and saved to a folder created in the directory of the final model listed for comparison. 
 
<br>

### 2. SS Likelihood Profiling

The `SS_LikeProf.R` script is used to conduct likelihood profile analyses for specified SS model parameters. For each new likelihood profile, a new model folder is required. For the examples here, the naming convention of `BC_LPX` was used, where `BC_LP` means a likelihood profile on the base-case model, and `X` represents the parameter of interest being profiled. 

#### Instructions

1. Create a unique model folder for each parameter for which a likelihood profile is to be performed, name the folder following some convention, such as that suggested above. 
2. Include the minimum required SS files (`starter.ss`, `forecast.ss`, and the data and control files) **and** a copy of `ss3.exe`, in the new model folder. 
3. Change the starter file to include 'name_mod.ctl' instead of 'name.ctl' at the top.
4. Switch forecasting off in the forecast file.
5. Copy the template set of commands in the `SS_LikeProf.R` script, and enter the required information:
  + `model_name`: Enter the model (folder) name created above.
  + `BC_value`: Enter the base-case model value for the parameter of interest (or for whatever model is being profiled). This will either be a fixed value, or the MLE value from the base-case model results.
  + `profile_vec`: Enter a sequence of alternative values to profile over. You may wish to include the `BC_value` as one of the values.
  + `ss_line_no`:  Enter the line number (in the control file) of the parameter to be changed.
  + `profile_string`: Enter a character string corresponding to the parameter over which the profile was performed. This string must match a unique substring of one of the parameter labels found in the SS report file. For example, the default input "steep" matches the Report file notation of the parameter for steepness, `SR_BH_steep`.
  + `profile_label`: Enter a label for the x-axis of the likelihood profile plot, it should describe the parameter being profiled over. For example, "SR Steepness (h)".
6. Run the following 10 lines of code. Note that the first command (using `SS_profile()`) may take considerable time, as this command runs each alternative model (with differing values for the profile parameter) in turn.

**NOTE**: There are many more useful arguments that can be passed to the `r4ss` functions used here, namely `SS_profile()` and `SSplotProfile()`. See the `r4ss` user manual or help pages for more information (e.g. enter `?SS_profile` into the R console or see https://cran.r-project.org/web/packages/r4ss/r4ss.pdf).

Once each model has been run, and the results have been summarised, use the plotting functions to first view, and then save, a likelihood profile plot for the parameter of interest. The plot is saved in the `BC_LPX` model folder, and shows the total, and component specific, change in negative log-likelihood for each value of the parameter profiled. Plotted changes are relative to the model (and thus parameter value) giving the minimum negative log-likelihood. 

#### Example
Using the Morwong folder, and the corresponding base-case model files, example likelihood profiles were created for natural mortality, *M*, steepness of the stock recruitment curve, *h*, and equilibrium unfished recruitment *R0*. Code for these examples is saved in the `SS_LikeProf.R` R script. Results for each parameter tested are saved in folders named `BC_LPX`, where `X` represents the parameter profiled. Each folder contains a series of report files generated by the `SS_profile()` command, and a copy of the associated likelihood profile plot.

<br>

### 3. SS Retrospective Analyses
The `SS_Retro.R` script is used to conduct retrospective analyses for SS models. It takes a set of base-case model files, creates new directories with copies of models files, and iteratively changes the SS starter file to set the number of years of data to exclude from a series of model runs.

#### Instructions

1. Ensure there is a copy of `ss3.exe` in the folder for the model that will be used for retrospective analyses (generally the base-case model).
2. Enter appropriate values for each object at the top of the script. Each required input is commented, so should be easy to follow. 
3. Once all user controls are complete, run the script in full.

The script will create a new folder called `Retrospectives` in the parent folder specified at the top of the script. Within this folder, a new subfolder for each retrospective model will be created; each will be named `RetroX` where `X` is the number of years (e.g. -2) removed from the end of the data series (creating a new model end year in each case). A `Plots` folder will also be created. In this folder a series of plots will be saved, each which compares some output of interest among the set of retrospective models. An additional 'Squid Plot' will be generated and saved in the same folder. This plot can be used to examine retrospective patterns in recruitment deviations. See Ianelli et al. (2011) Assessment of the walleye pollock stock in the Eastern Bering Sea. http://www.afsc.noaa.gov/REFM/docs/2011/EBSpollock.pdf (see for example Figure 1.31) for more information on squid plots.

#### Example

Using the Morwong folder and associated base-case model, an example retrospective analyses was performed for 0 to 3 years prior to the base-case model end year. In these examples, it is clear from viewing the comparison plots that there is no significant retrospective patterns among the models tested.
