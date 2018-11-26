# Single Spectrum Annotation

## Overview

The *Single Spectrum Annotator* allows users to easily annotate a peptide mass spectrum by entering peptide and spectral information into the provided control panel. Data in this form is validated immediately upon entry and is sent to the server for processing when an annotation request is received. 

<p align="center">
    <img src="https://github.com/coongroup/IPSA/blob/master/support/Wiki%20Images/BasicExample.gif" height="400" >
</p>

## Contents

- [Entering Peptide and Spectral Data](#entering-peptide-and-spectral-data)

- [Specifying Peptide Modifications](#specifying-peptide-modifications)

- [Interactive Features](#interactive-features)

- [Results Export](#results-export)

## Instructions

### Entering Peptide and Spectral Data
<p align="left">
    <img src="https://github.com/dbrademan/IPSA-dev/blob/master/Peptide%20Annotator/support/Wiki%20Images/InputForm.png" height="600">
</p>

Fill in the all applicable fields in the form with the following conditions:

* Peptide sequences are constructed from the one letter abbreviations of the [20 canonical amino acids](https://molbiol-tools.ca/Amino_acid_abbreviations.htm).

* The precursor is multiply charged i.e. (_z_&#8203; &GreaterEqual; +2; _z_&#8203; &leq; -2)

* The fragment charge must be less than the precursor charge.

* The spectral data has been *centroided*. 

    * Each row in the spectral data matrix is interpreted to be a unique _m/z_ feature. As such, profile data may be misinterpreted by the software.

* [Peptide fragmentation patterns](https://en.wikipedia.org/wiki/De_novo_peptide_sequencing#Peptide_fragmentation) and neutral losses can be easily specified using the provided buttons.

* The **Fragment Tolerance** field permits the user to specify the maximum relative (ppm) or absolute (Da) mass error mass error used for mapping theoretical peptide fragments to the experimental spectrum.

* The **Matching Threshold** specifies a minimum threshold experimental data must reach to be considered for annotation. 

    * This threshold can be based on relative intensity, absolute intensity, or signal to noise ratio (if provided with the spectral data). 

* Visualization colors can be customized using the available color selectors.

* Generate the annotated spectrum by clicking the "Generate Chart" button.
    
----
### Specifying Peptide Modifications

<p align="center">
    <img src="https://github.com/coongroup/IPSA/blob/master/support/Wiki%20Images/AddCustomModification.gif">
</p>

* To specify a peptide post-translational modifications (PTMs), use the multi-select dropdown placed under "Select Peptide Modification".

    * A predefined, searchable list of common PTMs is provided to all users.

    * This list is intelligently filtered to show only modifications relevant to the peptide sequence.

    * Each option is formatted following a the following scheme:<br/>`[Name]:[Location] ([Composition/Mass Shift])` <br/>`Examples:`<br/>`TestM0D: K12 (-123.4567)`<br/>`Custom Modification: C-terminus (C1 H1 N1 O1)`

        * Elemental composition is only shown for predefined modifications. Elements shown in lower-case denote heavy isotopes e.g. deuterium, carbon-13, ect. 

        * Number following the elements denote net elemental gains or losses.

* To define a custom modification, select the "Define Mods" button.

    * Using the popup form, specify the custom modification's name, modification location, and mass shift.

    * The custom modification will now appear in the modification list.

----
### Interactive Features
#### Information on Highlight
* Informative tooltips appear when most elements are hovered over. 

<p align="left">
    <img src="https://github.com/coongroup/IPSA/blob/master/support/Wiki%20Images/Highlighting.gif" height="400">
</p>

----
#### Pan and Zoom
* The Y-axis supports zoom functionality on scroll and double click.

* The X-axis supports pan & zoom functionality via click and drag.

<p align="left">
    <img src="https://github.com/coongroup/IPSA/blob/master/support/Wiki%20Images/VisualizationZooming.gif" height="400">
</p>

----
#### Custom Label Placement

* Labels for annotated peaks can be click-and-dragged to different areas of the visualization

* Double-clicking a label will return it to it's original position

<p align="left">
    <img src="https://github.com/coongroup/IPSA/blob/master/support/Wiki%20Images/LabelPlacement.gif" height="400">
</p>

----
### Results Export
#### SVG export

* The annotated spectrum can be exported as it appears on-screen as an SVG file by clicking the **Export As SVG** button.
#### CSV export

* Matched fragment ions can be exported in CSV format.

* Example Statistics File Format ([original file here](https://github.com/coongroup/IPSA/blob/master/support/Wiki%20Images/Example%20Data/ANVVVHCASPMHGQNPDIYDIVNVK_Data.csv))

|Sequence|Theoretical _m/z_&#8203;|Charge|Modifications <Name;Index;Mass Change>|# Matched Fragments|# Bonds Broken|% TIC Explained|
|:----:|:----:|:----:|:----:|:----:|:----:|:----:|
|ANVVVHCASPMHGQNPDIYDIVNVK|926.4548|3|<carbamidomethyl C;6;57.0215>|32|21|28.56%|

|Fragment Type|Fragmented Bond Number|Attached Modifications <Name;Index;Mass Change>|Neutral Loss|Fragment Charge|Intensity|Experimental Mz|Theoretical Mz|Mass Error (ppm)|% Base Peak|% TIC|
|:----:|:----:|:----:|:----:|:----:|:----:|:----:|:----:|:----:|:----:|:----:|
|y|1|| -NH3|1|95047.75|130.0865|130.0863|2.2904|0.1825|0.0065|
|y|1|| |1|134771.38|147.1128|147.1128|0.1281|0.2588|0.0092|
|b|2|| -NH3|1|89585.68|169.0607|169.0608|-0.7179|0.172|0.0061|
|b|2|| |1|490917.31|186.0875|186.0873|1.0723|0.9426|0.0333|
|y|2|| |1|104170.84|246.1814|246.1812|0.7915|0.2|0.0071|
|b|3|| |1|520801.09|285.156|285.1557|0.9663|1|0.0354|
|y|3|| -NH3|1|81739.91|343.1986|343.1976|2.867|0.157|0.0056|
|y|3|| |1|214338.17|360.2246|360.2241|1.3737|0.4116|0.0146|
|b|4|| -NH3|1|39386.87|367.1979|367.1976|0.7643|0.0756|0.0027|
|b|4|| |1|328629.5|384.2245|384.2241|0.8889|0.631|0.0223|
|y|4|| -NH3|1|11361.34|442.2681|442.266|4.6577|0.0218|0.0008|
|y|4|| |1|131654.72|459.2919|459.2926|-1.5005|0.2528|0.0089|
|b|5|| -NH3|1|58509.68|466.2658|466.266|-0.5648|0.1123|0.004|
|b|5|| |1|83814.44|483.2946|483.2926|4.3194|0.1609|0.0057|
|y|5|| |1|168663.06|572.3778|572.3766|2.0805|0.3239|0.0115|
|b|6|| |1|125716.55|620.3539|620.3515|3.9776|0.2414|0.0085|
|y|6|| |1|76489.63|687.4092|687.4036|8.1769|0.1469|0.0052|
|b|7|<carbamidomethyl C;7;57.0215>| |1|84182.53|780.3897|780.3821|9.7181|0.1616|0.0057|
|y|7|| |1|84233.38|850.4771|850.4669|12.0179|0.1617|0.0057|
|b|9|<carbamidomethyl C;7;57.0215>| -H2O|1|107796.01|920.449|920.4407|9.056|0.207|0.0073|
|M+3H||| -NH3|3|73974.06|920.7779|920.7793|-1.487|0.142|0.005|
|b|9|<carbamidomethyl C;7;57.0215>| |1|118810.73|938.4544|938.4513|3.3468|0.2281|0.0081|
|y|8|| |1|76920.05|963.5537|963.5509|2.8653|0.1477|0.0052|
|b|10|<carbamidomethyl C;7;57.0215>| -NH3|1|27441.81|1018.4643|1018.4775|-12.9547|0.0527|0.0019|
|b|11|<carbamidomethyl C;7;57.0215>| -H2O|1|215953.67|1148.5354|1148.5339|1.2638|0.4147|0.0147|
|b|11|<carbamidomethyl C;7;57.0215>| -NH3|1|44933.55|1149.5192|1149.518|1.0491|0.0863|0.0031|
|b|11|<carbamidomethyl C;7;57.0215>| |1|115652.81|1166.547|1166.5445|2.1318|0.2221|0.0079|
|y|10|| |1|273229.38|1175.631|1175.6307|0.278|0.5246|0.0186|
|y|11|| |1|69837.37|1289.6715|1289.6736|-1.6075|0.1341|0.0047|
|b|12|<carbamidomethyl C;7;57.0215>| |1|48129.54|1303.5897|1303.6034|-10.5118|0.0924|0.0033|
|y|12|| -NH3|1|12950.26|1400.6899|1400.7056|-11.1901|0.0249|0.0009|
|y|13|| |1|95486.38|1474.752|1474.7536|-1.1372|0.1833|0.0065|
----