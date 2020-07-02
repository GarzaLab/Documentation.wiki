Because no 2 images are alike, you need to first register them as good as possible before averaging brains.

You need to have installed:

1. `Ants`

This is an example from a T1w FLASH for DBM.

### New version

Gabriel Devenyi from the CobraLab supports this solution.

Create a new `antsMultivariateTemplateConstruction2_rigidaverage.sh` from the original. 

The new version will have the following modifications:
1. Remove the Sharpen command on 275
2. Write `--interpolation BSpline[5]` to every `${WARP}` line

Or just download my version from [here](https://github.com/GarzaLab/scripts/tree/master/rodent_dbm). You can copy it in your ANTs directory for easiness of use.

Pad the Fischer atlas (if you are using that one):

```
ImageMath 3 Fischer344_template_pad.mnc PadImage Fischer344_template.mnc 20
```

The call:

```
antsMultivariateTemplateConstruction2_rigidaverage.sh -d 3 -a 0 -e 0 -n 0 -m MI  -t Rigid -o derivatives/sub-5/ses-1/preproc/average derivatives/sub-5/ses-1/preproc/split?.nii.gz
```

The resulting image is the average `-o`.

Example Script. Files were prepared with `brkraw`:

```
#!/bin/bash

# Dependencies: ANTs
#USAGE
#First, duplicate dicom folder to "dicom" inside the subject/session folder.
# Terminal windows should be in the project's main folder.

# For convert you need patches
#https://github.com/BIC-MNI/ILT/commit/41480099fb50a5c827107aa1b0ad9e130135b69f
#https://github.com/BIC-MNI/ILT/commit/23dde3063c6dcb08bd3f23e7db4280cfbdd6a3e9
#using no longer supported perl bits

#preproc_2.sh subject session

if [ $# -eq 0 ];then

	echo "usage: "$0" subject session";

	exit 0;

else

tmpdir=$(mktemp -d)
project=$PWD

subject=$1
session=$2

## Create derivatives directory 
##
if [ ! -d ${project}/derivatives ] ; then
mkdir -p ${project}/derivatives;
fi

##########################################################################
#Prepare and average volumes
##########################################################################


# Split 4D file (2 3D volumes)

if [ ! -d ${project}/derivatives${subject}/${session}/preproc ] ; then
mkdir -p ${project}/derivatives/${subject}/${session}/preproc;
fi

ImageMath 4 ${project}/derivatives/${subject}/${session}/preproc/split.nii.gz TimeSeriesDisassemble ${project}/data/${subject}/${session}/anat/${subject}_${session}_T1w.nii.gz

antsMultivariateTemplateConstruction2_rigidaverage.sh -d 3 -a 0 -e 0 -n 0 -m MI -t Rigid -o ${project}/derivatives/${subject}/${session}/preproc/average ${project}/derivatives/${subject}/${session}/preproc/split*.nii.gz

cp -v ${project}/derivatives/${subject}/${session}/preproc/averagetemplate0.nii.gz ${project}/derivatives/${subject}/${session}/preproc/average.nii.gz

nii2mnc ${project}/derivatives/${subject}/${session}/preproc/average.nii.gz ${project}/derivatives/${subject}/${session}/preproc/average.mnc

mincpik -scale 20 -t ${project}/derivatives/${subject}/${session}/preproc/average.mnc ${project}/derivatives/${subject}/${session}/preproc/${subject}_${session}_average.jpg

rm -rf $tmpdir

fi
```

To run:

```
bash preproc2.sh sub-5 ses-1
```

Outputs:

```
average.mnc
average.nii.gz
average.jpg
```

The `average.mnc` file goes to the next preprocessing step.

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
