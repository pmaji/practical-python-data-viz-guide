# Practical Data Visualization with Python

> [!WARNING]
> **This project is archived.** The lessons are kept for reference, but the notebooks can no longer be run from this repository.
>
> - The Fannie Mae loan data has been removed because Fannie Mae's terms restrict redistributing it. Tables and interactive charts that contained loan records were removed too; static chart images remain. If you have an older copy or a fork, please do not redistribute the data.
> - The pinned dependencies conflict with each other, are outdated, and have known security vulnerabilities. Please do not install them.
> - On current package versions, several cells fail and two charts silently lose or mislabel their legends (the lender FICO chart in Part 1 and the ECDF chart in Part 3).
> - In Part 3, the December 2017 loans are only those Fannie Mae acquired by the end of that month, so they are a partial sample compared with January.
>
> Thank you to everyone who starred, forked, and contributed. The MIT license covers the original code and text here, not third-party data or images.

## Overview

*All views expressed on this site are my own and do not represent the opinions of any entity with which I have been, am now, or will be affiliated.*

This repository contains all materials related to a lecture / seminar I teach on practical data visualization with python. What I mean by "practical" is that the materials herein do not focus on one particular library or data visualization method; rather, my goal is to empower the consumer of this content with the tools, heuristics, and methods needed to handle a wide variety of data visualization problems. 

This repository is read-only, so issues are closed. You are welcome to reach out via LinkedIn.

## Outline of Materials

Below you'll find a brief outline of the content contained in the four sections of this seminar, along with notebook links, and an example visualization from each section. For each section there is a separate notebook of python code containing all the materials for that section. Each notebook will start with a few setup steps--package imports and data prep mostly--that are almost identical between the notebooks, directly after which comes the content for each section. For information about the data used in these materials, check out the `data_prep_nb.ipynb` notebook, the easy-to-view version of which is [hosted here](https://nbviewer.jupyter.org/github/pmaji/practical-python-data-viz-guide/blob/master/notebooks/data_prep_nb.ipynb).

### Section 1: Why We Visualize

[Here is the link](https://nbviewer.jupyter.org/github/pmaji/practical-python-data-viz-guide/blob/master/notebooks/part_1_main_nb.ipynb) to the easy-to-view notebook for this section of material.
<br>
[Here is the link](https://github.com/pmaji/practical-python-data-viz-guide/blob/master/notebooks/part_1_main_nb.ipynb) to the GitHub-hosted notebook for this section of the material.

1. The power of visual data representation and storytelling. 
2. A few principles and heuristics of visualization.
3. The building blocks of visualization explored.

**Example Visualization from this Section:**

<p align="left">
  <img width="600" height="400" src="https://raw.githubusercontent.com/pmaji/practical-python-data-viz-guide/master/media/for_readme/overlapping_pdf_viz.jpg"></img>
</p>

### Section 2: Overview of Python Visualization Landscape

[Here is the link](https://nbviewer.jupyter.org/github/pmaji/practical-python-data-viz-guide/blob/master/notebooks/part_2_main_nb.ipynb) to the easy-to-view notebook for this section of material.
<br>
[Here is the link](https://github.com/pmaji/practical-python-data-viz-guide/blob/master/notebooks/part_2_main_nb.ipynb) to the GitHub-hosted notebook for this section of the material.

1. Intro to the visualization ecosystem: python's Tower of Babel.
2. Smorgasbord of packages explored through a single example viz.
3. Quick & dirty (and subjective) heuristics for picking a visualization package.

**Example Visualization from this Section:**

<p align="left">
  <img width="600" height="400" src="https://raw.githubusercontent.com/pmaji/practical-python-data-viz-guide/master/media/for_readme/basic_seaborn_scatter_viz.jpg"></img>
</p>

### Section 3: Statistical Visualization in the Wild

[Here is the link](https://nbviewer.jupyter.org/github/pmaji/practical-python-data-viz-guide/blob/master/notebooks/part_3_main_nb.ipynb) to the easy-to-view notebook for this section of material.
<br>
[Here is the link](https://github.com/pmaji/practical-python-data-viz-guide/blob/master/notebooks/part_3_main_nb.ipynb) to the GitHub-hosted notebook for this section of the material.

1. Example business use case of data visualization:
    1. Observational:
        - mean, median, and variance
        - distributions
    2. Inferential:
        - parametric tests
        - non-parametric tests

**Example Visualization from this Section:**

<p align="left">
  <img width="600" height="400" src="https://raw.githubusercontent.com/pmaji/practical-python-data-viz-guide/master/media/for_readme/ecdf_ks_test_viz.jpg"></img>
</p>

### Section 4: Library Deep-Dive (Plotly)

[Here is the link](https://nbviewer.jupyter.org/github/pmaji/practical-python-data-viz-guide/blob/master/notebooks/part_4_main_nb.ipynb) to the easy-to-view notebook for this section of material.
<br>
[Here is the link](https://github.com/pmaji/practical-python-data-viz-guide/blob/master/notebooks/part_4_main_nb.ipynb) to the GitHub-hosted notebook for this section of the material.

1. Quick and simple data visualizations with Plotly Express.
2. Additional control and complexity with base Plotly.

**Example Visualization from this Section:**

<p align="left">
  <img width="600" height="400" src="https://raw.githubusercontent.com/pmaji/practical-python-data-viz-guide/master/media/for_readme/heatmap_plotly_viz.jpg"></img>
</p>

### Homework Exercises

There is a homework associated with these materials, for those interested. Given the open-ended nature of the homework, there is no answer key. That said, if you're working through it and would like some feedback, feel free to reach out to me via LinkedIn.

[Here is the link](https://nbviewer.jupyter.org/github/pmaji/practical-python-data-viz-guide/blob/master/notebooks/participant_hw_nb.ipynb) to the easy-to-view homework notebook. 
<br>
[Here is the link](https://github.com/pmaji/practical-python-data-viz-guide/blob/master/notebooks/participant_hw_nb.ipynb) to the GitHub-hosted version of the homework notebook.
