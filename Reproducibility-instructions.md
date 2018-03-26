* Reproducibility instructions

To run our scripts, it is first necessary to install noWorkflow. All instructions are available on the [noWorkflow GitHub's page](https://github.com/gems-uff/noworkflow).

Once installed noWorkflow, you must download the three [PyPOFacets' scripts](https://github.com/gems-uff/pypofacets/wiki/The-Python-scripts), the input parameters through input data file [input_data_file_001.dat](https://github.com/gems-uff/pypofacets/blob/master/input_data_file_001.dat) and [input_data_file_002.dat](https://github.com/gems-uff/pypofacets/blob/master/input_data_file_002.dat), and the folders with the 3d models, BOX and PLATE, in the [root's PyPOFacets repository](https://github.com/gems-uff/pypofacets). A complete package to run this tutorial is available in web.

After, at the command line (in any terminal), in the same folder of the scripts, data input files and folders with the 3d models, type the commands as follows:
* To run PyPOFacets Monolithic Mode:

_$ now run -e Tracer pypofacets_monolithic.py MODEL input_data_file_00x.dat_

* To run PyPOFacets Modular Mode:

_$ now run -e Tracer pypofacets_modular.py MODEL input_data_file_00x.dat_

In both cases, instead MODEL, you must type one of the models available (BOX or PLATE) and in the last parameter, you must choose the input data file 1 (input_data_file_001.dat) or 2 (input_data_file_002.dat).


