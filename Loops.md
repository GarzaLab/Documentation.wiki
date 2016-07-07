The simplest loop you can do in bash

```
for {variable} in {variable value};

do

.
.
.

done

```

Here is an example. This loop with show the names of each Nifti file inside the folder:

```
for file in *.nii.gz;

do

echo ${file}

done

```

To use variable values inside a text file, such as a list of subjects (i.e. AD_005, HC_010), you can do a text file with one column and many rows, each with the value. Then:

```
cat list.txt | while read file;

do 

echo ${file}

done

```