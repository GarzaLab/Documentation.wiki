If the animal is ex-vivo (did not move), then you can directly average.
Otherwise, I prefer to include registration using `antsRegistration`

This is an example from a T1w FLASH for DBM.

### New version

Gabriel Devenyi from the CobraLab supports this solution.

Create a new `antsMultivariateTemplateConstruction2_rigidaverage.sh` from the original.

The new version will have the following modifications:
1. Remove the Sharpen command on 275
2. Write `--interpolation BSpline[5]` to every `${WARP}` line

Pad the Fischer atlas:

```
ImageMath 3 Fischer344_template_pad.mnc PadImage Fischer344_template.mnc 20
```

The call:

```
antsMultivariateTemplateConstruction2_rigidaverage.sh -d 3 -a 0 -e 0 -n 0 -m MI  -t Rigid -o derivatives/sub-5/ses-1/preproc/average derivatives/sub-5/ses-1/preproc/split?.nii.gz
```

The resulting image is the average `-o`.

## Old version

Transform the nifti (Bruker2Nifti) to MNC. Separate the time using `fslsplit`, then use ants.

`fslsplit rat.nii.gz -t`

`nii2mnc rat.nii.gz rat.mnc`


```
antsRegistration --dimensionality 3 --float 0 --output [reg_1,rat1_reg.mnc] --interpolation Linear --use-histogram-matching 0 --initial-moving-transform [rat1.mnc,rat2.mnc,1] --transform Rigid[0.1] --metric MI[rat1.mnc,rat2.mnc,1,64,None] --convergence [2000x1000x500x250x100,1e-6,10] --shrink-factors 4x3x2x1x1 -s 2x1.5x1x0.5x0vox -v
```
Ants changes the dimensions, so we need to change that.

`mincresample -like rat2.mnc rat1_reg.mnc rat1_reg_dim.mnc`


Then you average

```
mincaverage rat1.mnc rat2.mnc rat_out.mnc
```
