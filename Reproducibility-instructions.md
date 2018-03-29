## Pre-conditions
To be able to run our scripts, please make sure you have noWorkflow. Installation instructions are available at the [noWorkflow's page](https://github.com/gems-uff/noworkflow). NoWorkflow current stable version works on Python version 2.7.

In addition, as in most scientific experiments in Python, you need to install Python [NumPy](http://www.numpy.org) and [Matplotlib](https://matplotlib.org) libraries.

NumPy is the fundamental package for scientific computing with Python, provide capabilities to easily manipulating numbers and specific data structures to use in your experiments.

Matplotlib is the main Python library to plot data and generate graphs in your Python experiments.

The easiest way to install NumPy and Matplotlib is through [pip package manager](https://pip.pypa.io/en/stable), typing the commands "pip install numpy" and "pip install matplotlib". Pip is the main package management system used to install and manage software packages written in Python.

PS: Could be necessary run the previous commands with administrator privileges. 

## Step 1: Download the scripts and input files  

We provide a [zip file](https://github.com/gems-uff/pypofacets/blob/master/PyPOFacetsReproducibilityPackage.zip?raw=true) containing the three versions of PyPOFacets (monolithic annotated for YesWorkflow, monolithic with no annotation, and modular), two input files to load the running's parameters and two folders with the 3d models, BOX, and PLATE. Download and unzip this package. If you prefer, you can download each file separately, as follows: 

* [PyPOFacets' scripts](https://github.com/gems-uff/pypofacets/wiki/The-Python-scripts)
* Input file [input_data_file_001.dat](https://github.com/gems-uff/pypofacets/blob/master/input_data_file_001.dat)
* Input file [input_data_file_002.dat](https://github.com/gems-uff/pypofacets/blob/master/input_data_file_002.dat)
* Folder with the 3d models, BOX and PLATE (please find it at [PyPOFacets root's repository](https://github.com/gems-uff/pypofacets))

## Step 2: Run the monolithic script 

To run the monolithic script, please use noWorkflow. In the following command, please replace `MODEL` by one of the two alternatives (`BOX` or `PLATE`) and `input_data_file_00x.dat` by one of the two provided input files (`input_data_file_001.dat` or `input_data_file_002.dat`). 

``
$ now run -e Tracer monolithic_pypofacets.py MODEL input_data_file_00x.dat
``

The `-e Tracer` option tell noWorkflow we want to capture variable values using Program Slicing (please check the [noWorkflow IPAW 2016 paper](https://github.com/gems-uff/noworkflow/raw/master/docs/ipaw2016b.pdf) for details). There are also other execution options (you can check then by using `now run -h`), but in our paper, we ran this exact command: 

``
$ now run -e Tracer monolithic_pypofacets.py BOX input_data_file_002.dat
``

## Step 3: Run the modular script 

Run the modular script also using noWorkflow. The choices of parameters are the same ones available for Step 2 above.  

``
$ now run -e Tracer modular_pypofacets.py MODEL input_data_file_00x.dat
``

In the paper, the exact command we run was the following: 

``
$ now run -e Tracer -d 1 modular_pypofacets.py BOX input_data_file_002.dat
``

## Step 4: Generate provenance graphs 

Steps 2 and 3 run the script and collect provenance. To generate the provenance graphs of these executions, you need to use the `now dataflow` command. This command receives as input the trial number. If you just run the two scripts once, in the order they appear here, Step 2 will generate Trial 1, and Step 3 will generate Trial 2. If you run them more than once, then you will need to know the trial number you are interested in. You can use the `now list` command to get a list of all the available trials. 

``
$ now list
``

Once you know which trial you are interested in, you can run the following command to generate a .dot file containing the provenance graph of that trial. In the command below please replace TRIAL by the trial number, and `graph.dot` by the desired output file name. 

``
$ now dataflow TRIAL > graph.dot
``

In our paper, since we run only two trials, we run the following commands: 

``
$ now dataflow 1 > graph1.dot
``

The file `graph1.dot` contains the provenance of the monolithic script. 

``
$ now dataflow 2 > graph2.dot
``

The file `graph2.dot` contains the provenance of the modular script. 

The `now dataflow` command provides some filter parameters that you can play with. Please check the options with `now dataflow -h`. 

You can now use [Graphviz](https://www.graphviz.org) to generate a PNG or SVG, for instance. The following command transforms `graph1.dot` into a PNG file:

``
$ dot -T png graph1.dot -o graph1.png
`` 

## Step 5: Generate the YesWorkflow graph 
 
The YesWorkflow monolithic script is the same monolithic_pypofacets.py. The only difference is that it contains YesWorkflow annotations. Thus, the provenance of both scripts is the same on noWorkflow. To generate the corresponding YesWorkflow graph, the easiest way is to copy the [annotated YesWorkflow script](https://github.com/gems-uff/pypofacets/blob/master/yw_monolithic_pypofacets.py) and paste it into the [YesWorkflow Web Editor](http://absflow.westus.cloudapp.azure.com).

## Step 6: Optimizing graph visualization (optional)

For the purpose of optimizing the graph visualization, one optional step is to modify and add some parameters in the .dot file.

After performing the commands with "dataflow" in step 4, open the .dot files, and to:
- The monolithic case, change the first few lines of the .dot file from:

    ``
    digraph dependency {

        rankdir=RL;

        node[fontsize=True]
    ``

 to

    ``
    digraph dependency {

        rankdir=TB;

        ranksep=16;

        node[fontsize=20]
    ``

- The modular case, change the first few lines of the .dot file from:

    ``
    digraph dependency {

        rankdir=RL;

        node[fontsize=True]
    ``

 to

    ``
    digraph dependency {

        rankdir=BT;

        ranksep=1;

        fontname=Helvetica;

        node[fontsize=26]
    ``


After, save the .dot files and perform again the commands with "dot -T" in step 4 to generate the graphs with an optimizing view.








