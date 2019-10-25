# Main procedure to do benchmark analysis
1) Get microscopy, hab_in_vitro, and hab_in_situ data [summer2019, 2017_2019]
2) Deploy the model on the hab_in_vitro, hab_in_situ csv file data
3) Take the predictions and merge it with the csv file
4) Create a density csv file with all three datapoints
5) Plot the sampling correlation graph

# Data Preparation
micro_image.csv
spc_image.csv

### Naming Convention and File Structure
When conducting the benchmark analysis, there are four types of files to produce, along with an additional log. An example of such files are given below, included with a naming convention breakdown.
```
├── Density-20Class_summer2019.csv
├── Density-20Class_summer2019.log
├── Invitro-20Class_summer2019.csv
├── Micro-20Class_summer2019.csv
└── Insitu-20Class_summer2019.csv
```
The naming convention should follow `<TYPE>-[<class>|<HAB>]_<START_DATE>-<END_DATE>.csv`
Types can be the following `[Density, Invitro, Micro, Insitu]`

The current main directories for these benchmark analysis are the following:
- `/data6/lekevin/hab-master/hab_rnd/experiments/exp_hab20_2017_2019`
- `/data6/lekevin/hab-master/hab_rnd/experiments/exp_hab20_summer2019`


## CSV File Formatting
#### Microscopy
The microscopy csv can be generated from the data in the HAB_data google drive. There doesn't need to be any modification for the csv file, except the date formatting and column name.

#### Invitro / Insitu
The csv file generated from the merge of the original dataset csv and predictions json file is sufficient enough to create a density csv. Below is an example to do this merge and copy it to the desired experiment directory.
```
    import shutil
    json_fname = '/data6/phytoplankton-db/csv/predictions_20191023014520.json'
    csv_fname = '/data6/phytoplankton-db/csv/hab_in_situ_2017_2019.csv'
    classes = '/data6/lekevin/hab-master/hab_rnd/hab-ml/experiments/hab_model_v1:20191023/train_data.info'
    spc = SPCParser(csv_fname=csv_fname, json_fname=json_fname, classes=classes, save=True)
    csv_fname = '/data6/phytoplankton-db/csv/hab_in_situ_2017_2019-predictions.csv'
    target = '/data6/lekevin/hab-master/hab_rnd/experiments/exp_hab20_2017_2019/Insitu-20Class_2017_2019.csv'
    shutil.copy(csv_fname, target)
    print(f'SUCCESS: copied to {target}')
```

# Getting spc_image
In order to retrieve the spc images for prediction, you can download the images to your directory with spici. In order to use spici, you must provide a list of time periods of when you want to pull images from.

For our experiment purposes, we're pulling 17 minutes before and after the time collected, so we set up a small function to create this time period txt. Here's how we can execute it. This is also from the size range of 0.03 to 0.07. The dateformatting is `%Y%m%d`

```
from prepare_db.create_csv import create_time_period_csv
# Third party imports
import numpy as np
import pandas as pd
output_csv_1719='/data6/lekevin/hab-master/hab_rnd/experiments/exp_hab20_2017_2019/time_period_2017_2019.txt'
micro_csv_1719='/data6/lekevin/hab-master/hab_rnd/experiments/exp_hab20_2017_2019/Micro-20Class_2017_2019.csv'
output_csv_summer19='/data6/lekevin/hab-master/hab-rnd/experiments/exp_hab20_summer2019/hab_in_situ/time_period_summer19.txt'
micro_csv_summer19='/data6/lekevin/hab-master/hab-rnd/experiments/exp_hab20_summer2019/hab_in_situ/hab_in_situ_summer19_times.csv'
create_time_period_csv(output_csv_1719, micro_csv_1719, datefmt='%Y%m%d', offset_min=17, min_camera=0.03, max_camera=0.07)
create_time_period_csv(output_csv_summer19, micro_csv_summer19, datefmt='%Y%m%d', offset_min=17, min_camera=0.03, max_camera=0.07)
```

