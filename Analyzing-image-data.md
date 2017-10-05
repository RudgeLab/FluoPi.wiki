### Tutorial and examples: 
There is a lot of material on how to use the jupyter notebook, here is a [github guide](https://github.com/jupyter/jupyter/wiki/A-gallery-of-interesting-Jupyter-Notebooks#programming-and-computer-science)

####  1- Installing _Jupyter_
Option 1: Direct _Jupyter_ installation  
 Install jupyter from <http://jupyter.org/install.html>

Option 2: install anaconda (or miniconda)  
 Install Anaconda from <https://docs.anaconda.com/anaconda/install/>

#### 2-  Install the _fluopi_ package
You can see a complete guide about [package installation](https://packaging.python.org/tutorials/installing-packages/)
but if you have _pip_ installation available, you should be capable to do it by simple open a terminal and type: `pip install ‘fluopi’`

### 3- Execute Jupyter Notebook
_windows_  
* open a terminal (init/execute/cmd)
* in the terminal go to the path where the notebooks were downloaded, then execute the _jupyter_ by just typing in the terminal: `jupyter notebook`
![executing jupyter](https://github.com/SynBioUC/FluoPi/blob/master/Images_wiki/execute_jupyter.png)

The _Jupyter_ should be open in a new tab of your default explorer system, here you can go through the folders and open the notebooks by a simple click on them.
![jupyter explorer](https://github.com/SynBioUC/FluoPi/blob/master/Images_wiki/open_notebooks.png)

## <a name="analysing-the-data"></a>7. Analysing the data

### Explore the data and the fluopi module
We encourage you to use the jupyter notebooks to explore the _fluopi_ module functions and to figure out how to analyze the data. Jupyter notebooks are especially useful to explore parameters values required by the functions or the data to be used.

There are proper _docstring_ documentation **put link** of the _fluopi_ module, where you can see the whole list of functions and read about them. Also, you can see specific function documentation directly with the _help_ in a python terminal or jupyter notebook.

 **e.g.**
```python
from fluopi import analysis as flua
?flua.get_im_data
```
### Make analysis scripts
Once you have defined some desired analysis it is recommended to write specific scripts to perform them at once. This approach consumes fewer computer resources and could let you analyze different sets of data in a faster way. There is a lot of python text editors - such as [spyder](https://pythonhosted.org/spyder/) - which can be useful to write scripts.

[python library]: https://www.raspberrypi.org/documentation/usage/camera/python/README.md