**Flanker class data set download**

</br>
Below are step-by-step instructions for downloading the xcp-d derivatives from set of n=2 participants that completed a T1-weighted structural image and a resting state scan. Both participants also completed a flanker task scan, which is included in derivatives. <br/>
</br>
<br/>



**Access FastX** through the remote login: <br>
https://fastx.divms.uiowa.edu:3443/  <br/>
<br/>


**Download and organize our data**: <br/>
*  Open the terminal
*  Change directories from your home directory to `fmrilab` with the command: `cd fmrilab`
*  Copy the following commands into the terminal to run these one at a time. Each command should finish before starting a new command. in exactly the order as shown:

1. `wget -O xcpd.tar.gz https://osf.io/bawsg/download/`
2. `tar -zxvf xcpd.tar.gz`
3. `wget -O xcpd_aroma.tar.gz https://osf.io/w52e6/download/`
4. `tar -zxvf xcpd_aroma.tar.gz`

<br/>

You should end with two folders named `xcp_d_v0` and `xcp_d_v0_aroma`. Let's explore their contents to understand the output of the xcp-d pipeline.
<br/>