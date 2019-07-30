# Data Preparation
micro_image.csv
spc_image.csv

### Naming Convention and File Structure
When conducting the benchmark analysis, there are four types of files to produce, along with an additional log. An example of such files are given below, included with a naming convention breakdown.
```
├── Density-Prorocentrum_20190523-0610.csv
├── Density-Prorocentrum_20190523-0610.log
├── LAB-Prorocentrum_20190523-0610.csv
├── Micro-Prorocentrum_20190523-0610.csv
└── SPC-Prorocentrum_20190523-0610.csv
```
The naming convention should follow `<TYPE>-[<class>|<HAB>]_<START_DATE>-<END_DATE>.csv`
Types can be the following `[Density, LAB, Micro, SPC]`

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

Below is an example of the query file it will create:
```
2018-01-02 08:50:00,2018-01-02 11:50:00,0.03,0.07,SPCP2
2018-01-08 09:20:00,2018-01-08 12:20:00,0.03,0.07,SPCP2
2018-01-16 09:06:00,2018-01-16 12:06:00,0.03,0.07,SPCP2
```

## Using SPICI
```
python spc_go.py --search-param-file="$root_dir/experiments/hab_fieldv2/micro_time_period.txt" --image-output-path=/data6/phytoplankton-db/hab_in_situ/hab_field/field_2018 --meta-output-path=/data6/phytoplankton-db/csv/field_2018.csv -d
```
The script downloaded 204419 images in 0:05:33.415459 (613 images/sec)

# Deploying the classifier
Make sure to have downloaded a pretrained model before using `download_pretrained.py`. This will store the model in your `model` directory of `hab-ml`.

```
python download_pretrained.py
```
Moving on, you can deploy the model
```
deploy_data=/data6/phytoplankton-db/csv/field_2018.csv
model_dir='/data6/lekevin/hab-master/hab-spc/experiments/proro_run'
python main.py --mode deploy --batch_size 16 --deploy_data $deploy_data --model_dir $model_dir
```

# Creating the density data
```
root_dir = 'rawdata' if rel_dir_flag else '/data6/lekevin/hab-master/hab-rnd/rawdata'
print('Creating density data')
micro_csv = os.path.join(root_dir, "Micro-all_data.csv")
image_csv = os.path.join(root_dir, "SPC-all_data.csv".format(spc_v))
create_density_csv(output_dir=root_dir, micro_csv=micro_csv, image_csv=image_csv,
                   log_fname='Density17-18-all_data.log',
                   csv_fname='Density17-18-all_data.csv',
                   gtruth_available=False)
```