# Introduction to MapReader Workshop

[![Documentation](https://img.shields.io/badge/documentation-green)](https://mapreader.readthedocs.io/en/latest)

This repo contains 3 worked examples for using [MapReader](https://github.com/maps-as-data/MapReader).

1. **Patch Classification (XYZ tiles)**: `mapreader_classification_2025_colab.ipynb`. Task: automatically classify regions of historical maps from the National Library of Scotland OS collection.
2. **Patch Classification (IIIF)**: `iiif_classification_2025_colab.ipynb` & `iiif_classification_2025_local.ipynb`. Task: automatically classify regions of historical maps available as IIIF resources (using an example from the [Leventhal Map & Education Center](https://collections.leventhalmap.org/)).
3. **Text Spotting**: `iiif_textspotting_geor_2025_colab.ipynb` & `iiif_textspotting_geor_2025_local.ipynb`. Task: detect and recognize text on historical maps using a pre-trained text spotting model. This notebook uses the same Leventhal Collection IIIF map as the previous notebook.

Today, we are only going to review the **Patch Classification (XYZ tiles)** and **Text Spotting** notebooks, but you can try notebook #2 later!

*First, let's get the notebooks set up.*


## Setup
Follow the instructions below to set up the notebook on Google Colab (**recommended**), in Docker, or locally.

There are Colab versions for all notebooks. Use these unless you are familiar with using notebooks locally or via Docker.

There are also `local` version for both iiif notebooks (patch classification & text spotting). In the Colab versions of both iiif notebooks, there may be errors depending on your Colab runtime. You also cannot scale up your text spotting to the entire image, or the notebook will likely crash :) Use the local versions if you want more flexibility.

- [Option 1: Google Colab](#option-1-Google-Colab)
- [Detailed instructions for setting up Colab](#detailed-instructions-for-setting-up-Colab)
  - [Optional: Change the runtime type](#optional-change-the-runtime-type)
- [Option 2: Docker](#option-2-docker)
  - [Creating the Docker image](#creating-the-docker-image)
  - [Running the Docker container](#running-the-docker-container)
- [Option 3: Local](#option-3-local)


### Option 1: Google Colab

Set up a notebook by following these steps. 

1. In your browser, navigate to [Google Colab](https://colab.research.google.com/).

   An "Open notebook" window should appear automatically. If it doesn't, click `File` > `Open notebook...`.

   ![Open notebook window](images/1-open-notebook.png)

2. In the "Open notebook" window, **click the "GitHub" option**:

   ![Open notebook window's GitHub option](images/1-open-notebook-github.png)

3. Paste the **URL of this repository into the search bar** and press `Enter`. URL = `https://github.com/maps-as-data/mapreader-workshop`

    ![GitHub search bar](images/1-open-notebook-url.png)

4. After pressing `Enter`, a list of notebooks in the repository should appear. **Click on `mapreader_classification_2025_colab.ipynb` to open it.**

    ![List of notebooks](images/1-open-notebook-list.png)

NB: When testing a different notebook, e.g. the iiif_text_spotting notebook, you should open the link for that notebook instead, e.g.  `iiif_textspotting_2025_colab.ipynb`.

    ![Select the notebook](images/1-open-notebook-link.png)

5. The notebook should now be open and look like this:

    ![Opened notebook](images/2-notebook-opened.png)

    _Note that Google may display a warning that the notebook is not authored by Google. You can ignore this warning._

    ![Ignore the warning](images/2-warning.png)

6. You can now run the notebook by clicking the play button on the left of each cell.

   _Note that the first cell will install all requirements for the notebook to run. It will take some time, and will display some warnings. Those can be ignored. At the bottom, you will see a message that the installation was successful._

    ![Run the first cell of the notebook](images/3-installation-warnings-and-success.png)

7. Before you get to the first map in the notebook, you need to add **your own XYZ map tiles URL**. The notebook has a section called **Get your own map tiles URL** with a cell like this:

```
xyz_url = "https://api.maptiler.com/tiles/uk-osgb10k1888/{z}/{x}/{y}.jpg?key=YOUR_KEY"
```

- To get your URL, go to: https://cloud.maptiler.com/tiles/uk-osgb10k1888/
- Sign in to MapTiler (with a Google account is easiest).
- Scroll down to **Raster tiles**
- Copy the URL for the XYZ tiles that contains _your personal key_. It will look like this: `https://api.maptiler.com/tiles/uk-osgb10k1888/{z}/{x}/{y}.jpg?key=YOUR_KEY`
- Paste this URL into the cell, replacing the placeholder, and run it. The notebook uses `xyz_url` for every map it shows.

#### Optional: Change the runtime type

By default, Google Colab uses a CPU runtime. If you want to use a GPU runtime, you can change this by clicking `Runtime` > `Change runtime type` and selecting `GPU` from the `Hardware accelerator` dropdown.

**Patch classification - CPU is fine.

Text spotting - Change runtine to a GPU option.**

1. Click `Runtime` > `Change runtime type`.

    ![Change runtime type](images/4-connect-to-gpu.png)

2. In the "Change runtime type" window, select `GPU` from the `Hardware accelerator` dropdown. Click `Save` to apply the changes.

    ![Select GPU](images/4-change-runtime-type.png)

    After you save the changes, the runtime will be changed to GPU and the core needs to be restarted. Click `OK` to restart the runtime.

    ![Restart runtime](images/4-disconnect-and-delete-runtime.png)

3. The runtime type should now be changed to GPU.

    ![GPU runtime](images/4-resources-result.png)

### Option 2: Docker

#### Creating the Docker image

Clone the repository and navigate to the root directory of the repository.

```bash
git clone https://github.com/maps-as-data/mapreader-workshop.git
cd mapreader-workshop
```

To create the Docker image, run the following command:

```bash
docker build -t mapreader-workshop .
```

#### Running the Docker container

To run the Docker container, run the following command:

```bash
docker run -p 8888:8888 --mount source=workshop_outputs,target=/app mapreader-workshop
```

Click the link that appears in the terminal to open the notebook in your browser.

### Option 3: Local

To run the notebook locally, follow the instructions for Step 1 & Step 3 ONLY [here](https://mapreader.readthedocs.io/en/latest/getting-started/installation-instructions/index.html) to set up your MapReader python environment. You do not need to run commands for Step 2, instead run the commands below.

You can now install the required packages for this notebook by running:

```bash
pip install torch
pip install -r requirements.txt
```

You can then run any of the notebooks by running `jupyter + [notebook name]`. For example, to run the patch classification notebook, run:

```bash

jupyter notebook mapreader_classification_2025_local.ipynb
```
