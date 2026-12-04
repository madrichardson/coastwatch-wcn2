---
output: html_document
date: "2025-11-17"
editor_options: 
  markdown: 
    wrap: 72
---

# Absolute Relative Difference Analysis of the Interim and Legacy Primary Productivity Products

> Update: November 2025

## Objectives

Calculate the mean absolute relative difference $\Delta^{\text{netPP}}$
of the interim VIIRS netPP ($\text{netPP}_{\text{VIIRS}}$) and legacy
MODIS netPP ($\text{netPP}_{\text{MODIS}}$) products for each month from
the timeseries of the user-specified sensors.

We are using this statistic to track the similarities in netPP values
between interim VIIRS and legacy MODIS datasets to provide validation
that the interim netPP products can be reliably used for continuity in
long-term productivity analyses.

For **VIIRS-SNPP**, the result will be a **120-month (10-year)** mean
monthly timeseries of $\Delta^{\text{netPP}}$.

For **VIIRS-NOAA20**, the result will be a **60-month (5-year)** mean
monthly timeseries of $\Delta^{\text{netPP}}$.

The absolute relative difference $\Delta^{\text{netPP}}$ is calculated
for each pixel as follows:

$$
\Delta^{\text{netPP}} = \frac{\text{netPP}_{\text{VIIRS}} - \text{netPP}_{\text{MODIS}}}{\text{netPP}_{\text{MODIS}}}
$$

Where:

-   The difference between VIIRS and MODIS values for that pixel is
    divided by MODIS values.

------------------------------------------------------------------------

## Datasets Overview

We will be creating the pixel-by-pixel absolute relative difference
$\Delta^{\text{netPP}}$ for each month at a 9km resolution across the
VIIRS-NOAA20 and MODIS-Aqua datasets. Here are the available datasets
including VIIRS-SNPP:

1.  **Primary Productivity, MODIS Aqua, Science Quality, Global, 9km,
    2013-2022, (Monthly Composite)**

-   Distributed via the West Coast Node ERDDAP dataset at the following
    link:
    <https://coastwatch.pfeg.noaa.gov/wcn/erddap/griddap/productivity_modis_aqua_monthly_9km.graph>

2.  **Primary Productivity, VIIRS SNPP, Science Quality, Global, 9km,
    2013-2022 (Monthly Composite)**

-   Distributed via the West Coast Node ERDDAP dataset at the following
    link:
    <https://coastwatch.pfeg.noaa.gov/wcn/erddap/griddap/productivity_viirs_snpp_monthly_9km.graph>

3.  **Primary Productivity, VIIRS NOAA20, Science Quality, Global, 9km,
    2018-2022, (Monthly Composite)**

-   Distributed via the West Coast Node ERDDAP dataset at the following
    link:
    <https://coastwatch.pfeg.noaa.gov/wcn/erddap/griddap/productivity_viirs_noaa20_monthly_9km.graph>

## Resource requirements

-   **R Studio** with the modules included within the *Install and Load
    Required Packages* section below

-   **Internet connection**

## Tutorial for this notebook

For this tutorial, we will be using the **VIIRS-NOAA20** and
**MODIS-Aqua** datasets to generate a timeseries of monthly mean values
of $\Delta^{\text{netPP}}$.

## Install and Load Required Packages


::: {.cell}
::: {.cell-output .cell-output-stdout}

```

The downloaded binary packages are in
	/var/folders/jh/vpytygjj1tg9kv1vc6k94l3w0000gn/T//RtmpHIk8tj/downloaded_packages
```


:::
:::


## Create Global Variables

Global variables are used to set up the directory paths required for
processing trends.

-   **BASE_DIR** is the base directory defined for the project, and the
    root for all other subdirectories.
-   **ODATA_DIR** is where the output delta file will be located.


::: {.cell}
::: {.cell-output .cell-output-stdout}

```
2 directories validated
```


:::
:::


## Make Some Useful Functions


::: {.cell}

:::



::: {.cell}

:::



::: {.cell}

:::


## Set Up Parameters

Initialize the parameters required for the absolute difference
calculation:

-   **start_date** and **end_date**: Define the date range for the
    analysis (format: YYYY-MM-DDTXX:XX:XXZ). Monthly composites are
    centered on the 16th of each month.

-   **sensor1** and **sensor2**: Specify the two satellite sensors for
    unbiased relative difference analysis ('modis', 'snpp', or
    'noaa20').

-   **ncvar**: The name of the variable being analyzed (we are using
    'productivity').

-   **overwrite**: If 'True", existing output files will be replaced.


::: {.cell}
::: {.cell-output .cell-output-stdout}

```
Sensors validated: noaa20 and modis 
```


:::
:::


## Select Satellite Dataset from ERDDAP

We will be using the VIIRS-NOAA20 - MODIS-AQUA netpp datasets from the
West Coast Node ERDDAP Server. The dataset IDs are:
**productivity_viirs_noaa20_monthly_9km** and
**productivity_modis_aqua_monthly_9km**. We will use the info function
from the **rerddap** package to first obtain information about the
dataset of interest, then we will import the data.


::: {.cell}
::: {.cell-output .cell-output-stdout}

```
<ERDDAP(TM) info> productivity_viirs_noaa20_monthly_9km 
 Base URL: https://coastwatch.pfeg.noaa.gov/wcn/erddap 
 Dataset Type: griddap 
 Dimensions (range):  
     time: (2018-01-16T12:00:00Z, 2022-12-16T12:00:00Z) 
     latitude: (-89.95834, 89.95834) 
     longitude: (-179.9583, 179.9583) 
 Variables:  
     productivity: 
         Units: mg C m-2 day-1 
```


:::

::: {.cell-output .cell-output-stdout}

```
<ERDDAP(TM) info> productivity_modis_aqua_monthly_9km 
 Base URL: https://coastwatch.pfeg.noaa.gov/wcn/erddap 
 Dataset Type: griddap 
 Dimensions (range):  
     time: (2013-01-16T08:00:00Z, 2022-12-16T08:00:00Z) 
     latitude: (-89.95834, 89.95834) 
     longitude: (-179.9583, 179.9583) 
 Variables:  
     productivity: 
         Units: mg C m-2 d-1 
```


:::
:::


## Subset Datasets

The datasets are too large to use the entire globe, so we are subsetting
to use the West Coast of the US.























