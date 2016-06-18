Welcome to the LENS-MODELING-CODE wiki!

This code allows the gravitational lens modelling of  grid-based data-set (e.g. CCD image).

# Features v1.0 are:

* Use single CCD data-set with given PSF, weight map (or noise value) and data-mask.
* Use diagonal covariance matrix build from weight map
* Use fits-format and ASCII input/output files
* Use a fixed rectangular source grid
* Use single lens plane and single power-law elliptical lens model plus external shear
* Do regularised source reconstruction that maximized the posterior and finds optimal regularisation
* Run an optimizer to find MAP solution 
* Use priors on the parameters (flat, Gaussian and log)
* Run Nested Sampling to find evidence and posterior PDFs
* Run MCMC to sample posterior PDFs. 
* Produce a standard set up output images (PDF/EPS, etc), numbers in file as well as fits files (lensed images, residuals data, source).
