When the visual performance of IDSL.IPA on a specific set of peaks (***m/z***-**RT**) or extracted ion chromatograms (EICs) are required, PARAM0001-4 in the [IPA parameter spreadsheet](https://raw.githubusercontent.com/idslme/IDSL.IPA/main/IPA_parameters.xlsx) should be selected *NO*, and only PARAM0005 should be selected *YES*. Next, the **IPA_targeted** tab should be filled accordingly to feed the `IPA_Workflow` function as shown below:

	IPA_Workflow("Address of the IPA parameter spreadsheet")
	
An example of EIC with a summary of chromatographic properties is shown below and the targeted ***m/z***-**RT** pair is specified with an red asterisk:

<img src='https://github.com/idslme/IDSL.IPA/blob/main/IPA_educational_files/IPA_targeted/IPA_EIC_003.mzML_178_261.63354_3.22.png?raw=true' width="800px" align="center" />

##
The `IPA_Workflow` function generally is adequate to run targeted IPA analyses through calling the `IPA_TargetedAnalysis` function from the IPA parameter spreadsheet. However, when there are many targeted ***m/z***-**RT** candidates, the spreadsheet may now allow including all candidate ***m/z***-**RT** pairs in `PARAM_MZ` and `PARAM_RT` cells in the **IPA_targeted** tab of the [IPA parameter spreadsheet](https://raw.githubusercontent.com/idslme/IDSL.IPA/main/IPA_parameters.xlsx); therefore, we suggest to use below method.

	## Example
	## To plot EICs of IDSL.IPA peaklists
	## You still need to read the IPA_targeted tab to extract search parameters
	spreadsheet <- "//////IPA_parameters.xlsx"
	PARAM_targeted <- data.frame(readxl::read_xlsx(spreadsheet, sheet = "IPA_targeted"))
	output_folder <- "//////output_folder"
	##
	hrms_file_name <- c("003.mzML") # You may also change the mass spectrometry file for loop analyses
	##
	for (file_name in hrms_file_name) {
	  ##
	  peaklist <- IDSL.IPA::loadRdata(paste0("/////peaklist_", file_name, ".Rdata")) ## To load IPA peaklist
	  ##
	  PARAM_targeted[3, 4] <- hrms_file_name
	  PARAM_targeted[3, 6] <- paste0(output_folder, "/", file_name) # In case, you want to keep EICs of peaklists in separate directories
	  ##
	  mzCandidate <- peaklist[, 8]
	  rtCandidate <- peaklist[, 3]
	  ##
	  chromatography_table <- IDSL.IPA::IPA_TargetedAnalysis(PARAM_targeted, mzCandidate, rtCandidate, exportEIC = TRUE, exportTable = TRUE)
	}

