# Footprint mapping tool
The flux footprint mapping tool is a set of R functions that calculates and exports the flux footprint of an eddy covariance (EC) site for each single half hour, identifying the source area that generates the fluxes. The outputs are saved as georeferenced rasters, ready for GIS analysis and integration with remote sensing or land-cover data.

By default, the tool stores the footprints in a daily netCDF file. Each file contains a spatial array (x, y, time) with one 2D footprint map for every half hour of the day. For each half hour, the file also stores the outline of the area contributing 70% of the flux, a quality flag, and a set of metadata. Each raster is defined on a square grid in the local WGS84/UTM coordinate system, centred on the tower. Cells with a negligible contribution to the flux (beyond a cumulative contribution of 90%) are set to zero. To minimise the file size, footprint values are stored as compressed integers. The netCDF files follow the Climate and Forecast (CF) and Atmospheric Model Data (AtMoDat) conventions for data structure and metadata, respectively.

The footprints are calculated using the Flux Footprint Prediction (FFP) model by Kljun et al. (2015). Each cell value represents the contribution per unit area (m⁻²) to the flux measured by the EC tower. FFP inputs cover station and ecosystem characteristics, wind, turbulence, and atmospheric stability.

The tool has been developed by the ICOS Ecosystem Thematic Centre and can be applied to any eddy covariance site worldwide that provides the required input data. Currently, it is also routinely applied to the ICOS stations to produce the Level-3 ETC footprint product.

## Workflow
The core of the tool is the `doFFP` function. Starting from a standardised input table containing the required site metadata and variables, the function:
* calculates a two-dimensional footprint for every half hour, a daily average, or a climatology over a selected period, and georeferences it in the local WGS84/UTM coordinate reference system;
* saves the footprints as georeferenced daily files (netCDF, by default, or GeoTIFF), or as CSV tables, along with optional plots and log files.

An additional pre-processing function (`CPtoFFPinput`) is provided to automatically format the required input variables and station metadata from an ICOS Level-2 Archive product. Moreover, the function can apply a simplified processing (temporal filtering, site data and metadata merging) to any existing CSV table already in the `doFFP` required format.

## Requirements
* R. The required R packages are loaded (and installed if missing) through the pacman package; EBImage is installed from Bioconductor.
* The FFP R function (calc_footprint_FFP_climatology.R), available at https://footprint.kljun.net/download_2.php. By default, it is expected in the 'local_functions' subfolder of the R working directory, but a different path can be specified by the user.

<br>

## doFFP

Starting from a structured input table (provided either as a CSV file or an R data frame), this function calculates the half-hourly Flux Footprint Predictions (FFP; Kljun et al., 2015) for any eddy covariance site and saves them as georeferenced daily files (netCDF, by default, or GeoTIFF), or as CSV tables. Plots of the footprint matrix and a log file can also be saved. Additionally, footprints can be aggregated by averaging the observations at daily level or over the full period of the provided dataset.

