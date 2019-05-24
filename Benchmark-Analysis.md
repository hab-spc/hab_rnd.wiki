# Data Preparation
micro_image.csv
spc_image.csv

# Getting spc_image
In order to retrieve the spc images for prediction, you can download the images to your directory with spici. In order to use spici, you must provide a list of time periods of when you want to pull images from.

For our experiment purposes, we're pulling 1 1/2 hour before and after the time collected, so we set up a small function to create this time period txt. Here's how we can execute it.
```
from prepare_db.create_csv import create_time_period_csv
import os
root_dir = '/data6/lekevin/hab-master/hab-rnd'
micro_csv = os.path.join(root_dir, "rawdata/SIO_Prorocentrum_2018.csv")
output_csv = os.path.join(root_dir, 'experiments/hab_fieldv2/micro_time_period.txt')
create_time_period_csv(output_csv=output_csv, micro_csv=micro_csv)
```

## Using SPICI

