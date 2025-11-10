# Mark's Prototype Cookbook



<img src="thumbnails/map.png" alt="thumbnail" width="300"/>

[![nightly-build](https://github.com/ProjectPythia/cookbook-template/actions/workflows/nightly-build.yaml/badge.svg)](https://github.com/ProjectPythia/cookbook-template/actions/workflows/nightly-build.yaml)
[![Binder](https://binder.projectpythia.org/badge_logo.svg)](https://binder.projectpythia.org/v2/gh/ProjectPythia/cookbook-template/main?labpath=notebooks)
[![DOI](https://zenodo.org/badge/475509405.svg)](https://zenodo.org/badge/latestdoi/475509405)


This Project Pythia Cookbook covers working with GLM lightning data in Python

## Motivation

(This cookbook should be useful in learning how to import datasets and integrate them into a cookbooks/presentable project format. This project demonstrates how to download, filter, and visualize GOES-R GLM (Geostationary Lightning Mapper) data, and overlay lightning strikes on high-resolution shaded relief terrain using OpenTopoMap tiles. The workflow uses Python, Cartopy, and NumPy/Pandas to build a scientifically accurate map aligned in the correct projection.)

This notebook covers:

accessing GLM data from NOAA cloud storage

filtering by time window

cleaning & formatting lightning points

building a stitched shaded relief basemap

plotting lightning over terrain with correct projection alignment

The goal is to provide a clear workflow that can be adapted to any region, storm event, or time period.

## Authors

[Mark Warburg](https://github.com/Warburgm)

### Contributors

<a href="https://github.com/ProjectPythia/cookbook-template/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=ProjectPythia/cookbook-template" />
</a>

## Structure

(The notebook is organized into three major sections:

1. Data Access

Download GLM L2 data from NOAA AWS (GOES-16 or GOES-19)

Select a time window (example: 18–21Z on 2018-05-15)

Filter flashes within bounding box

2. Basemap Construction

Convert lat/lon to tile coordinates

Fetch shaded relief tiles from OpenTopoMap

Mosaic tiles into a single image

Align tile extent with geographic coordinates

3. Visualization

Display terrain image with correct Mercator projection

Transform GLM points from lat/lon into map projection

Overlay and style the lightning scatter plot

Optional: Add state boundaries or annotations)

### Section 1 ( Replace with the title of this section, e.g. "Foundations" )

(Add content for this section, e.g., "The foundational content includes ... ")

### Section 2 ( Replace with the title of this section, e.g. "Example workflows" )

(Add content for this section, e.g., "Example workflows include ... ")

## Running the Notebooks

You can either run the notebook using [Binder](https://binder.projectpythia.org/) or on your local machine.

### Running on Binder

The simplest way to interact with a Jupyter Notebook is through
[Binder](https://binder.projectpythia.org/), which enables the execution of a
[Jupyter Book](https://jupyterbook.org) in the cloud. The details of how this works are not
important for now. All you need to know is how to launch a Pythia
Cookbooks chapter via Binder. Simply navigate your mouse to
the top right corner of the book chapter you are viewing and click
on the rocket ship icon, (see figure below), and be sure to select
“launch Binder”. After a moment you should be presented with a
notebook that you can interact with. I.e. you’ll be able to execute
and even change the example programs. You’ll see that the code cells
have no output at first, until you execute them by pressing
{kbd}`Shift`\+{kbd}`Enter`. Complete details on how to interact with
a live Jupyter notebook are described in [Getting Started with
Jupyter](https://foundations.projectpythia.org/foundations/getting-started-jupyter).

Note, not all Cookbook chapters are executable. If you do not see
the rocket ship icon, such as on this page, you are not viewing an
executable book chapter.


### Running on Your Own Machine

If you are interested in running this material locally on your computer, you will need to follow this workflow:

(Replace "cookbook-example" with the title of your cookbooks)

1. Clone the `https://github.com/ProjectPythia/cookbook-example` repository:

   ```bash
    git clone https://github.com/ProjectPythia/cookbook-example.git
   ```

1. Move into the `cookbook-example` directory
   ```bash
   cd cookbook-example
   ```
1. Create and activate your conda environment from the `environment.yml` file
   ```bash
   conda env create -f environment.yml
   conda activate cookbook-example
   ```
1. Move into the `notebooks` directory and start up Jupyterlab
   ```bash
   cd notebooks/
   jupyter lab
   ```
