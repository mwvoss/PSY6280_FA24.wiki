**Flanker class data set download**

</br>
Below are step-by-step instructions for downloading the fMRI data bids directory for a set of n=5 participants that completed a T1-weighted structural image and the flanker task. A subset of participants also completed a resting state fMRI scan. <br/>
</br>
<br/>



**Access FastX** through the remote login: <br>
https://fastx.divms.uiowa.edu:3443/  <br/>
<br/>


**Download and organize our data**: <br/>
*  Open the terminal
*  Change directories from your home directory to `fmrilab` with the command: `cd fmrilab`
*  Copy the following commands into the terminal to run these one at a time. Each command should finish before starting a new command. in exactly the order as shown:

1. `wget -O flankerData_bids.tar.gz https://osf.io/75dpt/download/`
2. `tar -xvf flankerData_bids.tar.gz`

<br/>

You should end with a folder named `flankerData_bids` that has data from all participants.
<br/>