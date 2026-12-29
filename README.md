# IRIS-spectral-data-analysis

This repository contains a Python tutorial to analyse spectral data from the
**Interface Region Imaging Spectrograph (IRIS)** satellite. It demonstrates how to read and analyse IRIS Level-2 raster FITS data using
[Astropy](https://www.astropy.org/), NumPy and Matplotlib packages, and compares the calculated uncertainties with [IRISpy](https://irispy.readthedocs.io/en/stable/).

The tutorial was developed for undergraduate and master's-level astronomy projects by **Dr. Sargam Mulay**, University of Glasgow, UK.

## The following tasks are covered in this tutorial

- Where to download IRIS Level-2 spectral data
- Reading an IRIS raster FITS file and exploring its structure and headers using Astropy (`astropy.io.fits`)
- Extracting the exposure time of each slit exposure and plotting it against time
- Listing the spectral windows and their wavelength ranges
- Creating the wavelength, time (UT) and solar Y (arcsec) arrays from the header information
- Finding the wavelength pixel closest to a chosen line (Si IV 1402.77 Å)
- Plotting spectral images in pixel and arcsecond coordinates, and zooming in on a region
- Calculating the 1σ intensity uncertainty for the FUV channel and checking it against IRISpy
- Plotting a spectrum with its uncertainties at a single pixel
- Masking low-intensity pixels and plotting the bright regions as contours

## Repository layout

```
IRIS-spectral-data-analysis/
├── README.md
├── LICENSE
├── requirements.txt
├── notebooks/
│   ├── IRIS_spectral_data_analysis.ipynb
│   └── img1.png      Figure 1 in the notebook
├── images/           figures saved by the notebook
└── data/             put the downloaded IRIS file here (not stored on GitHub)
```

## Getting started

### 1. Get the code

Download this repository with the green **Code → Download ZIP** button on GitHub, or clone it:

```bash
git clone https://github.com/SargamMulay/IRIS-spectral-data-analysis.git
cd IRIS-spectral-data-analysis
```

### 2. Install the Python packages

Python 3.12 or newer is required (the notebook was tested with Python 3.13).
Using a fresh environment is recommended:

```bash
# with conda
conda create -n iris python=3.13
conda activate iris
pip install -r requirements.txt

# or with venv
python -m venv iris
source iris/bin/activate        # on Windows: iris\Scripts\activate
pip install -r requirements.txt
```

[IRISpy](https://irispy.readthedocs.io/en/stable/) is installed under the name `irispy-lmsal`. The PyPI package called `irispy` is a different project.

### 3. Download the IRIS data

The tutorial uses an IRIS Level-2 raster observation from **6 January 2025, starting at 01:20:24 UT** (OBSID 4204700136).
Download the raster data from the
[LMSAL page for this observation](https://www.lmsal.com/hek/hcr?cmd=view-event&event-id=ivo%3A%2F%2Fsot.lmsal.com%2FVOEvent%23VOEvent_IRIS_20250106_012024_4204700136_2025-01-06T01%3A20%3A242025-01-06T01%3A20%3A24.xml)
and unpack it if it arrives compressed. The notebook needs this file:

- `iris_l2_20250106_012024_4204700136_raster_t000_r00000.fits`

Create a folder called `data` next to `notebooks` and save the file in it. The file is not included in this repository
because it is about 2 GB, and GitHub rejects files over 100 MB.
More information on the file format is in the
[IRIS Level-2 data guide](https://iris.lmsal.com/itn26/iris_level2.html).

### 4. Run the notebook

```bash
jupyter lab notebooks/IRIS_spectral_data_analysis.ipynb
```

Then run the cells from top to bottom (**Run → Run All Cells**).

## References

- IRIS mission and instrument: [De Pontieu et al. 2014, Sol. Phys., 289, 2733](https://doi.org/10.1007/s11207-014-0485-y)
- IRISpy documentation: <https://irispy.readthedocs.io/en/stable/>
- IRIS website: <https://iris.lmsal.com/>

## Image credits

- Figure 1 (IRIS observation details) is from the
  [LMSAL page for this observation](https://www.lmsal.com/hek/hcr?cmd=view-event&event-id=ivo%3A%2F%2Fsot.lmsal.com%2FVOEvent%23VOEvent_IRIS_20250106_012024_4204700136_2025-01-06T01%3A20%3A242025-01-06T01%3A20%3A24.xml).

Third-party images remain the property of their original authors and are not covered by this repository's license.

## License

The code in this repository is released under the [MIT License](LICENSE).

## Acknowledgements

IRIS is a NASA small explorer mission developed and operated by LMSAL with mission
operations executed at NASA Ames Research Center and major contributions to downlink
communications funded by ESA and the Norwegian Space Centre.
The uncertainty comparison uses [IRISpy](https://github.com/LM-SAL/irispy), developed at LMSAL.

## Contact and Author

If you notice any errors or issues in this tutorial, or have suggestions for improvement, please feel free to contact me.

**Dr. Sargam Madhav Mulay**

- **Email:** [sargam.mulay@glasgow.ac.uk](mailto:sargam.mulay@glasgow.ac.uk), [sargamastro@gmail.com](mailto:sargamastro@gmail.com)
- **ORCID:** [0000-0002-9242-2643](https://orcid.org/0000-0002-9242-2643)
- **GitHub:** [Sargam Mulay](https://github.com/SargamMulay)
- **SciX:** [Publications by Sargam M. Mulay](https://scixplorer.org/search?p_=0&q=Mulay%2C+Sargam+M.&sort=date+desc%2C+bibcode+desc&fromADS=True&ads_compat=1&d=astrophysics)

---

**Last updated:** 21 December 2026
