# localization_merge.py

localization_merge.py
=====================

Description:
-----------
A utility script for merging multiple localization files into a single consolidated output.
This script is designed to work with localization tables containing spatial coordinates
and related metadata for microscopy or imaging analysis.

The script takes localization files as input via stdin (e.g., through piping or redirection)
and merges them into a single output file. It preserves all data from the original files
while combining them into one comprehensive table.

Usage:
-----
    $ cat file_list.txt | python localization_merge.py [options]
    $ ls *.ecsv | python localization_merge.py [options]
    $ find . -name "*.ecsv" | python localization_merge.py [options]

Arguments:
---------
    -o, --output_file    Name of the output file (default: merged_localizations.ecsv)
    -O, --output_folder  Path to the output folder (default: current directory)

Examples:
--------
1. Merge all .ecsv files in the current directory and save to the default output:
   $ ls *.ecsv | python localization_merge.py

2. Merge specific files and save with a custom name:
    $ echo -e "file1.ecsv\nfile2.ecsv\nfile3.ecsv" | python localization_merge.py -o combined.ecsv

3. Merge files and save to a specific directory:
    $ find ./data -name "loc_*.ecsv" | python localization_merge.py -O ./results -o merged.ecsv

4. Process files listed in a text file:
    $ cat files_to_merge.txt | python localization_merge.py

Notes:
-----
- The script requires the LocalizationTable class from the imageProcessing module
- Input files must be in a format readable by the LocalizationTable.load() method
- Output is saved in ECSV (Enhanced Character Separated Values) format
- The script reports the number of localizations in each file and the final merged file

