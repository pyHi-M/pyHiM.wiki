# trace_correct_coordinates.py

This script corrects chromatin trace localization errors by adjusting the z-coordinate of barcodes
to minimize their deviation from the center of mass (CoM) of their respective traces.

Usage:
    python trace_correct_coordinates.py --input traces.ecsv --output traces_corrected.ecsv --max_iter 10 --tolerance 0.01

Algorithm:
    1) Compute the initial center of mass (CoM) for each chromatin trace.
    2) Iteratively adjust the z-coordinates of each barcode to minimize its distance to the CoM.
    3) Update the trace table and save the corrected version.

Arguments:
    --input      Path to the input chromatin trace table (ECSV format).
    --output     Path to save the corrected trace table (Default: appends "_corrected").
    --max_iter   Maximum number of iterations (default: 10).
    --tolerance  Convergence criterion: Stop if all barcode shifts are below this threshold (default: 0.01).

Dependencies:
    - numpy
    - astropy.table
