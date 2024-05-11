#miscell.py

## `gaussian(x, a, b, c)`
Compute a gaussian curve from the given parameters\
&emsp; **Parameters:**\
&emsp; * *x* (float): x axis value\
&emsp; * *a* (float): height of the gaussian curve\
&emsp; * *b* (float): width of the curve\
&emsp; * *c* (float): x position of the peak of the curve\
&emsp; **Returns:**\
&emsp; * *y* (float): y value of the gaussain curve at the given x position\

## `inv_gaussian(y, a, b, c)`
Inverse of a Gaussian. Input y to get the corresponding x value.\
&emsp; **Parameters:**\
&emsp; * *y* (float): y axis value\
&emsp; * *a* (float): height of the gaussian curve\
&emsp; * *b* (float): width of the curve\
&emsp; * *c* (float): x position of the peak of the curve\
&emsp; **Returns:**\
&emsp; * *x* (float): x value of the gaussian curve at the given y position\

## `get_FWHM(param)`
Compute the full width at half maximum of a gaussian\
&emsp; **Parameters:**\
&emsp; * *param* (list/tuple): list of parameters of the gaussian. The list of parameters must be in this order: a, b, c. Refer above to see definitions of the parameters\
&emsp; **Returns:**\
&emsp; * *FWHM_vel* (float)[km/s]: full width at half maximum in km/s\

## `get_vel_shift(freq, rest_freq)`
Compute the velocity shift of a transition using the peak frequency(x-axis) of a gaussian and its rest frequency.\
&emsp; **Parameters:**\
&emsp; * *freq* (float)[Hz]: the frequency where the gaussian has its peak\
&emsp; * *rest_freq* (float)[Hz]: the rest frequency of the gaussian's peak\
&emsp; **Returns:**\
&emsp; * *vel_shift* (float)[km/s]: velocity shift between the observed and rest frequency peak in km/s\

## `Nup(rest_freq, Aij, integ_temp)`
Compute the column density of the upper state of a transition\
&emsp; **Parameters:**\
&emsp; * *rest_freq* (float)[Hz]: rest frequency of the emission of the transition\
&emsp; * *Aij* (float)[1/s]: Einstein A coefficient of the transition\
&emsp; * *integ_temp* (float)[K*Hz]: integrated intensity of the emission of the transition. The area under the gaussian\
&emsp; **Returns:**\
&emsp; * *Nup* (float)[m^-2]: column density of the upper state\

## `area_under_gauss(param)`
Get the area under a gaussian (integrated intensity) from the gaussian's parameters\
&emsp; **Parameters:**\
&emsp; * *param* (list/tuple): list of parameters of the gaussian. The list of parameters must be in this order: a, b, c. Refer above to see definitions of the parameters\
&emsp; **Returns:**\
&emsp; * *tot_area* (float)[Hz*K]: area under the gaussian curve or integrated intensity\

## `ln_Nu_gu(rest_freq, Aij, gup, tot_area)`
Compute ln(Nu/gup) in cm^-2\
&emsp; **Parameters:**\
&emsp; * *rest_freq* (float)[Hz]: rest frequency of the emission of the transition\
&emsp; * *Aij* (float)[1/s]: Einstein A coefficient of the transition\
&emsp; * *gup* (float): degeneracy of the upper state of the transition\
&emsp; * *tot_area* (float)[K*Hz]: integrated intensity of the emission of the transition. The area under the gaussian\
&emsp; **Returns:**\
&emsp; * *ln(Nu/gu)* (float)[cm^-2]: natural log of the column density of the upper state divided by the degeneracy of the upper state\

