We provide some examples on the Efficient Elementary Effects and how they are used to identify noninformative parameters. One can either 
1. use the individual, modular scripts in the `codes/` subfolder to perform a _traditional Elementary Effects method_ to estimate the sensitivity of model parameters or
2. use the wrapper `__run_eee.sh` to basically loop over the modules of the traditional method and hence perform the _Efficient Elementary Effects method_ to distinguish informative parameters from the noninformative ones.

For all examples both workflows are explained.

## Ishigami-Homma function

### Traditional Elementary Effects method
The traditional method was introduced by Morris[²]



```python
run 1_create_parameter_sets.py -t 10 -d example_ishigami-homma/parameters.dat -o example_ishigami-homma/parameter_sets

run 2_run_model_ishigami-homma.py -i example_ishigami-homma/parameter_sets_1_scaled_para3_M.dat -s 8 -o example_ishigami-homma/model_output.pkl

run 3_derive_elementary_effects.py -i example_ishigami-homma/model_output.pkl -d example_ishigami-homma/parameters.dat -m example_ishigami-homma/parameter_sets_1_para3_M.dat -v example_ishigami-homma/parameter_sets_1_para3_v.dat -o example_ishigami-homma/eee_results.dat -k out1

run 4_derive_threshold.py -e example_ishigami-homma/eee_results.dat -m example_ishigami-homma/parameters.dat -p example_ishigami-homma/eee.pdf -c -1 -t
```

```bash
./__run_eee.sh -s out1 -x 2_run_model_ishigami-homma.py example_ishigami-homma/
```


## Oakley-O'Hagan function

```bash
./__run_eee.sh -s All -x 2_run_model_oakley-ohagan.py example_oakley-ohagan/ 
```

 1. <small id="f1"> Morris, M. D. (1991). Factorial sampling plans for preliminary computational experiments. Technometrics, 33(2), 161–174.</small> 

##### ² Morris, M. D. (1991). Factorial sampling plans for preliminary computational experiments. Technometrics, 33(2), 161–174.
[²]:#-https://github.com/julemai/EEE/wiki/Examples/_edit#-morris-m-d-1991-factorial-sampling-plans-for-preliminary-computational-experiments-technometrics-332-161174
