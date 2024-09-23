**Spatial normalization**

</br>
The goal of this lab is to learn the basic steps of T1 image preprocessing including bias correction and brain extraction, and also learn spatial normalization for a T1 anatomical image and how to check its accuracy.
</br>

**Access FastX** through the remote login: <br>
https://fastx.divms.uiowa.edu:3443/  <br/>
<br/>


**Download our data for today**: <br/>
*  Open the terminal
*  Change directories from your home directory to `fmrilab` with the command: `cd fmrilab`
*  To download data, copy/paste to the terminal `wget -O T1w_practice.tar.gz https://osf.io/yz79v/download/`
*  To unpack your download copy/paste `tar -xvf T1w_practice.tar.gz` 
*  Move yourself into the folder with data by typing `cd T1w_practice` 
<br/>
<br/>

**Step 1: Install `fslr` on R in fastx** <br>
* Open RStudio: Within your MATE session, navigate to Applications -> Statistics -> RStudio
* Move to T1w_practice folder: Navigate Session -> Set Working Directory -> Choose Directory... -> Click on the T1w_practice directory you just downloaded
* Install fslr: Within RStudio, navigate to Tools -> Install Packages -> type `fslr` into the prompt and keep `install dependencies` checked
* As in the reading, type the following in the prompt for setup
* TIPS! Notice our fsl path is different than the paper and you should type each line one at a time followed by enter.

```
library(fslr)
options(fsl.path = “/opt/fsl”)
options(fsl.outputtype = “NIFTI_GZ”)
```
<br/>
<br/>

**Step 2: Bias correction** <br>
* Code for running bias correction with fslr: copy the whole chunk into fsl:
```
fsl_biascorrect(file="sub-003_T1w.nii.gz",outfile="sub-003_T1w_BiasCorrect",opts="-v")
```
* Once completed use `fsleyes` to open both the original and bias corrected and let's observe differences
* On own, repeat for sub-004, did they have more/less/same bias?
</br>
<br/>


**Step 3: Brain extraction with Bias Correction + BET** <br>
* Code for running brain extraction and bias correction as described in the paper:
```
fslbet(infile = “sub-003_T1w”,outfile = “sub-003_T1w_T1_FSL_BiasCorrect_Brain”,opts = “-B -f 0.1 -v”, # from Popescu et al.betcmd = “bet”,intern = FALSE)
```
* Once completed we will use `fsleyes` to open both the original and bias corrected and let's observe differences
* Walk through parameters of `bet` to refine results
<br/>
<br/>




