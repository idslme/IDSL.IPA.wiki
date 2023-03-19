We incorporate two parallelization modes in the IDSL ensemble software packages to process data in the fastest method.

## <img src='https://github.com/idslme/IDSL.IPA/blob/main/IPA_educational_files/sample_mode_vs_peak_mode/sample_mode_vs_peak_mode.png?raw=true' align="right" />

## Peak Mode
In this approach the processing function is parallelized for the peaks in one sample which results with faster processing speed for individual sample. This approach is suggested for when a few numbers of samples are processed.

## Sample Mode
In this approach the processing function is parallelized across the entire sample which results with faster processing speed for the entire batch. This approach is suggested for large scale samples.

## parallelization limits
[**FSDB**](https://github.com/idslme/IDSL.FSA/wiki/Fragmentation-Spectra-DataBase-(FSDB)) and [**IPDB**](https://github.com/idslme/IDSL.UFA/wiki/Isotopic-Profile-DataBase-(IPDB)) objects may occupy large portions of RAM memories; therefore, you should select number of processing threads according to the memory limit of your processing station before using these big objects.