| Argument            | Description                                                                                                |
| ------------------- | ---------------------------------------------------------------------------------------------------------- |
| FFP.input.df        | Full path of an existing CSV file, or an existing R data frame                                             |
| EC.tower.coords     | A vector containing the EC tower coordinates in WGS84 (`lat`, `lon`)                                       |
| site.ID             | ID of the site                                                                                             |
| UTC.offset          | UTC offset of the site (in hours, local standard time)                                                     |
| PID                 | PID of the input table (optional)                                                                          |
| MDS.indices         | Performs MDS-style gap-filling for FFP (requires `Idx` and `MDS_Idx` columns; used in the ICOS ETC internal pipeline) |
| FFP.function.path   | Full path of the FFP function (if not provided, an already loaded `calc_footprint_FFP_climatology` function in the session is used if available) |
| do.parallel         | If `TRUE`, the calculation of the footprint is parallelised (`mclapply` on Linux/macOS, `furrr` package on Windows) |
| n.workers           | Number of workers for the parallelised function                                                            |
| max.gap             | Maximum number of consecutive half-hours to fill with LOCF (for turbulence and wind variables)             |
| FFP.domain          | Half-width of the domain centred on the tower [m] (e.g. `1000` creates a 2000 m × 2000 m grid)             |
| dx                  | Cell size of the domain [m] (`dx = dy`)                                                                    |
| FFP.R               | Density thresholds (%) for isopleth calculation                                                            |
| which.FFP.R         | Density threshold (%) to export in the netCDF file                                                         |
| drop.trivial.srcs   | If `TRUE`, removes point sources below the highest `FFP.R` threshold (90% by default)                      |
| save.FFP.mtx.as     | FFP matrix saved as CSV (`'csv'`), netCDF (`'nc'`), GeoTIFF (`'gtiff'`), or not saved (`NULL`)             |
| save.plot.FFP.mtx   | If `TRUE`, a JPEG plot of the FFP (both matrix and isopleths, cropped to ±500 m around the tower) is saved |
| return.isopleth     | If `TRUE`, the chosen isopleth (`which.FFP.R`) is saved in the netCDF file                                 |
| save.log            | If `TRUE`, log messages are written to a file                                                              |
| save.ncplot         | If `TRUE`, a sample plot (up to 16 layers) of the netCDF file produced is saved                            |
| do.full.climatology | If `TRUE`, a single FFP climatology is calculated for the entire dataset provided (cannot be combined with `do.daily.average` or `MDS.indices`) |
| do.daily.average    | If `TRUE`, calculates a daily FFP average (cannot be combined with `do.full.climatology` or `MDS.indices`) |
| skip                | A vector to optionally skip single days from computation (cannot be combined with `feel.lucky = TRUE`)      |
| feel.lucky          | If `TRUE`, calculates the footprint for a single random day                                                |
| out.dir             | Directory for the output folder; otherwise, the working directory is used                                  |

The function relies on the FFP model (Kljun et al., 2015) R function, which by default is expected in the `'local_functions'` subfolder of the R working directory. Alternatively, a different path can be specified with `FFP.function.path`, or a function already loaded in the R environment can be used when `FFP.function.path` is omitted. Since the FFP model calculation is time-consuming, function parallelisation can be enabled (`do.parallel = TRUE`; `mclapply` on Linux and macOS, `furrr` package on Windows). To prevent system crashes, the number of workers should be kept low (default: 3, according to the processing power of the machine).

Input data gaps are filled using Last Observation Carried Forward (LOCF): canopy and measurement height parameters (`hm`, `hc`, `d`, `z0`, `zm`) are filled regardless of gap length, whereas wind and turbulence parameters (`umean`, `ol`, `sigmav`, `ustar`, `wind_dir`) are filled up to a defined threshold (4 consecutive half-hours by default; `max.gap` argument). `PBL` is not gap-filled. FFP function-related parameters—such as the spatial half-extent (1000 m by default, resulting in a 2000 m × 2000 m grid; `FFP.domain` argument), resolution (1 m by default; `dx` argument), the FFP density thresholds for isopleth calculation (`c(50, 70, 80, 90)` by default; `FFP.R` argument), and which isopleth to save in the netCDF file (`which.FFP.R`)—can be specified. `FFP.domain` and `dx` must be both specified, or both set to `NULL`: in this case, they are taken day by day from the `'Extent'` and `'Resolution'` columns of the input table. In addition, pixels with a minimal contribution to the total density (threshold of the highest value in `FFP.R`, 90% by default; `drop.trivial.srcs` argument) are removed by default. For example, in the ICOS ETC internal pipeline, resolution and extent are optimised for each site by pre-calculating the FFP 90% isopleth length and using it to place each site in a specific extent-resolution class.

By default, a daily 48-layer netCDF file is produced. Days with missing half-hours are not filled: the file contains the half-hours available in the input table and a warning is given, while days without any usable input data produce no file. Alternatively, it is possible to calculate an aggregated FFP in two ways (if the `MDS_Idx` column is present in the input table, gap-filled observations are automatically excluded from both averages):
* **daily average** (`do.daily.average = TRUE`) calculates a daily FFP average. As a result, every daily netCDF file will have only one layer (the daily average);
* **full climatology** (`do.full.climatology = TRUE`) calculates a unique FFP climatology for the entire dataset provided, regardless of its length. The date used as a reference is the first day in the provided dataset.

