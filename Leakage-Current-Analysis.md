```python 
import numpy as np
import matplotlib.pyplot as plt
from nudetect import Leakage

leak = Leakage('raw_data/20180820_H120_leakage',
    data_dir='processed_data/{}',
    plot_dir='plots/{}',
    detector='H120',
    temps={-10, -5, 0, 5})


#
# Processing Data
#

leak.gen_leakage_maps()


#
# Plotting Data
#

plot_leak_maps()
plot_leak_hists()

plot_line_current()
plot_line_outliers()
```