# Virtual Environments

This project uses a virtual environment to install additional python packages without messing up the ArcGIS python install.

## Setting up the virtual env with Conda

 - Install [Anaconda](https://www.continuum.io/downloads)

 - Load packages from the environment file with `conda env create -f arc-project-env.yml`

- Configure ArcGIS to see Anaconda and vice versa by copying .pth files. [More info](https://gisday.wordpress.com/2016/07/18/setting-up-anaconda-pysal-with-arcgis-python-environment/)
