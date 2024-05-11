# read_lines.py

## `read_JPLQ(mol_name)`
Get the partion value data for a specified molecule from JPL database\
&emsp; **Parameters:**\
&emsp; * *mol_name* (str): name of the molecule as it is listed in JPL, including the tag\
&emsp; **Returns:**\
&emsp; * *temp* (np.array)[K]: temperature values for the associated partition function value\
&emsp; * *log_Q* (np.array): Log base 10 of partition function values

## `read_JPL(mol_name, min_freq, max_freq)`
Get the spectroscopic data for a specific molecule from JPL database\
&emsp; **Parameters:**\
&emsp; * *mol_name* (str): name of the molecule as it is listed in JPL, excluding the tag\
&emsp; * *min_freq* (float)[GHz]: the minimum rest frequency wanted\
&emsp; * *max_freq* (float)[GHz]: the maximum rest frequency wanted\
&emsp; **Returns:**\
&emsp; * *spec_data* (astropy data table): table will consist columns for the rest frequency (MHz), energy of the upper energy state\
&emsp; (K), degeneracy of the upper state, and the einstein A coefficient (1/s)

## `read_CDMSQ(mol_name)`
Get the partion value data for a specified molecule from CDMS database\
&emsp; **Parameters:**\
&emsp; * *mol_name* (str): name of the molecule as it is listed in CDMS, including the tag\
&emsp; **Returns:**\
&emsp; * *temp* (np.array)[K]: temperature values for the associated partition function value\
&emsp; * *log_Q* (np.array): Log base 10 of partition function values

## `read_CDMS(mol_name, min_freq, max_freq)`
Get the spectroscopic data for a specific molecule from CDMS database\
&emsp; **Parameters:**\
&emsp; * *mol_name* (str): name of the molecule as it is listed in CDMS, excluding the name. Only the tag\
&emsp; * *min_freq* (float)[GHz]: the minimum rest frequency wanted\
&emsp; * *max_freq* (float)[GHz]: the maximum rest frequency wanted\
&emsp; **Returns:**\
&emsp; * *spec_data* (astropy data table): table will consist columns for the rest frequency (MHz), energy of the upper energy state\
&emsp; (K), degeneracy of the upper state, and the einstein A coefficient (1/s)