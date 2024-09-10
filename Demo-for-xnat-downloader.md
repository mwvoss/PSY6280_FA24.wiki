The `xnat_downloader` tool allows us to use code to download MRI data from the storage space that MRRF sends our data to (called [XNAT](https://www.xnat.org/about/#:~:text=XNAT%20is%20an%20open%2Dsource,extended%20uses%20continue%20to%20evolve.)) and store it on our computers in both it's "raw" and "reconstructed" forms. Access the source data for xnat_downloader [here](https://github.com/NeuroimagingUIowa/xnat_downloader).

The "raw" form for our MR image data are referred to as DICOM images. DICOM stands for Digital Imaging and Communication in Medicine, and provides includes metadata about the image and the raw components of the image data. DICOM data have a file extension of `.dcm` and all the DICOM files that make up an image are stored in a folder looking something like this:
 
![dicomList](https://github.com/user-attachments/assets/7a2f978b-91c8-4231-b606-a8e663655342)
