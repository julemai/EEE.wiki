Let's assume you have a model ABC and you want to identify the subset of parameters that are influential from the parameters that are non informative. The following four steps will be required to setup your own model and run the Efficient Elementary Effects using the wrapper `__run_eee.sh`. 

**1. Create a new example folder**<br>
   ```bash
   mkdir examples/my-model-abc     # choose your model name
   ```

**2. Provide information for all your model parameters**<br>
   Let's assume your first parameter is `x_1` that is uniformly distributed in the range `U[-1,3]` and your second parameter `x_2` is Gaussian distributed with `N[4,2]`. All parameters need to be set to be non informative (last column `1` for each parameter). The default parameter value is not used in any of the methods but added for completeness.
   ```
   # para   dist       lower     upper     default   informative(0)_or_noninformative(1)
   #                   mean      stddev
   x_1      uniform    -1.00000  3.00000   0.70000   1
   x_2      Gaussian   4.00000   2.00000   4.00000   1
   ...
   ```
   Store this in an ASCII file `examples/my-model-abc/parameters.dat`

**3. Provide script to run model**<br>
   You will need to provide a script that runs your model. You might need to call external executables, Matlab, or similar. Or you might run your model in parallel for all provided parameter sets on a high-performance cluster. The script receives all scaled parameter sets and needs to return a Pickle file containing a dictionary of model outputs. Please see to the example scripts for further details. Only scalar and one-dimensional model outputs are supported at the moment.

**4. Run the wrapper to perform the _Efficient Elementary Effects_**<br>
   Run the _Efficient Elementary Effects_ for `All` model outputs stored in the Pickle file:
   ```bash
   ./__run_eee.sh -s All -x 2_run_model_my-model-abc.py examples/my-model-abc/ 
   ```
   or for a selected model output `out` stored in the Pickle file (`out` needs to be a key of the dictionary):
   ```bash
   ./__run_eee.sh -s out -x 2_run_model_my-model-abc.py examples/my-model-abc/ 
   ```