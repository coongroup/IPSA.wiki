# Single Spectrum Annotation

## Overview

The Single Spectrum Annotator allows users to easily annotate a single peptide spectrum by entering peptide and spectral information into the provided control panel. Data in this form is validated immediately upon entry and is sent to the server for processing when an annotation request is received. 

<p align="center">
    <img src="https://github.com/dbrademan/IPSA-dev/blob/master/Peptide%20Annotator/support/Wiki%20Images/BasicExample.gif" height="400" >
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

Fill in the all applicable fields in the form, keeping the following stipulations in mind:

* Peptide sequences are constructed from the one letter abbreviations of the [20 canonical amino acids](https://molbiol-tools.ca/Amino_acid_abbreviations.htm).

* The precursor is multiply charged i.e. (_z_&#8203; &GreaterEqual; +2 || _z_&#8203; &leq; -2)

* The fragment charge must be less than the precursor charge.

* IPSA assumes spectral data has been centroided. 

    * Each row in the spectral data matrix is interpreted to be a unique _m/z_ feature. As such, profile data may be misinterpreted by the software.

* [Peptide fragmentation patterns](https://en.wikipedia.org/wiki/De_novo_peptide_sequencing#Peptide_fragmentation) and neutral losses can be easily defined using the provided buttons.

* The **Fragment Tolerance** field permits the user to specify the maximum relative (ppm) or absolute (Da) mass error mass error used for mapping theoretical peptide fragments to the experimental spectrum.

* The **Matching Threshold** specifies a minimum threshold experimental data must reach to be considered for annotation. 

    * This threshold can be based on relative intensity, absolute intensity, or signal to noise ratio (if provided with the spectral data). 

* Visualization colors can be customized using the available color selectors.

* Generate the annotated spectrum by clicking the "Generate Chart" button.
    
----
### Specifying Peptide Modifications

<p align="center">
    <img src="https://github.com/dbrademan/IPSA-dev/blob/master/Peptide%20Annotator/support/Wiki%20Images/AddCustomModification.gif">
</p>

* To specify a peptide post-translational modifications (PTMs), use the multi-select dropdown placed under "Select Peptide Modification".

    * A predefined, searchable list of common PTMs is provided to all users.

    * This list is intelligently filtered to show only modifications relevant to the peptide sequence.

    * Each option is formatted following a "[Name]:[Location] ([Mass_shift or Elemental_composition])" scheme<br/>
 `Test Modification: C-terminus (c2 H1 N1 O-1)`

        * For elemental composition, lower case elements denote heavy isotopes e.g. deuterium, carbon-13, ect. 

        * Number following the elements denote net elemental gains or losses.

* To define a custom modification, select the "Define Mods" button.

    * Using the popup form, specify the custom modification's name, modification location, and mass shift.

    * The custom modification will now appear in the modification list.

----
### Interactive Features
#### Information on Highlight
* Informative tooltips appear when most elements are hovered over. 

<p align="left">
    <img src="https://github.com/dbrademan/IPSA-dev/blob/master/Peptide%20Annotator/support/Wiki%20Images/Highlighting.gif" height="400">
</p>

----
#### Pan and Zoom
* The Y-axis supports zoom functionality on scroll and double click.

* The X-axis supports pan & zoom functionality.

<p align="left">
    <img src="https://github.com/dbrademan/IPSA-dev/blob/master/Peptide%20Annotator/support/Wiki%20Images/VisualizationZooming.gif" height="400">
</p>

----
#### Custom Label Placement

* Labels for annotated peaks can be click-and-dragged to different areas of the visualization

* Double-clicking a label will return it to it's original position

<p align="left">
    <img src="https://github.com/dbrademan/IPSA-dev/blob/master/Peptide%20Annotator/support/Wiki%20Images/LabelPlacement.gif" height="400">
</p>

----
### Results Export
#### SVG export

* The annotated spectrum can be exported as it appears on-screen as an SVG file by clicking the **Export As SVG** button.
#### CSV export

* Matched fragment ions can be exported in CSV format.

* Example Summary Statistics File Format ([original file here]())

|Sequence|Theoretical _m/z_&#8203;|Charge|Modifications <Name;Index;Mass Change>|# Matched Fragments|# Bonds Broken|% TIC Explained|
|:----:|:----:|:----:|:----:|:----:|:----:|:----:|
|ADFDNCVAIHPTSAEELVTMR|779.0279|3|<carbamidomethyl C;5;0.0000><oxidation of M;19;15.9949>|26|17|16.5%|

|Fragment Type|Fragmented Bond Number|Attached Modifications <Name;Index;Mass Change>|Neutral Loss|Fragment Charge|Intensity|Experimental Mz|Theoretical Mz|Mass Error (ppm)|% Base Peak|% TIC|
|:----:|:----:|:----:|:----:|:----:|:----:|:----:|:----:|:----:|:----:|:----:|
|b|1|||1|470912.97|129.1025|129.1022|2.0413|28.12%|1.54%|
----