## Installing the FSPS models

We need to calculate magnitudes. If we have the stellar mass and star formation history, we can use a stellar population synthesis model to do this. For convenience, we use the Conroy et al. 2020 FSPS model - this is a FORTRAN codebase callable by python. We can download from GitHub and use the python binding to do this. 

First we need to clone the code,

```
git clone https://github.com/cconroy20/fsps.git
```

and define the environment variable `SPS_HOME` in either `.bashrc`

```
setenv SPS_HOME /path/to/fsps/
```

or in `.zshrc`

```
export SPS_HOME="/path/to/fsps/
```

We can then install `fsps` to use it with python,

```
python -m pip install fsps
```

and if you need to set `SPS_HOME` in your notebook, you can do this using,

```
%env SPS_HOME=/path/to/fsps/
```
