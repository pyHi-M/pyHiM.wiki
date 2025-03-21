# trace_pearsons.py

## Description
A script for comparing multiple chromatin trace tables by computing pairwise distances
between barcode combinations and quantifying similarity via Pearson correlation.

This tool is useful for analyzing the structural similarity between different chromatin
trace datasets, helping to identify patterns and relationships in chromatin organization
across multiple samples or conditions.

## Usage
```bash
$ ls *ecsv | python trace_pearsons.py [options]
$ find . -name "*.ecsv" | python trace_pearsons.py [options]
```

## Arguments
- `--output` - Output filename for the correlation matrix plot (default: trace_correlation_matrix.png)

## Output
- A Pearson correlation matrix plot comparing all input trace tables
- Terminal output showing the numerical correlation values

## Notes
- Input files must be in ECSV format compatible with ChromatinTraceTable
- The script identifies unique parts of filenames to create readable labels in the plot
- Correlation is calculated based on the spatial distances between barcode pairs