When `MDS.indices` is set to `TRUE` (only with the default half-hourly output, not with daily average or full climatology), the FFP average is automatically calculated for those observations where fluxes were gap-filled (performed using MDS), by taking as inputs the same half-hours used by MDS for the gap-filling. The indices of the half-hours used by MDS are derived from the ONEFlux gap-filling output and merged into the input table using the `MDS.file` argument of the `CPtoFFPinput` function.

Single days can be arbitrarily excluded from the FFP computation (`skip`: `FALSE` by default). When needed, a boolean vector (`TRUE`: skip, `FALSE`: don't skip) with a length equal to the number of days in the dataset must be specified. If the `skip` length is equal to one, the `skip` value is applied to the entire dataset. To process only a single random day, `'feel.lucky'` must be set to `TRUE` (mutually exclusive with `skip`).


### Input data

The input passed to `FFP.input.df` (either as a CSV file path or an R data frame from any eddy covariance site) must contain all required variables formatted as columns. Numeric `-9999` values are internally converted to `NA` by the function. All timestamps must be expressed in the site's local standard time (stored without daylight saving time shifts; when read from CSV or character strings, `TIMESTAMP` is parsed in UTC/GMT to preserve local standard time).

The columns from `d` to `PBL` must appear in the exact contiguous order shown below. Although the FFP model only uses `zm` and `z0` for height and roughness, `hm` and `hc` must also be present. A half-hour is computed only when all the columns from `d` to `PBL` are available after gap-filling (`umean` included); with the daily average or full climatology options, rows with missing values in any column are discarded.

| Column      | Description                                                          | Units / Format     | 
| ----------- | -------------------------------------------------------------------- | ------------------ |
| `TIMESTAMP` | Start timestamp of the averaging period (`TIMESTAMP_START`)          | `YYYY-MM-DD HH:MM` |
| `hm`        | Measurement height above ground                                      | m                  |
| `hc`        | Canopy height                                                        | m                  |
| `d`         | Zero-plane displacement height                                       | m                  |
| `z0`        | Roughness length                                                     | m                  |
| `zm`        | Measurement height above displacement height (`hm` − `d`)            | m                  |
| `umean`     | Mean wind speed at `zm`                                              | m s⁻¹              |
| `ol`        | Obukhov length                                                       | m                  |
| `sigmav`    | Standard deviation of lateral wind velocity fluctuations             | m s⁻¹              |
| `ustar`     | Friction velocity                                                    | m s⁻¹              |
| `wind_dir`  | Wind direction                                                       | degrees from north (0–360) |
| `PBL`       | Planetary boundary layer height                                      | m                  |

In addition, the input table can include the following columns:

* **Mandatory site metadata (`site_id`, `lat`, `lon`, `UTC_offset`):** required either as columns in the input table (with a single unique value per site) or passed explicitly via the `site.ID`, `EC.tower.coords`, and `UTC.offset` arguments.
* **Product identifier (`PID`):** optional column or argument storing the persistent identifier of the input dataset (e.g. for ICOS Level-2 Archive products).
* **Grid configuration (`Extent`, `Resolution`):** required when both `FFP.domain` and `dx` are set to `NULL`, allowing domain half-width [m] and pixel resolution [m] to vary daily.
* **Gap-filling indices (`Idx`, `MDS_Idx`):** required when `MDS.indices = TRUE` (and also used if present to exclude gap-filled records during daily average or full climatology calculations), storing the observation index and the comma-separated indices of the half-hours used for Marginal Distribution Sampling (MDS) gap-filling.

### Outputs

In the R working directory (or in `out.dir`, if specified), a folder named after the site ID with an `'Output'` sub-folder is created if it does not exist. Depending on the saving options, the following sub-folders can be created inside the `'Output'` folder:
* **nc_files**: if `'nc'` is chosen as the saving option, this folder contains the daily netCDF files, named following the structure: `ICOSETC_<site_id>_FFP2D_YYYYMMDD.nc` (`ICOSETC_<site_id>_FFP2D_daily_average_YYYYMMDD.nc` or `ICOSETC_<site_id>_FFP2D_full_climatology_<start_date>_<end_date>.nc` for the average or climatology options, respectively). If `save.ncplot` is set to `TRUE`, sample JPEG plots of the netCDF layers are saved inside a `'nc_plots'` sub-folder. Each netCDF file includes a set of dimensions, variables, and attributes.

<ul>

The dimensions are related to the spatial (`x`, `y`) and temporal resolution (`time`), to the coordinates of the EC tower (`EC_Coords`) or the bounding box (`BB_Coords`), to the polygon isopleth chosen to be saved (`instance`: total number of polygons; `nodes`: total number of vertices) and any multiparts (`part`: total number of parts).

| Variable (Dimensions) | Description |
| - | - |
| `x (x)`, `y (y)`, `time (time)` | Variables strongly linked to the corresponding dimensions. They place each FFP matrix in the right position and time |
| `FFP (x, y, time)` | Daily array containing the 2D FFP matrices calculated every 30 minutes. The daily array is compressed and converted to integer values, with a single scale factor and offset per file to allow software to retrieve the original values. When the FFP model fails, a no-data grid (fill value `65535`) is added to keep the total number of time steps equal to the number of half-hours in the input table for that day (48 for a complete day). When the FFP is aggregated (daily average or full climatology), the netCDF array always consists of a single layer |
| `polygon_id (instance)`, `timestamp_start (instance)`, `polygon_area (instance)` | Variables strictly related to the selected isopleth (one for each time interval), containing the ID (`polygon_id`), the corresponding timestamp (`timestamp_start`), and the area in m² (`polygon_area`, `0` when the isopleth could not be retrieved) |
| `quality_flag (instance)` | Quality flag of the FFP. `0`: FFP and isopleths correctly calculated; `1`: FFP and isopleths not calculated; `2`: FFP correctly calculated, but the highest (`max(FFP.R)`, default 90%) isopleth could not be retrieved; `3`: FFP correctly calculated, but the selected isopleth could not be retrieved; `4`: FFP calculated using the observations identified by the gap-filling approach |
| `geometry_container`, `UTM_coordinate_system` | Define the associations between the variables linked to the geometry (the isopleth chosen for saving) and the correct Coordinate Reference System (CRS, in WGS84/UTM system) for each variable that must be spatially located. The right CRS is automatically detected starting from the WGS84 coordinates of the EC tower |
| `nodes_count (instance)`, `nodes_x (nodes)`, `nodes_y (nodes)` | Respectively, the count of the total number of vertices for the isopleth, and the X and Y coordinates of the isopleth vertices |
| `part_node_count (part)`, `interior_ring (part)` | Needed when multipart polygons or polygons with holes are produced. `part_node_count` identifies the number of nodes for each part, while `interior_ring` detects which polygon has an internal hole |
| `EC_tower_coordinates (EC_Coords)` | Coordinates in WGS84/UTM of the eddy covariance flux tower |
| `BB_coordinates_x (BB_Coords)`, `BB_coordinates_y (BB_Coords)` | Vectors containing the bounding box coordinates in WGS84 of the FFP array |

The attributes provide metadata for a better description of the file, according to the AtMoDat (Atmospheric Model Data) standards. The netCDF file is structured following the CF (Climate and Forecast) 1.9 standard.

</ul>

* **GTiff_files**: if `'gtiff'` is chosen as the saving option, this folder contains the output daily FFP matrices saved in a multi-band GeoTIFF file. The file contains only the FFP matrices (a single matrix in the case of average or climatology options), each one stored as a single layer. Footprint values are rescaled to integer values (stored as 32-bit floating point, without compression), with scale and offset factors internally provided to allow software to retrieve the original values. The file is named following the structure: `ICOSETC_<site_id>_FFP2D_YYYYMMDD.tiff` (`ICOSETC_<site_id>_FFP2D_daily_average_YYYYMMDD.tiff` or `ICOSETC_<site_id>_FFP2D_full_climatology_<start_date>_<end_date>.tiff` for the average or climatology options, respectively). Additionally, a set of metadata related to file creators, methods used, data standards, and file version is provided within the GeoTIFF file. The metadata also include the QC (Quality Control) values.
* **individual_footprints_matrices**: if `'csv'` is chosen as the saving option, this folder contains the output FFP matrices saved in CSV format. Each file is named following the structure: `ICOSETC_<site_id>_FFP2D_YYYYMMDDHHmm.csv` (`ICOSETC_<site_id>_FFP2D_daily_average_YYYYMMDD.csv` or `ICOSETC_<site_id>_FFP2D_full_climatology_<start_date>_<end_date>.csv` for the average or climatology options). The files contain only the matrix values, in the same order as the `FFP` variable of the netCDF file (rows: x, from west to east; columns: y, from south to north).
* **individual_footprints_plots**: if `'save.plot.FFP.mtx'` is set to `TRUE`, this folder contains the plots of the output FFP matrices saved in JPEG format. Each file is named following the structure: `<site_id>_FFP2DplotYYYYMMDDHHmm.jpeg` (`<site_id>_FFP2Dplot_daily_average_YYYY-MM-DD.jpeg` or `<site_id>_FFP2Dplot_full_climatology_<start_date>_<end_date>.jpeg` for the average or climatology options, respectively).
* **log**: if `'save.log'` is set to `TRUE`, this folder contains a log file for each function run. The file is named following the structure: `<site_id>_log_<start_date>_<end_date>.log` (`<site_id>_log_<start_date>_<end_date>_daily_average.log` or `<site_id>_log_<start_date>_<end_date>_full_climatology.log` for the average or climatology options, respectively).

<br>

## CPtoFFPinput

`CPtoFFPinput` returns the input data ready for applying the Flux Footprint Prediction (FFP) method developed by Kljun et al. (2015), performing data processing and temporal filtering of an ICOS Level-2 Archive product ZIP file (including INTERIM releases). There is no need to unzip the compressed file of each site. When multiple ZIP files are downloaded from the Carbon Portal, the only action needed is to unzip the parent compressed file. As alternative input, a CSV table (e.g. a CSV file previously returned by the same function) can be used (via the `FFP.input.table` parameter). In this case, the function performs a simplified pre-processing, applying a temporal filtering on the CSV file, or adding station information (coordinates, UTC offset and PID) if missing.

| Argument         | Description                                                                              |
| ---------------- | ---------------------------------------------------------------------------------------- |
| zip.file         | Full path of the downloaded ICOS Level-2 Archive product ZIP file (including INTERIM releases) |
| FFP.input.table  | As an alternative to the ZIP file, full path of an existing input CSV table              |
| start.date       | Start date of measurements needed, in the format YYYY-MM-DD                              |
| end.date         | End date of measurements needed, in the format YYYY-MM-DD                                |
| save.input.table | If `TRUE`, the input table for the FFP model is saved as a CSV file                      |
| MDS.file         | Full path of the file containing MDS gap-filling indices                                 |
| ERA5.file.list   | File list (full path) of yearly ERA5 reanalysis data                                     |
| out.dir          | Directory where the output will be saved                                                 |
| merge.dataset    | One-row data frame to update `lat`, `lon`, `UTC_offset`, and/or `PID` in the saved CSV table |

If the dates are set as `NULL`, the data are not filtered for a specific time interval. Alongside the FFP input data, the EC tower coordinates and the UTC offset are extracted from the metadata contained in the ZIP file or, if an existing CSV file is used and they are missing, retrieved from the ICOS Carbon Portal (or, if not available there, from a table included in the function). When multiple ZIP files are downloaded, the parent ZIP folder contains a CSV file named `'!TOC.csv'`, used to extract the PID of each Level-2 Archive product. If an existing CSV file is used, the PID is read from its `'PID'` column.

The function returns a list of up to five elements: the site ID string, a vector with EC tower lat/lon coordinates, the UTC offset, the PID, and the FFP input data frame. Depending on the data and site characteristics, not all elements may be returned (e.g., the PID if it is not available because the `'!TOC.csv'` file does not exist, or the FFP input table when not all the parameters needed for calculating the FFP are available).

When the FFP input table is saved as a CSV file, `'site_id'`, `'lat'`, `'lon'`, `'UTC_offset'`, and `'PID'` are added as the first 5 columns of the table. The `"TIMESTAMP"` returned by the function corresponds to `"TIMESTAMP_START"`. All the timestamps, in the inputs and in the outputs of both functions, are in the local standard time of the site, as in the ICOS data; in the netCDF files, the units of the time variable include the UTC offset (e.g. `"+01:00"`).

If `save.input.table` is set to `TRUE`, in the R working directory (or in `out.dir`, if specified) the function creates a folder named after the site ID and a sub-folder named `"Input"`, where the processed FFP inputs are stored in CSV format. The filename follows the structure: `<site_id>_<start_date>_<end_date>_FFPinput.csv`.

`MDS.file` and `ERA5.file.list` are optional additional parameters used for refining the FFP calculation, by linking the FFP input to additional CSV files. They must contain the absolute paths of the corresponding files. The additional CSV files can be placed anywhere.

The `MDS.file` parameter uses one of the MDS (Marginal Distribution Sampling) method outputs to correctly locate in time the observations used for performing the gap-filling. The parameter requires the path of a file containing the indices of the half-hours used by MDS in the gap-filling process (VUT, `'_y'`, preferred to CUT, `'_c'`). In the ICOS ETC internal pipeline, this file is routinely produced from the ONEFlux gap-filling output. When the file path is specified, two columns are added to the FFP data frame: the index of each observation and the list of indices used by the gap-filling approach, when it is performed. Additionally, when this parameter is used, no temporal filtering must be performed (if `start.date` or `end.date` are set, the MDS indices are not added and a warning is given).

The `ERA5.file.list` is used to link the ERA5 estimation of the planetary boundary layer height (PBLH) to the FFP input data frame. It replaces the planetary boundary layer height estimated from data modelled internally. The file list must contain a yearly CSV file with the hourly values of PBLH, with the site ID and the year (as `'__YYYY__'`) in the file name. The CSV structure should consist of 2 columns named `'time'` (timestamp in POSIX format, in the local standard time of the site, as in the ICOS data) and `'value'` (PBLH value). Half-hourly ERA5-derived observations are then obtained by linearly interpolating the hourly observations. ERA5 PBLH is integrated only when starting from a ZIP file; with `FFP.input.table`, the PBLH of the table is kept.

After processing, both the MDS and ERA5 files are copied into the `'Input'` sub-folder of the site ID folder (`'MDS'` and `'ERA5'` sub-folders). If both `MDS.file` and `ERA5.file.list` are set to `NULL` (default), no MDS indices or ERA5 PBLH are collected. For the PBLH, if available, the internally modelled one is then used.

If the FFP input table needs to be saved in another directory, the new path must be specified with the `'out.dir'` parameter. The `'merge.dataset'` parameter can be used to replace `lat`, `lon`, `UTC_offset`, and/or `PID` in the saved CSV table, using a one-row data frame (if it contains `'site_id'`, it must match the site of the table). Since no additional parameters are collected, any other data refinement and filtering is left to the end-user.

<br>

## Examples

### Running `doFFP` directly from an input CSV file

```r
# Process a single daily file from an existing CSV table and extract the 90% isopleth
doFFP(FFP.input.df = "BE-Bra/Input/BE-Bra_20230701_20230701_FFPinput.csv",
      FFP.function.path = "local_functions/calc_footprint_FFP_climatology.R",
      max.gap = 4, FFP.domain = 1000, dx = 1, FFP.R = c(50, 70, 80, 90), which.FFP.R = 90,
      drop.trivial.srcs = TRUE, save.FFP.mtx.as = "nc",
      save.plot.FFP.mtx = FALSE, return.isopleth = TRUE, save.log = TRUE, save.ncplot = TRUE)
```

```r
# Calculate a full climatology from an existing CSV table (with metadata passed explicitly)
doFFP(FFP.input.df = "data/my_site_FFPinput.csv",
      EC.tower.coords = c(51.30761, 4.51984),
      site.ID = "BE-Bra",
      UTC.offset = 1,
      FFP.function.path = "local_functions/calc_footprint_FFP_climatology.R",
      max.gap = 4, FFP.domain = 1000, dx = 1, FFP.R = c(50, 70, 80, 90), which.FFP.R = 70,
      drop.trivial.srcs = TRUE, save.FFP.mtx.as = "nc",
      save.plot.FFP.mtx = FALSE, return.isopleth = TRUE, save.log = TRUE, save.ncplot = TRUE,
      do.full.climatology = TRUE)
```

### Pre-processing ICOS Level-2 Archive products with `CPtoFFPinput`

```r
# Retrieve the file path
zip_file <- "ZIP/My data cart/ICOSETC_BE-Bra_ARCHIVE_INTERIM_L2.zip"

# Generate the FFP inputs
CPtoFFPinput(zip.file = zip_file, save.input.table = TRUE, start.date = NULL, end.date = "2023-12-31")
```

```r
# Get the path of each ZIP file
zip.list <- list.files("ZIP/My data cart/", pattern = "zip", full.names = TRUE)

# Generate the FFP inputs for all files up to 2023
lapply(zip.list, function(x) CPtoFFPinput(zip.file = x, save.input.table = TRUE,
                                          start.date = NULL, end.date = "2023-12-31"))
```

```r
# Filter dates from a specific year for an existing input table and save a new filtered table
CPtoFFPinput(FFP.input.table = "IT-SR2/Input/IT-SR2_20191028_20231231_FFPinput.csv", save.input.table = TRUE,
             start.date = "2023-01-01", end.date = "2023-12-31")
```

### Combined workflow (`CPtoFFPinput` + `doFFP`)

```r
# Get the path of each ZIP file
zip.list <- list.files("ZIP/My data cart/", pattern = "zip", full.names = TRUE)

# Generate the FFP inputs as an R object for a single day
input.list <- lapply(zip.list, function(x) CPtoFFPinput(zip.file = x, save.input.table = FALSE,
                                                        start.date = "2023-11-21", end.date = "2023-11-21"))

# Process only the first site
Site_1 <- input.list[[1]]

# Calculate FFP only for the first site
doFFP(FFP.input.df = Site_1[["FFP_input_parameters"]],
      EC.tower.coords = Site_1[["tower_coordinates"]],
      site.ID = Site_1[["site_id"]],
      UTC.offset = Site_1[["UTC_offset"]],
      PID = Site_1[["PID"]],
      FFP.function.path = "local_functions/calc_footprint_FFP_climatology.R",
      max.gap = 4, FFP.domain = 1000, dx = 1, FFP.R = c(50, 70, 80, 90), which.FFP.R = 70,
      drop.trivial.srcs = TRUE, save.FFP.mtx.as = "nc",
      save.plot.FFP.mtx = FALSE, return.isopleth = TRUE, save.log = TRUE, save.ncplot = TRUE)
```

```r
library("purrr")

# Get the path of each ZIP file
zip.list <- list.files("ZIP/My data cart/", pattern = "zip", full.names = TRUE)

# Generate the input table as an R object for a single day
input.list <- map(zip.list, ~ CPtoFFPinput(zip.file = .x, save.input.table = FALSE,
                                           start.date = "2023-11-21", end.date = "2023-11-21"))

# Filter out sites with NULL data frames (where not all required input parameters are available)
input.list.filtered <- discard(input.list, ~ is.null(.x[["FFP_input_parameters"]]))

# Calculate FFP and save it as netCDF for all sites (may be time-consuming)
walk(input.list.filtered, ~ doFFP(FFP.input.df = .x[["FFP_input_parameters"]],
                                  EC.tower.coords = .x[["tower_coordinates"]],
                                  site.ID = .x[["site_id"]],
                                  UTC.offset = .x[["UTC_offset"]],
                                  PID = .x[["PID"]],
                                  FFP.function.path = "local_functions/calc_footprint_FFP_climatology.R",
                                  do.parallel = TRUE,
                                  max.gap = 4, FFP.domain = 1000, dx = 1, FFP.R = c(50, 70, 80, 90), which.FFP.R = 70,
                                  drop.trivial.srcs = TRUE, save.FFP.mtx.as = "nc",
                                  save.plot.FFP.mtx = FALSE, return.isopleth = TRUE, save.log = TRUE, save.ncplot = TRUE))
```

```r
# Calculate FFP full climatology over ten days
zip.list <- list.files("ZIP/My data cart/", pattern = "zip", full.names = TRUE)

input.list <- lapply(zip.list, function(x) CPtoFFPinput(zip.file = x, save.input.table = FALSE,
                                                        start.date = "2023-11-21", end.date = "2023-11-30"))

Site_1 <- input.list[[1]]

doFFP(FFP.input.df = Site_1[["FFP_input_parameters"]],
      EC.tower.coords = Site_1[["tower_coordinates"]],
      site.ID = Site_1[["site_id"]],
      UTC.offset = Site_1[["UTC_offset"]],
      PID = Site_1[["PID"]],
      FFP.function.path = "local_functions/calc_footprint_FFP_climatology.R",
      max.gap = 4, FFP.domain = 1000, dx = 1, FFP.R = c(50, 70, 80, 90), which.FFP.R = 70,
      drop.trivial.srcs = TRUE, save.FFP.mtx.as = "nc",
      save.plot.FFP.mtx = FALSE, return.isopleth = TRUE, save.log = TRUE, save.ncplot = TRUE,
      do.full.climatology = TRUE)
```

```r
# Calculate in parallel FFP daily average excluding days 2, 3, and 7 (4 workers, GeoTIFF output)
zip.list <- list.files("ZIP/My data cart/", pattern = "zip", full.names = TRUE)

input.list <- lapply(zip.list, function(x) CPtoFFPinput(zip.file = x, save.input.table = FALSE,
                                                        start.date = "2023-11-21", end.date = "2023-11-30"))

Site_1 <- input.list[[1]]

doFFP(FFP.input.df = Site_1[["FFP_input_parameters"]],
      EC.tower.coords = Site_1[["tower_coordinates"]],
      site.ID = Site_1[["site_id"]],
      UTC.offset = Site_1[["UTC_offset"]],
      PID = Site_1[["PID"]],
      FFP.function.path = "local_functions/calc_footprint_FFP_climatology.R",
      do.parallel = TRUE, n.workers = 4,
      max.gap = 4, FFP.domain = 1000, dx = 1, FFP.R = c(50, 70, 80, 90), which.FFP.R = 70,
      drop.trivial.srcs = TRUE, save.FFP.mtx.as = "gtiff",
      save.plot.FFP.mtx = FALSE, return.isopleth = FALSE, save.log = TRUE, save.ncplot = FALSE,
      do.daily.average = TRUE, skip = c(FALSE, TRUE, TRUE, FALSE, FALSE, FALSE, TRUE, FALSE, FALSE, FALSE))
```

```r
# Workflow with ERA5 PBLH and MDS gap-filling indices (as used in the ICOS ETC pipeline)
zip.list <- list.files("ZIP/My data cart/", pattern = "zip", full.names = TRUE)
zip_file <- zip.list[1]

MDSfile <- "MDS_indices/BE-Bra_indices_percentiles_ref_y.csv"
ERA5list <- list.files("ERA5_PBLH/", full.names = TRUE, pattern = ".csv")

input <- CPtoFFPinput(zip.file = zip_file,
                      save.input.table = FALSE,
                      start.date = NULL, end.date = NULL,
                      MDS.file = MDSfile, ERA5.file.list = ERA5list,
                      out.dir = NULL)

doFFP(FFP.input.df = input$FFP_input_parameters,
      EC.tower.coords = input$tower_coordinates,
      UTC.offset = input$UTC_offset,
      site.ID = input$site_id,
      PID = input$PID,
      FFP.function.path = "local_functions/calc_footprint_FFP_climatology.R",
      do.parallel = FALSE, n.workers = 3,
      skip = FALSE,
      do.daily.average = FALSE,
      do.full.climatology = FALSE,
      max.gap = 4,
      FFP.domain = 1000,
      dx = 2,
      FFP.R = c(50, 70, 80, 90),
      which.FFP.R = 70,
      drop.trivial.srcs = TRUE,
      save.FFP.mtx.as = "nc",
      save.plot.FFP.mtx = FALSE,
      return.isopleth = TRUE,
      save.log = FALSE,
      save.ncplot = FALSE,
      MDS.indices = TRUE,
      feel.lucky = FALSE,
      out.dir = NULL)
```

## References

Kljun, N., Calanca, P., Rotach, M. W., and Schmid, H. P.: A simple two-dimensional parameterisation for Flux Footprint Prediction (FFP), Geosci. Model Dev., 8, 3695-3713, 2015. doi:10.5194/gmd-8-3695-2015
