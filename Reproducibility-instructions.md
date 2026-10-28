## Pre-conditions

The graphs of the paper were produced with [noWorkflow](https://github.com/gems-uff/noworkflow) 2.1.1 on CPython 3.13 (Linux). noWorkflow 2 instruments the abstract syntax tree of the script before execution; no execution option is needed.

Install noWorkflow and the two libraries used by PyPOFacets, [NumPy](http://www.numpy.org) and [Matplotlib](https://matplotlib.org), with pip (preferably in a virtual environment):

    $ pip install noworkflow numpy matplotlib

## Step 1: Download the scripts and input files

Clone or download this repository. It contains the four versions of PyPOFacets (`monolithic_pypofacets.py`, `yw_monolithic_pypofacets.py`, `modular_expert_pypofacets.py`, `modular_llm_pypofacets.py`), two input files with the simulation parameters (`input_data_file_001.dat`, `input_data_file_002.dat`) and two folders with the 3D models (`BOX`, `PLATE`).

## Step 2: Run the scripts with noWorkflow

Run each script with `now run`, replacing `python` by `now run`. In the commands below, replace `MODEL` by `BOX` or `PLATE` and `input_data_file_00x.dat` by one of the two input files.

    $ now run monolithic_pypofacets.py MODEL input_data_file_00x.dat
    $ now run modular_expert_pypofacets.py MODEL input_data_file_00x.dat
    $ now run modular_llm_pypofacets.py MODEL input_data_file_00x.dat

In the paper, we ran the three scripts with the default options and the following arguments:

    $ now run monolithic_pypofacets.py BOX input_data_file_002.dat
    $ now run modular_expert_pypofacets.py BOX input_data_file_002.dat
    $ now run modular_llm_pypofacets.py BOX input_data_file_002.dat

Each run creates a trial in the `.noworkflow` folder and writes `R.dat`, `E0.dat`, and `plot.png` in a timestamped subfolder of `output/`. For the input of the paper (`input_data_file_002.dat`: one azimuth and five elevation angles), the three versions produce the same `plot.png` and the same numerical lines in `R.dat` and `E0.dat`; the files differ in the two header lines that record the execution time and the program name, and the header of the LLM version records the azimuth increment as read from the input (0) instead of its adjusted value (1). With several azimuth angles, the monolithic script differs from the two modular versions because of an indexing defect of the original script (Section 4.4 of the paper).

## Step 3: Export the provenance graphs

List the trials to find the trial number of each run:

    $ now list

Export the dataflow graph of a trial at depth 1 (each call to a user-defined function appears as a single node) to a `.dot` file:

    $ now export dataflow TRIAL -d 1 > graph.dot

In the paper, the three graphs were exported with exactly this command (`-d 1`); the other options of `now export dataflow` are listed by `now export dataflow -h`.

Use [Graphviz](https://www.graphviz.org) to render the graph:

    $ dot -Tpdf graph.dot -o graph.pdf
    $ dot -Tpng graph.dot -o graph.png

The graphs reported in the paper are available in the [output/provenance](https://github.com/gems-uff/pypofacets/tree/master/output/provenance) folder.

## Step 4: Generate the YesWorkflow graph

`yw_monolithic_pypofacets.py` is the monolithic script with YesWorkflow annotations in comments; its execution and its noWorkflow provenance are identical to those of `monolithic_pypofacets.py`. To generate the YesWorkflow graph (combined view), run the YesWorkflow command-line tool ([yw-prototypes](https://github.com/yesworkflow-org/yw-prototypes)) on the annotated script, or paste the script into the YesWorkflow web editor. The graph used as ground truth in the paper is [yw.pdf](https://github.com/gems-uff/pypofacets/blob/master/output/provenance/yw.pdf) and its source is [yw.dot](https://github.com/gems-uff/pypofacets/blob/master/output/provenance/yw.dot).

## Step 5: Reproduce the comparison and the multi-script evaluation (optional)

* Table 3 (Section 4.6.2): `python analysis/table3_recompute.py mappings.xlsx expert=output/provenance/modular_expert.dot:modular_expert_pypofacets.py monolithic=output/provenance/monolithic.dot:monolithic_pypofacets.py gemini=output/provenance/modular_llm.dot:modular_llm_pypofacets.py --ref modular_expert_pypofacets.py --aliases analysis/aliases.csv --export table3`.
* Edge comparison (Section 4.6.1): `python analysis/edges_compare.py mappings.xlsx output/provenance/modular_expert.dot modular_expert_pypofacets.py --version expert` (and the same with the monolithic graph and script, `--version monolithic`).
* Functional alignment per script (Section 7): `python analysis/sim_per_script.py <experiments-jidm clone>`.
* The outputs used in the paper are in `analysis/results/`.
* Multi-script evaluation (Section 7): clone the [experiments-jidm repository](https://github.com/claytonchagas/experiments-jidm) and run `python multiscript/run_all.py <experiments-jidm clone> <work dir>`, then `python multiscript/graph_metrics.py` and `python multiscript/effect_sizes.py` (see `multiscript/README.md`). The graphs, `metrics.csv`, and `runs.csv` of the paper are already in the `multiscript` folder.

## Step 6: Improving graph layout (optional)

To arrange the graph top-down, as YesWorkflow does, edit the first lines of the `.dot` file, replacing `rankdir=RL;` by `rankdir=TB;` (or `BT`) and, if needed, adding `ranksep=1;` and `node[fontsize=20]`, then render it again with `dot`.
