This page describes the steps required to install Py-ART using Anaconda.

## Mac OS X

To install Py-ART on Macs running OS X:

* Download and install [Anaconda](http://continuum.io/downloads)
* From a Terminal run the following commands, answer Y when asked to install additional packages:
```
conda update conda
conda install -c https://conda.binstar.org/jjhelmus pyart
conda install basemap
``` 

Py-ART should now be installed on your system.

## Windows

To install Py-ART on machines running Windows:

* Download and install [Anaconda](http://continuum.io/downloads)

* From a command prompt (cmd.exe or Powershell) run the following commands, answer Y when asked to install additional packages:
```
conda update conda
conda install basemap netcdf4
conda install -c https://conda.binstar.org/jjhelmus pyart
```

Py-ART should now be installed on your system.


## Linux

To install Py-ART on machines running Linux:

* Download and install [Anaconda](http://continuum.io/downloads)
* From a terminal run the following commands, answer Y when asked to install additional packages:
```
conda update conda
conda install -c https://conda.binstar.org/jjhelmus pyart
conda install basemap
``` 

Py-ART should now be installed on your system.

Another method for installing Py-ART on Linux is to build the package from source.  See the [INSTALL.rst file](https://github.com/ARM-DOE/pyart/blob/master/INSTALL.rst) for instructions.
