# trace_splitter.py

This script processes a chromatin trace table and applies K-means clustering
to split traces when their radius of gyration exceeds a threshold.

Usage:
    python split_traces.py --input original_traces.ecsv --std_threshold 1.5 --num_clusters 3

Example:
    Given a chromatin trace table, this script:
      - Computes radius of gyration (Rg) for all traces.
      - Identifies traces with Rg larger than `mean + N * std_dev`.
      - Uses K-means to split these traces into `num_clusters`.
      - Saves the modified trace table with updated Trace_IDs.

Arguments:
    --input          Path to the input chromatin trace table (ECSV format).
    --output         (Optional) Path to save the modified trace file. Default: appends "_split".
    --std_threshold  Number of std deviations above mean Rg to split traces (default: 1.0).
    --num_clusters   Number of clusters for K-means (default: 2).

Dependencies:
    - numpy
    - sklearn.cluster (KMeans)
    - matrixOperations.chromatin_trace_table (for trace table management)
    - uuid (for unique Trace_ID generation)