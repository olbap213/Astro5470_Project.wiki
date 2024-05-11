# rad_trans.py

## `Q(T, T_list, log_Q)`
Given discrete partition function values, computes partition function at any given temperature via interpolation\
&emsp; **Parameters:**\
&emsp; * *T* (float) [K]: temperature where the partition function is going to be computed\
&emsp; * *T_list* (np.array; floats) [K]: array of temperature data\
&emsp; * *log_Q* (np.array; floats): array of partition function values in log base 10\
&emsp; **Returns:**\
&emsp; * *Q* (np.array)[K]: temperature values for the associated partition function value

## `sigma(rest_freq, FWHM)`
Return the line width of gaussian in freq units\
&emsp; **Parameters:**\
&emsp; * *rest freq* (float) [Hz]: rest frequency of the transition\
&emsp; * *FWHM* (float) [m/s]: Full Width at Half Maximum of the transition\
&emsp; **Returns:**\
&emsp; * *sigma* (float)[Hz]: Full Width at Half Maximum of the transition

## `vel_shift(vlsr, rest_freq)`
Return difference between the rest frequency and velocity-shifted (observed) frequency\
&emsp; **Parameters:**\
&emsp; * *vlsr* (float) [m/s]: velocity of the source relative to the local standard of rest\
&emsp; * *rest_freq* (float) [Hz]: rest frequency of the transition\
&emsp; **Returns:**\
&emsp; * *vel_shift* (float)[Hz]: difference between the rest frequency and velocity-shifted (observed) frequency

## `line_profile(freq, rest_freq, FWHM, vlsr)`
Returns the gaussian line profile\
&emsp; **Parameters:**\
&emsp; * *freq* (np.array; float) [m/s]: a range of frequency that will serve as the x axis to the line profile\
&emsp; * *rest_freq* (float) [Hz]: rest frequency of the transition\
&emsp; * *FWHM* (float)[m/s]: Full Width at Half Maximum of the transition\
&emsp; * *vlsr* (float) [m/s]: velocity of the source relative to the local standard of rest\
&emsp; **Returns:**\
&emsp; * *line_profile* (float)[Hz]: difference between the rest frequency and velocity-shifted (observed) frequency

## `opt_depth(freq, Ntot, T, T_list, log_Q, rest_freq, FWHM, vlsr, Aij, gu, Eup)`
Compute the Optical Depth\
&emsp; **Parameters:**\
&emsp; * *freq* (np.array; float) [m/s]: a range of frequency that will serve as the x axis to the line profile\
&emsp; * *Ntot* (float) [m^-2]: temperature where the partition function is going to be computed\
&emsp; * *T* (float) [K]: temperature where the partition function is going to be computed\
&emsp; * *T_list* (np.array; floats) [K]: array of temperature data\
&emsp; * *log_Q* (np.array; floats): array of partition function values in log base 10\
&emsp; * *rest_freq* (float) [Hz]: rest frequency of the transition\
&emsp; * *FWHM* (float)[m/s]: Full Width at Half Maximum of the transition\
&emsp; * *vlsr* (float) [m/s]: velocity of the source relative to the local standard of rest\
&emsp; * *Aij* (float) [1/s]: einstein A coefficient belonging to the transition\
&emsp; * *gu* (float): degeneracy of the upper state\
&emsp; * *Eup* (float) [K]: energy of the upper state\
&emsp; **Returns:**\
&emsp; * *tau* (float): Optical Depth

## `beam_dilution(source_size, bmax, bmin)`
Compute the Beam Dilution Factor\
&emsp; **Parameters:**\
&emsp; * *source_size* (float) [arcsec]: the radius of the size of the source's emission\
&emsp; * *bmax* (float) [m/s]: major axis of the beam size\
&emsp; * *bmin* (float) [m/s]: minor axis of the beam size\
&emsp; **Returns:**\
&emsp; * *bdf* (float): beam dilution factor 

## `brightness_temp(freq, Ntot, T, FWHM, vlsr, param)`
Compute the Beam Dilution Factor\
&emsp; **Parameters:**\
&emsp; * *freq* (np.array; float) [Hz]: a range of frequency that will serve as the x axis to the line profile\
&emsp; * *Ntot* (float) [m^-2]: temperature where the partition function is going to be computed\
&emsp; * *T* (float) [K]: excitation temperature of the molecule\
&emsp; * *FWHM* (float)[m/s]: Full Width at Half Maximum of the transition\
&emsp; * *vlsr* (float) [m/s]: velocity of the source relative to the local standard of rest\
&emsp; * *param* (list): list containing the many number of parameters belonging to a single transition. The list must have these value in this order: T_list, log_Q, rest_freq, Aij, gu, Eup, back_T, source_size, bmax, bmin. For details on these paramters, refer to `opt_depth()`\
&emsp; **Returns:**\
&emsp; * *bdf* (float): beam dilution factor 

## `rad_trans(dbname, molname, freq, Ntot, T, FWHM, vlsr, size=1)`
Compute the radiative transfer model for all lines belonging to a molecule\
&emsp; **Parameters:**\
&emsp; * *dbname* (str): name of the database. Options are 'CDMS' or 'JPL'\
&emsp; * *molname* (str): name of the molecule as it appears in the selected database\
&emsp; * *freq* (np.array; float) [MHz]: a range of frequency that will serve as the x axis to the model\
&emsp; * *Ntot* (float) [cm^-2]: temperature where the partition function is going to be computed\
&emsp; * *T* (float) [K]: excitation temperature of the molecule\
&emsp; * *FWHM* (float)[km/s]: Full Width at Half Maximum of the transition\
&emsp; * *vlsr* (float) [km/s]: velocity of the source relative to the local standard of rest\
&emsp; * *size* (float) [arcsec][optional]: the radius of the size of the source's emission. Default is 1 arcsec\
&emsp; **Returns:**\
&emsp; * *rad_trans* (np.array; float)[K]: an array of the synthetic spectra computed from the radiative transfer model