Below is an example of the query file it will create:
```
2018-01-02 08:50:00,2018-01-02 11:50:00,0.03,0.07,SPCP2
2018-01-08 09:20:00,2018-01-08 12:20:00,0.03,0.07,SPCP2
2018-01-16 09:06:00,2018-01-16 12:06:00,0.03,0.07,SPCP2
```

Current time period txt files available:
```
* /data6/lekevin/hab-master/hab_rnd/experiments/exp_hab20_summer2019/hab_in_situ/time_period_summer19.txt
* /data6/lekevin/hab-master/hab_rnd/experiments/exp_hab20_2017_2019/time_period_2017_2019.txt
```
These are mostly used for grabbing the hab_in_situ data. Not considered for the in vitro.

## Using SPICI
To access the data for the summer2019 data, 0725 data, and 2017_2019 data, run the commands below.
```
root_dir=/data6/lekevin/hab-master/hab-rnd/experiments/exp_hab20_2017_2019
data_dir=/data6/phytoplankton-db
python spc_go.py --search-param-file="$root_dir/time_period_2017_2019.txt" --image-output-path="$data_dir/hab_in_situ/images/2017_2019" --meta-output-path="$data_dir/csv/hab_in_situ_2017_2019.csv" -d

root_dir=/data6/lekevin/hab-master/hab-rnd/experiments/exp_hab20_summer2019/hab_in_situ
data_dir=/data6/phytoplankton-db
python spc_go.py --search-param-file="$root_dir/time_period_summer19.txt" --image-output-path="$data_dir/hab_in_situ/images/summer2019" --meta-output-path="$data_dir/csv/hab_in_situ_summer2019.csv" -d

root_dir=/data6/lekevin/hab-master/hab-rnd/experiments/exp_20190725
python spc_go.py --search-param-file="$root_dir/time_period_20190725.txt" --image-output-path="$data_dir/hab_in_situ/images/20190725" --meta-output-path="$data_dir/csv/hab_in_situ_20190725.csv" -d

```
hab_in_situ_summer2019: Total ROIs: Downloaded 30274 images in 0:00:50.823369 (595 images/sec) [0.03-0.07] (offset 17*2)
hab_in_situ_2017_2019: Total ROIs: Downloaded 73809 images in 0:01:50.183502 (669 images/sec) [0.03-0.07] (offset 17*2)

# Deploying the classifier
Make sure to have downloaded a pretrained model before using `download_pretrained.py`. This will store the model in your `model` directory of `hab-ml`.

```
python download_pretrained.py
```
Moving on, you can deploy the model. Currently we are using the model below, in the following format:
`/data6/lekevin/hab-master/hab_rnd/hab-ml/experiments/hab_model_v1:20191023/`

We'll need to run the model on 3-4 datasets:
1) hab_in_situ_summer2019.csv
2) hab_in_vitro_summer2019.csv
3) hab_in_situ_2017_2019.csv
4) hab_in_situ_20190725.csv

```
deploy_data=/data6/phytoplankton-db/csv/field_2018.csv
model_dir='/data6/lekevin/hab-master/hab-spc/experiments/proro_run'
python main.py --mode deploy --batch_size 16 --deploy_data $deploy_data --model_dir $model_dir
```

# Creating the density data
Make sure to select the correct `spc_v` under `main()`. The csv file afterwards should be sufficient enough to generate a sampling correlation plot.
```
python create_csv.py
```

# Plotting the sampling correlation plot
First we load the dataset using `load_density_data`, then second, we `plot_sampling_correlation()`. That's it.
```
version = '-20Class_summer2019'
data_dir = '/data6/lekevin/hab-master/hab_rnd/experiments/exp_hab20_summer2019'
csv_fname = os.path.join(data_dir, 'Density{}.csv')
df = load_density_data(csv_fname.format(version))

plot_sampling_correlation(smpl='invitro_vs_insitu', df=df, plot_classes=False, compute_log_scale=True, t='200s', verbose=True)
plot_sampling_correlation(smpl='micro_vs_insitu', df=df, plot_classes=False, compute_log_scale=True, t='200s', verbose=True)
plot_sampling_correlation(smpl='micro_vs_invitro', df=df, plot_classes=False, compute_log_scale=True, t='200s', verbose=True)
```