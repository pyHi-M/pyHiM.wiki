# update trace_filter.py to add spot intensity filtering

Updated `trace_filter.py` to now be able to filter spot intensities in a trace file.

Of course, a corresponding localizations table needs to be provided!

See functionality below:

## trace_filter.py - Chromatin Trace Filtering Utility

### Description:

This script processes and filters chromatin trace files based on various criteria:
- Spatial coordinates (x, y, z)
- Minimum number of barcodes per trace
- Duplicate spot removal
- Barcode-specific filtering
- Label-based filtering
- Localization intensity thresholding

The script can process single files or multiple files via pipe input.

### Arguments:
Basic Arguments:
    --input             Path to input trace file (.ecsv format)
    --output            Tag to add to the output filename (default: "filtered")
    --pipe              Read trace file list from stdin (for batch processing)

Filtering Options:
    --N_barcodes        Minimum number of barcodes per trace (default: 2)
    --clean_spots       Remove spots with same UID and repeated barcodes within traces
    --remove_barcode    Comma-separated list of barcode IDs to remove (e.g., "1,2,3")

Coordinate Filtering:
    --x_min, --x_max    X-coordinate limits (default: 0 to infinity)
    --y_min, --y_max    Y-coordinate limits (default: 0 to infinity)
    --z_min, --z_max    Z-coordinate limits (default: 0 to infinity)

Label Filtering:
    --label             Keep only traces with this label
    --remove_label      When used with --label, removes traces with the label instead of keeping them

Intensity Filtering:
    --localization_file Path to localization table (.ecsv format)
    --intensity_min     Minimum intensity threshold for localizations

### Outputs:
--------
1. Filtered trace file (.ecsv) with naming convention:
    [original_filename]_[output_tag]_[label_tag].ecsv

2. For intensity filtering:
    - Histogram plots of localization intensities (before and after filtering)

3. For duplicate barcode cleaning:
    - Statistics plots (.png) showing number of spots with same barcode per trace

### Examples:
Basic filtering with spatial constraints and minimum barcode requirement
`$ python trace_filter.py --input Trace.ecsv --z_min 4 --z_max 5 --y_max 175 --output 'zy_filtered' --N_barcodes 3`

Remove duplicate spots and specific barcodes
`$ python trace_filter.py --input Trace.ecsv --clean_spots --remove_barcode 1,3,5`

Keep only traces with a specific label
`$ python trace_filter.py --input Trace.ecsv --label "region1"`

Remove traces with a specific label
`$ python trace_filter.py --input Trace.ecsv --label "region1" --remove_label`

Filter by localization intensity
`$ python trace_filter.py --input Trace.ecsv --localization_file Localizations.ecsv --intensity_min 1000`

Process multiple files via pipe
`$ ls *Trace.ecsv | python trace_filter.py --pipe --N_barcodes 3`