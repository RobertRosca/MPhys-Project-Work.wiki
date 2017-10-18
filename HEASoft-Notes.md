# HEASoft-Related Notes

## Setup

Sometimes the `./configure` command fails to run on all required folders, may have to manually go to a folder and run `./configure` there, then go back to the main `heasoft/BUILD_DIR` folder and run `./configure` again

Added following to `./bash_aliases`:

`alias heainit='echo "Running from ~/.bash_aliases" ; source /home/robert/Documents/heasoft-6.22.1/x86_64-unknown-linux-gnu-libc2.23/headas-init.sh`

`alias caldbinit='echo "Running from ~/.bash_aliases" ; source /home/robert/Documents/nustar/caldb/software/tools/caldbinit.sh'`

Using `source` instead of `export` to get variables into correct sub-shell

## Data Sources

NuSTAR data FTP:

ftp://heasarc.gsfc.nasa.gov/nustar/

Caldb FTP:

ftp://heasarc.gsfc.nasa.gov/caldb/data/nustar

## Data Processing

Three main processing stages:

1. **Data Calibration**: FITS formatted data (raw downloaded data) processed into calibrated data
1. **Data Screening**: Calibrated data filtered using various methods depending on instrument
1. **Products Extraction**: Use calibrated, filtered data for research

Effectively leads to three (ish) 'levels' of data:

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Level 0: Raw Telemetry packets;

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Level 1: Telemetry formatted in FITS format;

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Level 1a: Calibrated Events Files;

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Level 2: Cleaned and Calibrated Event Files;

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Level 3: High-level Scientific Products (e.g. light-curves, energy spectra, sky images)