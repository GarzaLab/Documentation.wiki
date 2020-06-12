# Preprocessing Rat Structural in-vivo

This preprocessing is for the 3D FLASH T2w sequence with 2 repetitions 160 m^3 obtained with Paravision 6.

This preprocessing will prepare the data for the MBM pydpiper aka Deformation Brain Morphometry pipeline.

1. Bruker to NIFTI  BIDS format.
2. Averaging repetitions to improve SNR.
3. Run N4 Bias Field Correction


## Bruker to NIFTI  BIDS format

We use the app `brkraw` from this URL.

You need to download all folders from the experiment to one single folder.
Then, I advice you check each folder, to be sure you have all the data. To do this, use the `brkraw gui`. It is important to use the flag `--ignore-rescale` for all our data.

Example:

```
brkraw gui --ignore-rescale -i 20191018_141708_B03GarzaAlcohol_I2BA_003_1_1 -o ../Model20p_bids/
```

