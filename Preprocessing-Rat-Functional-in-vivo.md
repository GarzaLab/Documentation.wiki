### Run RABIES from Docker

RABIES is very particular at the moment. I suggest you make a new folder for RABIES analysis and copy the raw data there. 

The format for RABIES is [here](https://github.com/CoBrALab/RABIES), check what you need. I suggest you delete the T1w 3D and just leave the T2w RARE. The `func` file needs to have `run` for example `sub-9_ses-1_task-rest_run-1_bold.nii.gz`. Same for the JSON.

Example:

```
sudo docker run -it --rm -v /media/egarza/Elements2/projects/INB/GARZALAB/Pilotos/Prueba1/data:/nii_inputs:ro -v /media/egarza/Elements2/projects/INB/GARZALAB/Pilotos/Prueba1/derivatives/rabies:/outputs gabdesgreg/rabies:0.1.2-dev /nii_inputs /outputs --bids_input -r light_SyN --tpattern seq --TR 2.1s
```

