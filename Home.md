Welcome to the Astro5470_Project wiki!

The project is comprised of three files: rad_trans.py, read_lines.py, and miscell.py

* rad_trans.py contains functions that are used to compute the equations for the radiative transfer model
* read_lines.py contains functions needed to get the spectroscopic data from databases like CDMS (Cologne Database for Molecular Spectroscopy) and JPL (JPL Molecular Spectroscopy)
* miscell.py contains a set of miscellaneous function that are needed for other tasks, such as getting the FWHM and velocity offset of a line and functions needed to plot a rotational diagram

## read_lines.py

### read_JPLQ(mol_name)
Get the partion value data for a specified molecule from JPL database\
&emsp; **Parameters:**\
&emsp; * *mol_name* (str): name of the molecule as it is listed in JPL\
&emsp; **Returns:**\
&emsp; * *temp* (np.array)[K]: temperature values for the associated partition function value\
&emsp; * *log_Q* (np.array): Log base 10 of partition function values

### read_JPL(mol_name, min_freq, max_freq)
Get the spectroscopic data for a specific molecule from JPL database\
&emsp; **Parameters:**\
&emsp; * *mol_name* (str): name of the molecule as it is listed in JPL\
&emsp; * *min_freq* (float)[GHz]: the minimum rest frequency wanted\
&emsp; * *max_freq* (float)[GHz]: the maximum rest frequency wanted\
&emsp; **Returns:**\
&emsp; * *spec_data* (astropy data table): table will consist columns for the rest frequency (MHz), energy of the upper energy state (K), degeneracy of\
&emsp; the upper state, and the einstein A coefficient (1/s)

### read_CDMSQ(mol_name)
Get the partion value data for a specified molecule from CDMS database\
&emsp; **Parameters:**\
&emsp; * *mol_name* (str): name of the molecule as it is listed in CDMS\
&emsp; **Returns:**\
&emsp; * *temp* (np.array)[K]: temperature values for the associated partition function value\
&emsp; * *log_Q* (np.array): Log base 10 of partition function values

### read_CDMS(mol_name, min_freq, max_freq)
Get the spectroscopic data for a specific molecule from CDMS database\
&emsp; **Parameters:**\
&emsp; * *mol_name* (str): name of the molecule as it is listed in CDMS\
&emsp; * *min_freq* (float)[GHz]: the minimum rest frequency wanted\
&emsp; * *max_freq* (float)[GHz]: the maximum rest frequency wanted\
&emsp; **Returns:**\
&emsp; * *spec_data* (astropy data table): table will consist columns for the rest frequency (MHz), energy of the upper energy state (K), degeneracy of\
&emsp; the upper state, and the einstein A coefficient (1/s)