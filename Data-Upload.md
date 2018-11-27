# Overview

IPSA has functionality built-in which allows multiple spectra to be uploaded and stored sever-side using the __Bulk Data Upload__ tab. Please refer to the below sections for instructions on how to upload your identifications to the server. Uploaded results can then be visualized using the __Visualize Uploaded Data__ tab. Only one set of identifications, spectral data, and modifications can be uploaded at a time.

<p align="center">
    <img src="https://github.com/coongroup/IPSA/blob/master/support/Wiki%20Images/FileUploadBase.png" height="400" >
</p>

# Contents

- [Uploading Identifications](#uploading-identifications)
    - [Identification File Structure](#identification-file-structure)
    - [Modification Column Explanation](#modification-column-explanation)
    - [Example Identifications](#example-identifications)

- [Uploading Spectral Data](#uploading-spectral-data)
    - [MGF Conversion](#mgf-conversion)
    - [MzML Conversion](#mzml-conversion)

- [Uploading Modifications](#uploading-modifications)

# Instructions

## Uploading Identifications
Peptide identifications can be uploaded to the server as a comma-separated value (CSV) file. This file provides the scan number, peptide sequence, precursor charge, and any modifications to the server to construct the peptide *in-silico* and links it to the correct mass spectrum using the scan number.

### Identification File Structure
[Click here](https://github.com/coongroup/IPSA/tree/master/support/examples/ExampleIdentifications.csv) to see an example identification CSV file. Some things to note: 
* The data contained in the file is read verbatim into the server's database, so **column order matters!!**
* All scan numbers must be unique. If a scan number duplicated in the upload file, processing will error out later.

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

|Scan|Sequence|Charge|Modification|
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

## Uploading Spectral Data
Spectral data can be uploaded to the server in generic spectral data formats **MGF** or **mzML**. These files can be generated using data conversion tools such as MSConvert, part of the [ProteoWizard toolkit](http://proteowizard.sourceforge.net/). After conversion, resulting MGF or mzML files can be uploaded using the Upload Peak List section of the upload page.

### MGF Conversion
* Browse and select the desired file to convert. 
* Set *output format* to **mgf**.
* Check *TPP compatibility*.
* Set filter *Peak Picking, msLevel 2* and add it. This filter must be first.
* Set *MS Level* to 2. IPSA does not use any data from the MS1 level. 

<p align="center">
    <img src="https://github.com/coongroup/IPSA/blob/master/support/Wiki%20Images/MgfConversion.gif" height="400" >
</p>

### MzML Conversion
* Browse and select the desired file to convert. 
* Set *output format* to **mzML**.
* Binary encoding precision can be set to 64-bit or 32-bit. 
	* 32-bit files will be smaller and will upload faster.
* Check *Write index*.
* (Optional) Check *Use zlib compression*. 
	* Compressed data will make files smaller and will upload faster
* Check *TPP compatibility*.
* Set filter *Peak Picking, msLevel 2* and add it. This filter must be first.
* Set *MS Level* to 2. IPSA does not use any data from the MS1 level. 

<p align="center">
    <img src="https://github.com/coongroup/IPSA/blob/master/support/Wiki%20Images/MzmlConversion.gif" height="400" >
</p>

## Uploading Modifications
Finally, peptide modifications can be uploaded to the server as a comma-separated value (CSV) file. This file contains possible modification names and their respective mass shifts. This information is used to link the modification mass shifts to the names and locations provided in the uploaded [identifications file](#identification-file-structure)

### Modification File Structure
[Click here](https://github.com/coongroup/IPSA/tree/master/support/examples/ExampleModifications.csv) to see an example Modifications CSV file.

The modification file should contain 2 columns with headers containing the following information:
* **Modification Name** - The name of the post-translational modification. 
    * This should match the modificatio name in the identifications file
* **Modification Mass** - The mass shift in Daltons of the post-translational modification. 

|Modification Name|Modification Mass|
|-----|-----|
|carbamidomethyl C|57.02146372|
|oxidation of M|15.99491462|