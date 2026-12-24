# Astro_data
A collection of tools for downloading astronomical data.

# Astronomical Data Download Toolkit

[English](README.md) | [简体中文](README_CN.md)

A collection of tools for downloading astronomical data from major space missions and ground-based surveys.

## Supported Astronomical Data Archives

This repository currently integrates downloading tools for the following mainstream astronomical surveys and archives:

| Survey / Mission | Data Types | Description |
| :--- | :--- | :--- |
| **TESS** | Light curves, TPFs, FFIs | High-cadence space-based photometry from the Transiting Exoplanet Survey Satellite (via MAST). |
| **Kepler / K2** | Light curves, TPFs | Long-baseline, high-precision space photometry from the Kepler mission (via MAST). |
| **LAMOST** | Spectra, Catalogs | Low- and medium-resolution optical spectra and stellar parameter catalogs. |
| **Gaia** | Astrometry, Photometry, Spectra | High-precision astrometric, photometric, radial velocity, and epoch data from ESA's Gaia mission. |
| **ZTF** | Light curves, Images | Wide-field optical time-domain photometry from the Zwicky Transient Facility. |
| **ASAS-SN** | Light curves | All-sky optical time-domain light curves from the All-Sky Automated Survey for Supernovae. |
| **APOGEE** | High-res Spectra, RVs | High-resolution near-infrared spectra, radial velocities, and stellar abundances from SDSS/APOGEE. |

## Project Structure

```text
.
├── tools/                  # Individual data downloading scripts / modules
│   ├── tess_download.py
│   ├── kepler_download.py
│   ├── lamost_download.py
│   ├── gaia_download.py
│   ├── ztf_download.py
│   ├── asassn_download.py
│   └── apogee_download.py
├── configs/                # Target lists and query configuration templates (YAML/CSV)
├── examples/               # Example scripts and Jupyter notebooks
├── data/                   # Default output directory for downloaded data (gitignored)
├── requirements.txt        # Python dependencies
├── README.md               # English documentation
├── README_CN.md            # Chinese documentation
└── LICENSE                 # MIT License
