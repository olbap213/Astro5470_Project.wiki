Welcome to the Astro5470_Project wiki!

For this project I created a piece of code that can compute the radiative transfer model of molecular emission assuming LTE. This replicates the functionality of a commonly used software in astrochemistry, Weeds, which I will be comparing my code to. My code will allow the user to manually fit the synthetic spectra produced by the radiative transfer model by being able to freely adjust parameters of the model, such as the total column density, excitation temperature, FWHM, and the velocity offset of molecules. 

The project is comprised of three files: rad_trans.py, read_lines.py, and miscell.py

* rad_trans.py contains functions that are used to compute the equations for the radiative transfer model
* read_lines.py contains functions needed to get the spectroscopic data from databases like CDMS (Cologne Database for Molecular Spectroscopy) and JPL (JPL Molecular Spectroscopy)
* miscell.py contains a set of miscellaneous function that are needed for other tasks, such as getting the FWHM and velocity offset of a line and functions needed to plot a rotational diagram

Files needed:
* beam_min_max.txt: column one must have the major axis of the beam size, and second column must have the minor axis of the beam size. Each row would be the major axis and minor axis of the beam for a single spectra
* rms_K.txt: a column of all the rms noise level for each spectra in Kelvin
* spec_bounds.txt: each row is the minimum and maximum frequency in the range of the spectrum. 