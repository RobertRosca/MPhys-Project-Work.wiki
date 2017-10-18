# HEASoft-Related Notes


HEASoft install is described here: https://heasarc.gsfc.nasa.gov/lheasoft/install.html

NuSTAR quick guide: https://heasarc.gsfc.nasa.gov/docs/nustar/analysis/nustar_quickstart_guide.pdf

NuSTAR full guide: https://heasarc.gsfc.nasa.gov/docs/nustar/analysis/nustar_swguide.pdf

When downloading the HEASoft packages **make sure to tick `Caltools` and `Futils`** as well as `NuSTAR` (or just tick  the whole general use section, file around 2GB in size) under the `Mission-Specific Tools` heading

## Setup

Sometimes the `./configure` command fails to run on all required folders, may have to manually go to a folder and run `./configure` there, then go back to the main `heasoft/BUILD_DIR` folder and run `./configure` again

Added line to `headas-init.sh` to set HEAEDAS directory on run:

`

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

### Introduction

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

***

The folder codes (e.g. `nu10012001002`) aren't random or just date-based:

nuObservationID [M][xx]_[ll].ss

where:
* 'nu' is a prefix to indicate the mission name (NuSTAR);
* 'ObservationID' is a 11 digits number to identify the observation (hereafter obsID);
* 'M' is a one character string that identifies the focal Plane Module (A or B);
* 'xx' is a code to identify the observing mode as defined below:
  * 01 (SCIENCE): normal observing scientific mode;
  * 02 (OCCULTATION): Earth in the field of view;
  * 03 (SLEW): data taken during a spacecraft slew;
  * 04 (SAA): South Atlantic Anomaly passages;
  * 05 (CALIBRATION): on-board calibration radioactive source in the field of view;
  * 06 (SCIENCE_SC): attitude reconstruction from the spacecraft bus star trackers;
* 'll' indicates for event files the processing level ('uf' for Level 1 and Level 1a files, 'cl' for Level 2 files).
* For other data files it describes their content (e.g. 'met' for raw metrology data, 'mast' for mast aspect
* solution file, 'ex' for exposure maps);
* 'ss' is the file extension and indicates the data type (e.g. 'evt' for event files, 'img' for sky images, 'hk'
* for housekeeping files, 'lc' for light-curves, 'pha' for energy spectra)

Past this the full data and file structure isn't too important

### Data Calibration

Setting up the calibration software is described here: https://heasarc.gsfc.nasa.gov/docs/heasarc/caldb/install.html

Nothing else to add past the instructions

NuSTAR instrument is `FPM`

Using `nupipeline` runs **all calibration** on the raw data sequentially, command is as follows:

`nupipeline indir=/data_folder/nuObservationID/ steminputs=nuObservationID outdir=./data_calib_folder`

If currently in the nuObservarionID folder, using `${PWD##*/}` gives the name of the folder. So if in `/Documents/nustar/nustar_archive/80001020002`, entering `${PWD##*/}` gives `80001020002: command not found`

Instead of typing in `steminputs=nuObservationID` manually, can type in `steminputs=nu${PWD##*/}`:

`nupipeline indir=./ steminputs=nu${PWD##*/} outdir=./out`

Full documentation goes into details for how each step works if needed

### Data Analysis

Once done the output folder will contain one (or more) `nuObservationID.evt` file(s), running `ds9 nuObservationID.evt` opens ds9 to view the image

To view the detection for individual pixels use `fdump` command to dump the raw data from `.fits` files