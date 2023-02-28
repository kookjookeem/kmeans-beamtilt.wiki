# Beam tilt refinement by image shift groups in cryoSPARC for datasets acquired by the Leginon-Appion suite

Grouped beam tilt refinement by image shift groups has been useful for cases when hardware coma correction was not sufficiently calibrated at the time of data acquisition. Previously, we used K-Means clustering algorithm to group micrographs by their image shift XY coordinates, edited `.star` files for RELION, and ran CTFRefine. However, the refined per-group CTF parameters calculated by RELION are lost when the particles are imported back to cryoSPARC, and this practically forced me to use RELION if/when CTFRefine made resolution improvements in subsequent refinements.

Recently, I wanted to see if this grouped beamtilt refinement approach works in cryoSPARC by splitting particles into different exposure groups via `Exposure Group Utilities`. This involves:
1. Running a python script for K-Means clustering
2. Adding class identifier numbers (e.g. 001, 002, ...) to the symlinks, then importing the micrographs with new names
3. Reassigning particles to the imported micrographs (no re-extraction required)
4. Running Exposure Group Utilities to split particles by their identifiers in location/micrograph_path

I once had a rather extreme case - hardware coma correction was **OFF** for the collection. I knew this would be a good test case, because we previously saw that RELION CTFRefine improved the resolution from 3.5 Å to 3 Å. I processed the same particle stack in cryoSPARC with the procedures described below, and the nominal resolution from NU-Refinement improved from 3.4 Å to 2.8 Å.

NU-Refinement; Iterative optimizations for per-particle defocus and per-group CTF parameters were ON. The masked FSC looks comparable to the unmasked FSC:  
![image](https://user-images.githubusercontent.com/124703229/221962357-cff88711-26cc-4910-a905-1a36a8d76ad9.png)

Same NU-Refinement job with particles grouped by image shift:  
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

​Set numbers of clusters (`k`) and the input csv file (`mic_csv`).  
I recommend starting from the number of holes you see in your lower magnification images used for exposure targeting. Once you run the script and see the result scatterplot, you will hopefully have a better idea of what number `k` should be for your dataset.

## Run `kmeans_group.py`
The script saves `km_groups.csv`, `km_centers.csv`, and `km_plot.png`.  
`km_groups.csv​` outputs filenames and corresponding class numbers.  
`​km_centers.csv​` contains the XY coordinates of the cluster centers.  
`​km_plot.png`​ visualizes the result. It plots the cluster centroids and the imageshift XY coordinates colored by groups. Each dot represents one micrograph.

![image](https://user-images.githubusercontent.com/124703229/221966633-8113177a-e727-4472-96c7-9bba0aaf2545.png)

## Edit micrograph symlink filenames
You can either start from your raw movies or motioncorrected micrographs. This page will cover the steps for working with micrographs that were aligned in cryoSPARC with `Patch Motion`. For raw movies, the procedures are about the same up until the Import step, but you would need to run motioncorrection and CTF estimation steps first to split classes via `Exposure Group Utilities`.

### Create symbolic links
`mkdir mics`  
`cd mics`  
`for file in path/to/micrographs/*mrc; do ln -s $file .; done`

If the symlinked files have UIDs added by cryoSPARC, remove them.  
`​for file in *mrc; do mv "$file" "$(echo $file | cut -c 23-)"; done​`

Run `add_class.sh​`