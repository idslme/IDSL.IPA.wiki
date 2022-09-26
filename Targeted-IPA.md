When the IDSL.IPA performance on a specific set of peaks (***m/z***-**RT**) or figures of IDSL.IPA extracted ion chromatogram (EIC) are required, the `IPA_TargetedAnalysis` function as illustrated below should be used. The `IPA_TargetedAnalysis` module generally can be accessed through the `IPA-Workflow` function. However, when there are many targeted ***m/z***-**RT** candidates, the spreadsheet may now allow including all candidate ***m/z***-**RT** pairs in `PARAM_MZ` and `PARAM_RT` cells in **IPA_targeted** tab of the [IPA parameter spreadsheet](https://raw.githubusercontent.com/idslme/IDSL.IPA/main/IPA_parameters.xlsx); therefore, we suggest to use below method.

	## Example
	## To plot EICs of an IDSL.IPA peaklist
	peaklist <- IDSL.IPA::loadRdata("/////peaklist_003.mzML.Rdata") ## To load IPA peaklist
	##
	## You still need to read the IPA_targeted tab to extract search parameters
	spreadsheet <- "//////IPA_parameters.xlsx"
	PARAM_targeted <- data.frame(readxl::read_xlsx(spreadsheet, sheet = "IPA_targeted"))
	PARAM_targeted[3, 4] <- "003.mzML" # You may also change the mass spectrometry file for loop analyses
	##
	mzCandidate <- peaklist[, 8]
	rtCandidate <- peaklist[, 3]
	##
	chromatography_table <- IDSL.IPA::IPA_TargetedAnalysis(PARAM_targeted, mzCandidate, rtCandidate, exportEIC = TRUE, exportTable = TRUE)


