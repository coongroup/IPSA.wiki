# Visualize Uploaded Data

## Overview

<p align="left">
    <img src="https://github.com/coongroup/IPSA/blob/master/support/Wiki%20Images/BasicVisualizeUploadedData.gif" height="400">
</p>

The *Visualize Uploaded Data* tab allows users to easily search and annotate an uploaded peptide mass spectrum using a web form similar to that found in the [Single Spectrum Annotator](https://github.com/coongroup/IPSA/wiki/Single-Spectrum-Annotation). Additionally, this page can be used to bulk process all uploaded identifications and output a set of files containing all detected fragment ions and summary statistics. 

## Contents

- [Visualization Generation](#visualization-generation)
- [Bulk Annotation](#bulk-annotation)
- [Exported File Structures](#exported-file-structures)

## Instructions

### Visualization Generation

<p align="left">
    <img src="https://github.com/coongroup/IPSA/blob/master/support/Wiki%20Images/VisualizeUploadedDataForm.png" height="600">
</p>

* Select an uploaded peptide from the *Select Uploaded Sequence* dropdown. 
    * This list is searchable by peptide sequence or scan number. 

* The precursor charge is extracted from the uploaded identification file and is fixed.

* The fragment charge must be less than the precursor charge.

* [Peptide fragmentation patterns](https://en.wikipedia.org/wiki/De_novo_peptide_sequencing#Peptide_fragmentation) and neutral losses can be easily specified using the provided buttons.

* The **Fragment Tolerance** field permits the user to specify the maximum relative (ppm) or absolute (Da) mass error mass error used for mapping theoretical peptide fragments to the experimental spectrum.

* The **Matching Threshold** specifies a minimum threshold experimental data must reach to be considered for annotation. 

    * This threshold can be based on relative intensity, absolute intensity, or signal to noise ratio (if provided with the spectral data). 

* Visualization colors can be customized using the available color selectors.

* Generate the annotated spectrum by clicking the "Generate Chart" button

### Bulk Annotation
IPSA provides functionality to simultaneously process all uploaded data to generate a set of summary ion statistics for each peptide and a list of all matched fragment ions for all provided spectra. This can be done by clicking the red *Export Fragment Ion Statistics* button. 

* Bulk annotation extracts the **Fragment Tolerance**, **Matching Threshold**, and **Fragmentation/Neutral Loss Schema** from the web form on the *Visualize Uploaded Data* page.

* IPSA then takes these settings and serially annotates each uploaded peptide tandem mass spectra, writing the results to a set of CSV files to be downloaded upon completion. 

### Exported File Structures
After bulk analysis, IPSA will prompt the download of a zipped file containing two CSV files. The first of these files is a summary statistics file, which provides an overview of the uploaded peptides, the number of matched peptide fragments to spectral features, the unique number of peptide backbone bond broken (derived from the fragment ions), and the ion current explained by detected fragment ions.

[View an Example Summary File](https://github.com/coongroup/IPSA/blob/master/support/Wiki%20Images/Example%20Data/ExampleBulkExport_Summary.csv)