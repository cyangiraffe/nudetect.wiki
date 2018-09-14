```python
import numpy as np
import matplotlib.pyplot as plt
from nudetect import Noise

gain = np.loadtxt('processed_data/H120/gain.txt')

noise = Noise('raw_data/20180820_H120_noise_-10C_0V.fits',
    data_dir='processed_data/{}',
    plot_dir='plots/{}',
    detector='H120',
    voltage=0,
    temp=-10,
    gain=gain)


#
# Processing data
#

# Generating both count and FWHM data for each pixel. 

noise.gen_quick_maps(plot_subdir='pixels/noise_spectra')

noise.gen_full_maps()


#
# Plotting
#

# Plotting a pixel heatmap and histogram of count data wrt pixels.
noise.plot_pixel_map('Count')
noise.plot_pixel_hist('Count')

# Plotting a pixel heatmap and histogram using the FWHM of the 
# Gaussian fitted to the noise spectrum.
noise.plot_pixel_map('FWHM')
noise.plot_pixel_hist('FWHM')
```