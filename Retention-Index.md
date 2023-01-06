In many instances, endogenous frequent markers in samples from similar matrices can be used as retention indices to correct retention times. This approach was incorporated in the IDSL.IPA using the Kovats equation shown below.

<img src='https://github.com/idslme/IDSL.IPA/blob/main/IPA_educational_files/RetentionIndex/RetentionIndex.PNG?raw=true' width="1000px" align="center" />



The IDSL.IPA approach applies the power of statistics to minimize automation errors through calculating corrected retention times using multiple combinations of endogenous markers, and then presenting the median of all corrected retention times.



$$ RT_{final} = median(5^2 RT_{corrected}) $$