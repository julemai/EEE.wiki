We provide some examples on the Efficient Elementary Effects and how they are used to identify noninformative parameters. One can either 
1. use the individual, modular scripts in the `codes/` subfolder to perform a _traditional Elementary Effects method_ to estimate the sensitivity of model parameters or
2. use the wrapper `__run_eee.sh` to basically loop over the modules of the traditional method and hence perform the _Efficient Elementary Effects method_ to distinguish informative parameters from the noninformative ones.

The examples and workflows explained in the following are:
1. [Ishigami-Homma function](#ishigami-homma-function) (very detailed explanations)
   * [Traditional Elementary Effects method](#traditional-elementary-effects-method) 
   * [Efficient Elementary Effects method](#efficient-elementary-effects-method)
2. [Oakley-O'Hagan function](#oakley-ohagan-function) (compressed explanations)
   * [Traditional Elementary Effects method](#traditional-elementary-effects-method-1) 
   * [Efficient Elementary Effects method](#efficient-elementary-effects-method-1) 
3. [RAVEN model with HMETS setup](#raven-model-with-hmets-setup) (a real model)
   * [Traditional Elementary Effects method](#traditional-elementary-effects-method-2) 
   * [Efficient Elementary Effects method](#efficient-elementary-effects-method-2) 

## Ishigami-Homma function

### Traditional Elementary Effects method
The traditional method was introduced by Morris (1991)<sup id="a1">[[1]](#references)</sup>. This Sensitivity Analysis (SA) method is also called the Morris method.

As in every SA one needs to sample first some parameter sets. The calling sequence for the modular script is:
```
python codes/1_create_parameter_sets.py -t 100 -d examples/ishigami-homma/parameters.dat -o examples/ishigami-homma/parameter_sets
``` 
It will sample 100 trajectories (option `-t`) for the three parameters of the Ishigami-Homma function<sup id="a1">[[2]](#references)</sup>. The three parameters x<sub>1</sub>, x<sub>2</sub>, and x<sub>3</sub> are uniformly distributed in the interval [-Pi,Pi]. This is specified in the parameters info file (option `-d`). The sampled trajectories will contain `N+1=4` parameter sets each. Hence 400 parameter sets will be sampled. The parameter sets will be stored in files with a specified pattern (option `-o`). Three files are created: One containing unscaled parameter sets (either uniform between [0,1] or standard Gaussian distributed N[0,1]), the second containing scaled parameter sets that will be used to run the model (here: all parameters ~U[-Pi,Pi]), and one file indicating which parameter was changed between consecutive parameter sets within each trajectory. **The parameter information file (option `-d`) needs to be adjusted to run your own model.**

Next, the model needs to be run. The calling sequence for the modular script is:
```
python codes/2_run_model_ishigami-homma.py -i examples/ishigami-homma/parameter_sets_1_scaled_para3_M.dat -o examples/ishigami-homma/model_output.pkl
```
The sampled (scaled) parameter sets are provided (option `-i`) to the script which will run the model, collects all model outputs in the order of the according parameter sets and stores the model outputs as a dictionary in a binary Pickle file (option `-o`). **This script needs to be adjusted to run the method for your own model.**

Last step is to derive the Elementary Effects for each parameter (and each model output in case there are multiple available in the dictionary stored in the Pickle file). The calling sequence for the modular script is:
```
python codes/3_derive_elementary_effects.py -i examples/ishigami-homma/model_output.pkl -k out1 -d examples/ishigami-homma/parameters.dat -m examples/ishigami-homma/parameter_sets_1_para3_M.dat -v examples/ishigami-homma/parameter_sets_1_para3_v.dat -o examples/ishigami-homma/eee_results.dat
```
This module will use the model outputs provided (option `-i`), the information about the parameters (option `-d`), the unscaled parameter sets (option `-m`), and the information which parameter got changed between consecutive parameter sets (option `-v`) to derive the Elementary Effects. The results are stored in an ASCII file specified (option -o). In case multiple model outputs are derived by the model and stored in the Pickle file, one can choose the desired model output as target for the analysis (option `-k`). Model outputs can either be scalar or one-dimensional. If one wants to determine the Elementary Effect regarding each model output, the option can be set to `-k All`. The output file (option `-o`) will then contain multiple columns for Elementary Effects.

The method is not deterministic. Hence the results of the analysis will vary slightly. An example result is given below:
```ascii
# model output #1: out1
# ii     para_name    elemeffect(ii),ii=1:3,jj=1:1      counter(ii),ii=1:3,jj=1:1 
  0      x_1          84.26376370                       100
  1      x_2          0.95585843                        100
  2      x_3          7.11923478                        100
```
The iterator `ii` indicates the number of parameters (here 3). The iterator `jj` indicates the number of model output variables analysed (here 1: 'out1'). The `counter` indicates how many trajectories have been used to derive the Elementary Effect estimate (here 100 for each parameter).

The results show that parameter x<sub>1</sub> is the most influential while x<sub>2</sub> is the least influential and hence very likely noninformative. The question is whether x<sub>3</sub> should be considered influential or not and if one indeed needs 100 trajectories to make this decision. Cuntz & Mai et al. (2015)<sup id="a1">[[3]](#references)</sup> therefore proposed the Efficient Elementary Effects method.

### Efficient Elementary Effects method
The Efficient Elementary Effects method<sup id="a1">[[3]](#references)</sup> which performs the traditional EE method using a smaller number of trajectories, estimates the Elementary Effects, derives automatically a cutoff threshold, and repeats the analysis with only parameters that are below the threshold (hence not yet shown any importance) and checks if they might be important somewhere else in the parameter space. The length of the trajectories (and hence number of model runs) is determined by the number of model parameters considered. Since each iteration only focusses only on parameters that have not shown any importance yet (Elementary Effect above the threshold), the length of trajectories is decreasing over time. The sequential application of the EE terminates as soon as no additional parameter above the threshold is detected anymore. A number of trajectories is run to confirm this. Then the method aborts.

So, the Efficient Elementary Effects<sup id="a1">[[3]](#references)</sup> are looping over the modular scripts of the traditional method plus derive a threshold at the end and determine which parameter is below the threshold (not yet informative) or above (parameter regarded to be informative). The calling sequence for the modular script is:
```
python codes/4_derive_threshold.py -e examples/ishigami-homma/eee_results.dat -m examples/ishigami-homma/parameters.dat -c -1 -p examples/ishigami-homma/eee.pdf -t
```
This script uses the previously derived Elementary Effects estimates (option `-e`) and the parameter information (option `-d`) to fit a logistic function to derive the cutoff threshold (if option `-c -1`; else cutoff provided will be used). The cutoff will be only derived once after the first iteration. A threshold for each model output will be derived. Optionally, one can plot the results as a PDF (option `-p`) using LaTeX fonts (if `-t` is set; otherwise standard fonts are used). The option `-n` will suppress any plotting irrespective of the settings of options `-p` and `-t`. An example is shown in Figure 1.

<figure>
    <p align="center">
    <img src="https://github.com/julemai/EEE/wiki/images/examples/ishigami-homma_eee.png" width="70%" height="70%" />
    </p>
    <font size="1">
    <figcaption width="50%"> <b>Figure 1</b>: The Elementary Effects of the three parameters of the Ishigami-Homma function (circles) after the first iteration of the Efficient Elementary Effects. The logistic function (black line) was fitted and the cutoff threshold (grey dashed line) is derived. Parameter x<sub>2</sub> is identified to be not influential yet and will be the only parameter that will be re-evaluated in the next iteration using new parameter sets. The other two parameters are already detected to be informative. The model output considered here is 'out1'.
    </figcaption>
    </font>
</figure>

The script will write a file that contains the derived cutoff values (`cutoff_*.dat`; one file for each model output) and a new parameter information file (`parameters.dat.new`). The latter determines which parameters will be considered in the next iteration, i.e. only parameters that are still noninformative (last column is set to `1`). An example new parameter information file is given below:
```ascii
# para   dist       lower     upper     default   informative(0)_or_noninformative(1)
#                   mean      stddev                                                 
  x_1    uniform    -3.14159  3.14159   0.0       0
  x_2    uniform    -3.14159  3.14159   0.0       1
  x_3    uniform    -3.14159  3.14159   0.0       0
```
Hence, the next iteration will only consider parameter x<sub>2</sub>. The parameters x<sub>1</sub> and x<sub>3</sub> are already regarded to be informative.

The wrapper script `__run_eee.sh` is provided to ease the whole process of the sequential setup of new iterations. The calling sequence is:
```
./__run_eee.sh -s out1 -x 2_run_model_ishigami-homma.py examples/ishigami-homma/
```
One can specify the model output of interest (option `-s`; default: `All`) that needs to be a key of the dictionary save in the Pickle file in the script located in `codes/` that runs the model (option `-x`; default: `2_run_model_ishigami-homma.py` ). The only mandatory argument is the folder indication a run folder where all iterations and results will be stored. This folder needs to contain a parameter information file (obey the formatting) named `parameters.dat`. A different filename can be specified using option `-m`.

The wrapper will output a summary of results on the terminal and stores them in a file `eee_info.dat`:
```
Info about EEE analysis
------------------------------------------------
Number of informative parameters :: 2
Number of model runs in total    :: 32
Number of iterations             :: 3
```
It will also produce the final parameter information file `parameters.dat.final` which uses the last column to indicate if a parameter is noninformative (1) or informative (0): 
```ascii
# para   dist       lower     upper     default   informative(0)_or_noninformative(1)
#                   mean      stddev                                                 
  x_1    uniform    -3.14159  3.14159   0.0       0
  x_2    uniform    -3.14159  3.14159   0.0       1
  x_3    uniform    -3.14159  3.14159   0.0       0
```




## Oakley-O'Hagan function
### Traditional Elementary Effects method
The three modular scripts to use for the traditional method are explained in detail for the Ishigami-Homma function. Only minor changes need to be made to run the example for the Oakley-O'Hagan function<sup id="a1">[[4]](#references)</sup>. This benchmark function has 15 parameters that are all Gaussian distributed with N[0,1]. The settings for the parameters are stored in `examples/oakley-ohagan/parameters.dat`. The script that runs this model is `codes/2_run_model_oakley-ohagan.py`

Sampling 100 trajectories:
```
python codes/1_create_parameter_sets.py -t 100 -d examples/oakley-ohagan/parameters.dat -o examples/oakley-ohagan/parameter_sets
```

Run model:
```
python codes/2_run_model_oakley-ohagan.py -i examples/oakley-ohagan/parameter_sets_1_scaled_para15_M.dat -o examples/oakley-ohagan/model_output.pkl
```

Derive Elementary Effects:
```
python codes/3_derive_elementary_effects.py -i examples/oakley-ohagan/model_output.pkl -k out1 -d examples/oakley-ohagan/parameters.dat -m examples/oakley-ohagan/parameter_sets_1_para15_M.dat -v examples/oakley-ohagan/parameter_sets_1_para15_v.dat -o examples/oakley-ohagan/eee_results.dat
```

Results stored in `examples/oakley-ohagan/eee_results.dat`:
```
# ii     para_name    elemeffect(ii),ii=1:15,jj=1:1      counter(ii),ii=1:15,jj=1:1 
  0      x_{1}        2.27652936                         100
  1      x_{2}        3.16814959                         100
  2      x_{3}        2.00213529                         100
  3      x_{4}        2.89000059                         100
  4      x_{5}        1.29779320                         100
  5      x_{6}        1.53076332                         100
  6      x_{7}        1.45876640                         100
  7      x_{8}        1.94229479                         100
  8      x_{9}        3.14191055                         100
  9      x_{10}       1.73458308                         100
  10     x_{11}       2.61002674                         100
  11     x_{12}       1.86470439                         100
  12     x_{13}       3.48909637                         100
  13     x_{14}       2.77272976                         100
  14     x_{15}       2.56175439                         100
```

### Efficient Elementary Effects method
The wrapper script to run the Efficient Elementary Effects `__run_eee.sh` is provided to ease the whole process of the sequential setup of new iterations. The calling sequence is:
```
./__run_eee.sh -s All -x 2_run_model_oakley-ohagan.py examples/oakley-ohagan/ 
```
The results after the first iteration which is the iteration that determines the cutoff threshold are plotted and shown in Figure 2.

<figure>
    <p align="center">
    <img src="https://github.com/julemai/EEE/wiki/images/examples/oakley-ohagan_eee_results.png" width="70%" height="70%" />
    </p>
    <font size="1">
    <figcaption width="50%"> <b>Figure 2</b>: The Elementary Effects of the 15 parameters of the Oakley-O'Hagan function (circles) after the first iteration of the Efficient Elementary Effects. The logistic function (black line) was fitted and the cutoff threshold (grey dashed line) is derived. All parameters are identified to be influential. Hence no second iteration will be performed. The model output considered here is 'out1'.
    </figcaption>
    </font>
</figure>

## RAVEN model with HMETS setup



## References
[1] Morris, M. D. (1991). Factorial sampling plans for preliminary computational experiments. Technometrics, 33(2), 161–174.<br>
[2] Ishigami, T., & Homma, T. (1990). An importance quantification technique in uncertainty analysis for computer models. Uncertainty Modeling and Analysis.<br>
[3] Cuntz, M., Mai, J., Zink, M., Thober, S., Kumar, R., Schäfer, D., et al. (2015). Computationally inexpensive identification of noninformative model parameters by sequential screening. Water Resources Research, 51(8), 6417–6441.<br>
[4] Oakley, J. E., & O'Hagan, A. (2004). Probabilistic sensitivity analysis of complex models: a Bayesian approach. J. R. Stat. Soc. Ser. B, (66), 751–769.