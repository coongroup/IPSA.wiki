# Overview

IPSA has functionality built-in which allows multiple spectra to be uploaded and stored sever-side using the __Bulk Data Upload__ tab. Please refer to the below sections for instructions on how to upload your identifications to the server. Uploaded results can then be visualized using the __Visualize Uploaded Data__ tab. 

<p align="center">
    <img src="https://github.com/coongroup/IPSA/blob/master/support/Wiki%20Images/FileUploadBase.gif" height="400" >
</p>

# Contents

- [Uploading Identifications](#uploading-identifications)
    - [Identification File Structure](#identification-file-structure)
    - [Modification Column Explanation](#modification-column-explanation)
    - [Example Identifications](#example-identifications)

- [Uploading Spectral Data](#uploading-spectral-data)

- [Uploading Modifications](#uploading-modifications)

# Instructions

## Uploading Identifications
Peptide identifications can be uploaded to the server as a comma-separated value (CSV) file. This file provides the scan number, peptide sequence, precursor charge, and any modifications to the server to construct the peptide *in-silico* and links it to the correct mass spectrum using the scan number.

### Identification File Structure
[Click here](https://github.com/coongroup/IPSA/tree/master/support/examples/ExampleIdentifications.csv) to see an example identification CSV file. The data contained in the file is read verbatim into the server's database, so **column order matters!!**

The identification file should contain 4 columns with headers containing the following information:
* **Scan** - The scan number associated with this peptide sequence.
* **Sequence** - The proposed amino acid sequence containing only the 20 canonical amino acids.
* **Charge** - The peptide's precursor charge. The precursor must be multiple charged (*z*​ ≥ 2; *z*​ ≤ -2)
* **Modification** - Post-translational modifications for the peptide in following format:<br/><br/>
    `Mod_1 Name:Mod_1 Location;Mod_2 Name:Mod_2 Location;....`<br/><br/>

### Modification Column Explanation
**Mod Name** - Name of the post-translational modification. Used to link a mass shift to a modification.<br/>
**Mod Location** - The modified amino acid as numbered from the N-terminus. First residue is 1.


### Example Identifications

|Scan |Sequence|Charge|Modification|
|-----|-----|-----|-----|
|49881|ANVVVHCASPMHGQNPDIYDIVNVK|3|carbamidomethyl C:7|
|50869|DNFWEMGDQGPCGPCSEIHYDR|3|carbamidomethyl C:12;carbamidomethyl C:15|
|51739|GCIVRPGYVTGASANGSSNTDDFLLR|3|carbamidomethyl C:2|
|58299|SLHDVVENVKPTCLVGCSTQAGAFTQDVVEEMHK|4|carbamidomethyl C:13;carbamidomethyl C:17|
|60724|KAEMESDLNNAADLFAGLGVAEEHPR|3||
|61070|RLAPTYQELADTYANATSDVLIAK|3||
|61094|AREFEAGSQNANLLPIAANEFNLR|3||
|61114|LSLHEPYTVEGVSPDDLmLTACLAASR|3|oxidation of M:18;carbamidomethyl C:22|
|61754|REQDVPLIVPVVNPEHLDIVAQK|3||
|63966|SANLMAGHWVAISGAAGGLGSLAVQYAK|2||
|65026|RYTNPVVIQGAGAGAAVTAAGVLGDVIK|3||
|65313|LSLHEPYTVEGVSPDDLMLTACLAASR|3|carbamidomethyl C:22|
|65510|NQDLFADGEASAQLSNATTEMANLSNQVNSLSK|3||
|65593|RGSYVmNLLSDAAQSETWPAIKPLLTK|3|oxidation of M:6|
|65672|NGDEPSVLLAYWTPETNNSACTATIAEVPR|3|carbamidomethyl C:21|
|65836|AGALHGIAQDSTPWIFNEDDTPADYFGEQLAK|3||
|66193|AFNQVEIRPEMLGHYLGEFSITYTPVR|3||
|66402|AVEFAEQLLANPVMKPIGLAAR|2||
|67548|RGSYVMNLLSDAAQSETWPAIKPLLTK|3||
|67590|TIHLINEALDLEELQDTDLNAIALAK|3||


