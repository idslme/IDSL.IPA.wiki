When fronting and tailing peaks were isolated as separate peaks, these peaks should be resolved into the main peaks using a method shown in this page.

## Theory
<img src='https://github.com/idslme/IDSL.IPA/blob/main/IPA_educational_files/Peak_tailing_fronting_resolving/Peak_tailing_fronting_resolving.png?raw=true' width="1000px" align="center" />

In the [IPA parameter spreadsheet](https://raw.githubusercontent.com/idslme/IDSL.IPA/main/IPA_parameters.xlsx), $PARAM0017 = l_{4}/z$ is used to adjust the power of the peak resolving algorithm. To skip the peak tailing and fronting resolving module, `0` should be selected for this parameter. On the other hand, when the maximum extreme of `0.05` is used tiny well-separated peaks may get merged into the main peak.


## Example
The IDSL.IPA method utilizes local minima on the chromatogram to define peak boundaries.

<img src='https://github.com/idslme/IDSL.IPA/blob/main/IPA_educational_files/Peak_tailing_fronting_resolving/ex_Peak_tailing_fronting_resolving.PNG?raw=true' width="1000px" align="center" />
