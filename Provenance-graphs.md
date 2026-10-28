Provenance graphs (noWorkflow 2.1.1, exported with `now export dataflow <trial> -d 1`; `.dot`, `.pdf`, `.png`, and `.svg` versions are available in the [output/provenance](https://github.com/gems-uff/pypofacets/tree/master/output/provenance) folder):

* [Monolithic implementation](https://github.com/gems-uff/pypofacets/blob/master/output/provenance/monolithic.pdf) (1,359 nodes, 5,374 edges)

* [YesWorkflow + Monolithic implementation](https://github.com/gems-uff/pypofacets/blob/master/output/provenance/yw.pdf) (ground truth)

* [Modular implementation by a human expert](https://github.com/gems-uff/pypofacets/blob/master/output/provenance/modular_expert.pdf) (69 nodes, 110 edges)

* [Modular implementation by an LLM (Gemini)](https://github.com/gems-uff/pypofacets/blob/master/output/provenance/modular_llm.pdf) (55 nodes, 82 edges; regenerated from the published script, output files under `output/modular_llm/`)

* [Derived views of Figures 6 and 7](https://github.com/gems-uff/pypofacets/tree/master/output/provenance/reduced): only the function-call and file nodes of the expert and Gemini graphs, with an edge between two of them when the complete graph has a path through removed expression-level nodes (`reduced_view.py`, `render_reduced.py`).
