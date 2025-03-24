# filtering trace tables by spot intensity

## copies localization files

```
localization_cp_files.py --files /home/marcnol/grey/ProcessedData_2024/Experiment_76_David_DNAFISH_HiM_HRKit_G1E_20240711/*/localize_3d/data/localizations_3D_barcode.dat --destination_folder .
```
## merges localization files

```
ls *dat | localization_merge.py 
```
## filters repeated spots while keeping only the one with highest intensity

``` 
trace_filter.py --input merged_traces.ecsv --N_barcodes 3 --clean_spots --remove_barcode 32,14,17 --localization_file merged_localizations.ecsv
```