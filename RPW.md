# Ratio of peak width at half-height to peak width at balseline (RPW)
A threshold for RPW is helpful to remove false positive rectangular-shape peaks which are over-smoothed and pass other peak quality metrics. It is advised to use mixed alternative tightened and relaxed criteria for RPW and [baseline S/N](https://github.com/idslme/IDSL.IPA/wiki/Definition-Signal-to-Noise-Ratio#2-hypothetical-baseline) since both parameters represent the geometry of the peaks. The recommended range for RPW is <= 0.8 when baseline S/N threshold is not used for data reduction.

<img src='https://github.com/idslme/IDSL.IPA/blob/main/IPA_educational_files/RPW/RPW.PNG?raw=true' width="1000px" align="center" />

### Example 1
For instance, this peak can be skipped with an RPW threshold. This is an example, where the baseline S/N threshold was slightly above the limit (>= 2) and this peak was detected when no RPW threshold was applied.

<img src='https://github.com/idslme/IDSL.IPA/blob/main/IPA_educational_files/RPW/IPA_EIC_003.mzML_5098_MZ_238.96808_RT_6.671_.png?raw=true' width="800px" align="center" />

### Example 2
This peak is an example of RPW measurement for a true positive peak.

<img src='https://github.com/idslme/IDSL.IPA/blob/main/IPA_educational_files/RPW/IPA_EIC_003.mzML_16604_MZ_617.32535_RT_5.513_.png?raw=true' width="800px" align="center" />