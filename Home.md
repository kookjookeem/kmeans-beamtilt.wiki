# Beam tilt refinement by image shift groups in cryoSPARC for datasets acquired with the Leginon-Appion suite
[![DOI](https://zenodo.org/badge/598765943.svg)](https://zenodo.org/badge/latestdoi/598765943)

Grouped beam tilt refinement by image shift groups has been useful for cases when hardware coma correction was not sufficiently calibrated at the time of data acquisition. Previously, we used K-Means clustering algorithm to group micrographs by their image shift XY coordinates, edited `.star` files for RELION, and ran CTFRefine. However, the refined per-group CTF parameters calculated by RELION are lost when the particles are imported back to cryoSPARC, and this practically forced me to use RELION if/when CTFRefine made resolution improvements in subsequent refinements.

Recently, I wanted to see if this grouped beamtilt refinement approach works in cryoSPARC by splitting particles into different exposure groups via `Exposure Group Utilities`. This involves:
1. Running a python script for K-Means clustering
2. Adding class identifier numbers (e.g. 001, 002, ...) to the symlinks, then importing the micrographs with new names
3. Reassigning particles to the imported micrographs (no re-extraction required)
4. Running Exposure Group Utilities to split particles by their identifiers in location/micrograph_path

I once had a rather extreme case - hardware coma correction was **OFF** for the collection. I knew this would be a good test case, because we previously saw that RELION CTFRefine improved the resolution from 3.5 Å to 3 Å. I processed the same particle stack in cryoSPARC with the procedures described below, and the nominal resolution from NU-Refinement improved from 3.4 Å to 2.8 Å.

NU-Refinement; Iterative optimizations for per-particle defocus and per-group CTF parameters were ON. The masked FSC looks comparable to the unmasked FSC:  
![image](https://user-images.githubusercontent.com/124703229/221962357-cff88711-26cc-4910-a905-1a36a8d76ad9.png)

Same NU-Refinement job after grouping the particles by image shift groups:  
![image](https://user-images.githubusercontent.com/124703229/221962674-afbf05f1-78cb-44f6-a43b-05b9d0112de8.png)

## Data preparations
In Appion, open the summary page of the session you would like then open Image Shift data.  
![image](https://user-images.githubusercontent.com/124703229/221963743-b84e30bc-a639-412c-a068-3c5fce916b7a.png)  
![image](https://user-images.githubusercontent.com/124703229/221963835-caff471c-c052-4aaa-a2d3-6736a0ff711b.png)

Copy the table and save it as a text file (e.g. `image_shift.txt`).  
![image](https://user-images.githubusercontent.com/124703229/221964081-94fc470a-0243-4a93-8c37-5d5d3faee9cb.png)

(Optional) Run `dos2unix` to convert the txt file to UNIX format if it was saved in DOS/MAC format.

Extract filename, image_shift_x, image_shift_y. Save as `micrographs.csv`.  
`awk '{print $2","$3","$4}' image_shift.txt > micrographs.csv`

## Dependencies Installation
​Create a conda environment and install the required dependencies (recommended)  
`conda create -n km_beamtilt -c conda-forge scikit-learn pandas matplotlib`  
`conda activate km_beamtilt`

## Running `kmeans_groups.py`
Usage: `kmeans_groups.py k inputcsv` (i.e. `kmeans_groups.py 144 micrographs.csv`)

As a starting point, set `k` as the number of holes you see in your lower magnification images used for exposure magnification targeting. Once you run the script and see the result scatterplot, hopefully you will have a better idea of what number `k` should be for your dataset.

The script will save `km_groups.csv`, `km_centers.csv`, and `km_plot.png`.  
`km_groups.csv​` outputs filenames and corresponding class numbers.  
`​km_centers.csv​` contains the XY coordinates of the cluster centers.  
`​km_plot.png`​ visualizes the result. It plots the cluster centroids and the imageshift XY coordinates colored by groups. Each dot represents one micrograph.

![image](https://user-images.githubusercontent.com/124703229/221966633-8113177a-e727-4472-96c7-9bba0aaf2545.png)

## Editing symbolic links
You can either start from your raw movies or motioncorrected micrographs. This page will cover the steps for working with micrographs that were aligned in cryoSPARC with `Patch Motion`. For raw movies, the procedures are about the same up until the Import step, but you would need to run motion correction and CTF estimation before splitting classes via `Exposure Group Utilities`.

### Create symbolic links
`mkdir mics`  
`cd mics`  
`for file in path/to/motioncorrected/micrographs/*dose*mrc; do ln -s $file .; done`

If the symlinks have UIDs added by cryoSPARC, remove them.  
`​for file in *mrc; do mv "$file" "${file:22}"; done​`

You might also want to edit the filenames in `km_groups.csv​` to match the micrograph names to the symlinked micrographs (e.g. from `*enn.mrc` to `*enn.frames_patch_aligned_doseweighted.mrc`).

### Run `add_class.sh​`
In this example, the script will add the class identifiers before the .mrc extension (e.g. `*doseweighted_001.mrc`).  
`add_class.sh -d mics -i km_groups_01.csv`
## cryoSPARC
Import the micrographs back in cryoSPARC by giving the path for the renamed symlinks.

### Reassign particles to the imported micrographs via `Reassign Particles` job.  
In this example, we want to cut `XXX_.mrc` (8 characters) & `.mrc` (4 characters) from the back of the source micrograph names and the query micrograph names, respectively.  
![Screen Shot 2023-02-28 at 3 56 25 PM](https://user-images.githubusercontent.com/124703229/221978707-ef46f185-5ef4-435e-ad49-90fa308302ed.png)

### Group particles by the image shift groups via `Exposure Group Utilities`
1. Connect the reassigned particles as the input for the `Exposure Group Utilities` job.
2. Change the parameters as shown below:   
![Screen Shot 2023-02-28 at 4 16 20 PM](https://user-images.githubusercontent.com/124703229/221982034-b1e78901-7523-41cc-a815-ba135f45c25f.png)  
Briefly, we want to `split` particles using `location/micrograph_path` field, ignore `4` characters from the `back` of the micrograph path (`.mrc`), and consider the next `3` characters for the unique group identifiers.

Now you are ready to run `NU-Refinement` or `Homogeneous Refinement` with per-group CTF optimization turned on. You can also run a standalone `Global CTF Refinement` to check and verify differences in the refined per-group CTF parameters.
