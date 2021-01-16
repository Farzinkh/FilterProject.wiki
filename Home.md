### Schematic maker for LC,RC & RLC electronic filters

please install [Anaconda](http://www.anaconda.com/products/individual) and download program [V1.0 master](https://github.com/Farzinkh/FilterProject/archive/master.zip) and extract it wherever you want and `cd FilterProject`
then choose one of this sequence to set your environment:

_first_ : use prebuild environmrnt and clone filterproject.yml as your environment.

`conda env create --name <envname> -f filterproject.yml`

_second_ :create new environment by this command

`conda create --name <envname> --file requirements.txt python=3.7`

and run program by `python Filtermaker.py`

if you are interested in this project and want to do any changes or development or debuging please feel free to use it. 
last verion : [V1.0 master](https://github.com/Farzinkh/FilterProject/archive/v1.0.zip)
good luck

TO DO: 

    p(s)*p(-s) needs to be completed it is not executive