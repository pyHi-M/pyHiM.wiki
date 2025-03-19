# trace_stats.py

This script reads a chromatin trace file and computes basic statistics:
- Number of unique ROIs
- Number of unique chromatin traces

Usage:
```
    python trace_stats.py --input trace_file.ecsv
```

Example:
```
trace_stats.py --input traces_KC_AB_merged.ecsv

$ Importing table from pyHiM format
Successfully loaded trace table: traces_KC_AB_merged.ecsv
Statistics for traces_KC_AB_merged.ecsv:
- Number of unique ROIs: 26
- Number of unique chromatin traces: 7573
```