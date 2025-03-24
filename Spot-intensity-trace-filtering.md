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

## Compare results

### Removing all repeated barcodes
![merged_traces_filtered_trace_statistics](https://github.com/user-attachments/assets/c355e091-d8d1-4194-9497-1fe65f6c5f64)
![merged_traces_filtered_barcode_detection](https://github.com/user-attachments/assets/fa6f0ab2-9ccb-45b5-a827-7715b8474921)

### Keeping only spot with highest intensity
![merged_traces_filtered_loc_trace_statistics](https://github.com/user-attachments/assets/4061a3bb-63b9-4f00-a166-b2e8427de8d9)
![merged_traces_filtered_loc_barcode_detection](https://github.com/user-attachments/assets/556e1695-030a-41e9-ab8a-91fb4ca6c876)


