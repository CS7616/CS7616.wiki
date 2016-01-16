For those who would like to use [Python](https://www.python.org/) for this course, use of additional tools such as:

* [Jupyter](http://jupyter.org/)  
<img src="http://jupyter.org/assets/nav_logo.svg" width="200">
 > An application that allows you to create and share documents that contain live code, equations, visualizations and explanatory text.

* [Anaconda](https://www.continuum.io/why-anaconda)  
<img src="https://www.continuum.io/sites/all/themes/continuum_foundation/images/logos/logo-anaconda.svg" width="200">
 > A completely free Python distribution (including for commercial use and redistribution). It includes more than 300 of the most popular Python packages for science, math, engineering, and data analysis.

* [Wakari.io](https://wakari.io/)  
<img src="https://wakari.io/git_static/461296a7f900ef1aa6960f8020728f585d4a8dc0/img/wakari_io_black.png" width="200">
> A Web-based Data Analysis platform that provides access to Python computing with Anaconda environments and Jupyter Notebooks included.

If you'd like to try out these tools without instillation, then perhaps you'd like to check out Wakari, although eventually you may require more computational power and memory than that is limitedly provided by freely. However you can easily setup your own system with these open source tools. The setup bellow will assume a Ubuntu installation for Python 3. Other configurations are easily supported by reading installation guides directly from the source providers, but for brevity we'll just cover Ubuntu + Python 3 using conda here.

### Installation
Starting from a Ubuntu installation >= 14.04 LTS, download and install Anaconda from [here](https://www.continuum.io/downloads).
> Fallow the installation prompts, and don't forget to say `yes` to prepend the Anaconda3 install location to `PATH` in your `.bashrc` and restart your terminal session. As in the Jupyter [insulation doc](http://jupyter.readthedocs.org/en/latest/install.html) use conda to install Jupyter and needed dependencies:

```command
conda install jupyter
```

> If you'd also like to use your Jupyter Notebooks as the document for submitting homework, you'll also need a way to save them as a PDF. We'll need [nbconvert](https://github.com/jupyter/nbconvert) for this task:

```command
conda install nbconvert
```

> In addition, nbconvert supports rendering any [LaTeX](https://www.latex-project.org/) written in our notebooks, and so to fully support PDF conversions we'll need to install [pandoc](http://pandoc.org/) and [TeX Live](https://help.ubuntu.com/community/LaTeX) locally:

```command
sudo apt-get update
sudo apt-get install pandoc texlive-latex-extra
```

> You can then simply convert your notebooks to PDF as shown bellow. Checkout the [example templates](https://github.com/jupyter/nbconvert-examples/tree/master/latex_cell_style) to customize the style. Use and edit the [`clean_report.tplx`](https://github.com/CS7616/CS7616/blob/master/HW/HW0/clean_report.tplx) template in the HW folder to render a report hiding cluttered inline code.

```command
jupyter nbconvert --to pdf HW1.ipynb
```

Once you've got Jupyter installed, take a look through the great written [tutorials](http://nbviewer.jupyter.org/github/jupyter/notebook/blob/master/docs/source/examples/Notebook/Examples%20and%20Tutorials%20Index.ipynb) or watch one on YouTube, a recent example [here](https://www.youtube.com/watch?v=Rc4JQWowG5I).

To eventually benchmark your own implementations, you may want to check out the [Scikit-learn](http://scikit-learn.org/), a powerful, popular, python machine learning library.
```command
conda install scikit-learn
```