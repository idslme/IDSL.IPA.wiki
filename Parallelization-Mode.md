We have incorporated two parallelization modes in the IDSL ensemble software package to allow users process data more efficiently.

## Peak Mode
In this approach, the processing function is parallelized for the peaks in one sample at a time, resulting in a faster processing speed for individual samples. This approach is recommended when processing only a few samples.

<img src='https://github.com/idslme/IDSL.IPA/blob/main/IPA_educational_files/sample_mode_vs_peak_mode/peak_mode.PNG?raw=true' align="right" />

## Sample Mode
In this approach, the processing function is parallelized across the entire batch, resulting in a faster processing speed for all samples. This approach is recommended for large-scale sample processing.

<img src='https://github.com/idslme/IDSL.IPA/blob/main/IPA_educational_files/sample_mode_vs_peak_mode/sample_mode.PNG?raw=true' align="right" />

## parallelization limits
[**FSDB**](https://github.com/idslme/IDSL.FSA/wiki/Fragmentation-Spectra-DataBase-(FSDB)) and [**IPDB**](https://github.com/idslme/IDSL.UFA/wiki/Isotopic-Profile-DataBase-(IPDB)) objects may occupy significant amounts of RAM memory. Therefore, before using these large objects, it is recommended that you select the number of processing threads based on the memory limit of your processing station.