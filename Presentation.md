mySoRadfit is a set of tools to fit observations using radiative transfer codes.

# Requirements
The code requires the [`myutils`](https://github.com/folguinch/myutils) library as well as:
* numpy
* astropy
* hyperion

# Current status
So far the focus has been on developing an intelligent way to create a refined grid for fully 3-D models given a density distribution. 

# Goals
The main goals for the code are:
* Model regions with more than one source in the region.
* Use Bayesian analysis and MCMC to fit the models to data.
