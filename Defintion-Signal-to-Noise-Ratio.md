In many instances, the signal-to-noise ratio (S/N) of a chromatographic peak depends on performance of the chromatographic separation. There are four methods to calculate signal to noise ratio (S/N) for a chromatographic peak that are described here:

## 1) Manual method
This method requires manual and visual inspection of a peak to select the noise regions by an expert user.

<img src='https://github.com/idslme/IDSL.IPA/blob/main/IPA_educational_files/signal_to_noise_ratio/Slide14.PNG?raw=true' width="1000px" align="center" />


## 2) Hypothetical baseline
In IDSL.IPA, signal to noise ratio (S/N) are calculated after developing a hypothetical baseline for the smoothed chromatogram by connecting the local minima after removing outlier local minima using a local median absolute deviation method. This baseline facilitates calculating local noise measurement for chromatographic peaks independently from adjacent peaks.


<img src='https://github.com/idslme/IDSL.IPA/blob/main/IPA_educational_files/signal_to_noise_ratio/Slide15.PNG?raw=true' width="1000px" align="center" />


## 3) Root mean square

<img src='https://github.com/idslme/IDSL.IPA/blob/main/IPA_educational_files/signal_to_noise_ratio/Slide16.PNG?raw=true' width="1000px" align="center" />


## 4) *xcms*

<img src='https://github.com/idslme/IDSL.IPA/blob/main/IPA_educational_files/signal_to_noise_ratio/Slide17.PNG?raw=true' width="1000px" align="center" />