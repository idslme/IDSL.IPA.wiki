## Ion Pairing
The ion pairing approach embedded in the IDSL.IPA allows to significantly decrease the number of candidate m/z for chromatography analysis and accelerate the workflow. The noise level prior to ion pairing is only applied to the most abundant ions in individual chromatogram scans. By default, IDSL.IPA screens for carbon-related isotopologues (&Delta;C = <sup>13</sup>C - <sup>12</sup>C = 1.003354835336 Da) since carbon-containing compounds are targeted almost in the entire mass spectrometry analyses.


Noted key advantages of the <sup>12</sup>C/<sup>13</sup>C isotopologue pairing are
1. reducing false positive peaks
2. obviating the postprocessing <sup>13</sup>C deisotoping step
3. measuring peak quality by number of scans with confirmed <sup>12</sup>C/<sup>13</sup>C isotopologue pairs within a chromatography peak (nIsoPair)
4. prediction of number of carbons for elemental composition using the R<sup>13</sup>C = 1.0816C<sub>n</sub> equation, where C<sub>n</sub> indicates number of possible carbons, C<sub>n</sub> = 92
5. evaluating the accuracy and specificity of a peak for an organic compound across multiple samples since we the ratio of ions for a true positive should remain steadily constant


<img src='https://github.com/idslme/IDSL.IPA/blob/main/IPA_educational_files/ion_pairing/carbon_ion_pairs.PNG?raw=true' width="800px" align="center" />

## Ion pairing with satellite ions
You still can search for negative mass differences ions as shown below. This option allows to only focus on the ion pairs of interest and exclude non-related ions. Ratio of Satellite Ion (RSI) is calculated similar to R<sup>13</sup>C and may be used and adjusted using **PARAM0025**.

<img src='https://github.com/idslme/IDSL.IPA/blob/main/IPA_educational_files/ion_pairing/ion_pairs.PNG?raw=true' width="800px" align="center" />