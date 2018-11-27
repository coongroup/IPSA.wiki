# Visualize Uploaded Data

## Overview

The *Visualize Uploaded Data* tab allows users to easily search and annotate an uploaded peptide mass spectrum using a web form similar to that found in the [Single Spectrum Annotator](https://github.com/coongroup/IPSA/wiki/Single-Spectrum-Annotation). Additionally, this page can be used to bulk process all uploaded identifications and output a set of files containing all detected fragment ions and summary statistics. 

## Contents

- [Single Peptide Annotation](#single-peptide-annotation)
 
- [Bulk Processing](#results-export)

## Instructions

### Single Peptide Annotation
<p align="left">
    <img src="https://github.com/coongroup/IPSA/blob/master/support/Wiki%20Images/BasicVisualizeUploadedData.gif" height="600">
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

* Generate the annotated spectrum by clicking the "Generate Chart" button