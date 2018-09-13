# QC MG CDMAM Module

## Summary
This module analyses MG images of the CDMAM phantom. Analysis yields a prediction of the image quality for a human observer. The recommended use of the CDMAM phantom is to analyse a batch of images, and to report a average result. Here only single images are analysed. Note that only version 3.2 and 3.4 of CDMAM are supported. This module can use its own implementation of the CDMAM analysis, or use the precompiled cdcom executable from EUREF, version 1.5.2. 

The results of the QC are strongly dependent on the acquisition protocol used.

## Status
Released.

## Dependencies
### Packages (apt/yum)

* wine (only when using the precompiled cdcom executable)

### Packages (pip)

* numpy
* pydicom
* scipy
* matplotlib

## Acquisition protocol
<FIXME!>

## Selector

### input data
The analysis module expects a dicom_series.

### config
One config.json file for Philips at dicom_series level is provided. Generally each combination of tube and detector and filter has its own config and its own selector.

The config describes 3 different actions for the module:

* **acqdatetime** Extracts the correct data/time for the analysed dicom file. Does not take any parameters.
* **header_series** Extracts several tags from the analysed dicom file, that can be used to validate if the correct acquisition protocol has been used. Needs no parameters. 
* **qc_series** The actual image analysis. The parameters for this action are "phantomversion" and "modeCDCOM" and "parsCDCOM", modeCDCOM=True trigger the module to use the EUREF cdcom.

### meta
The image quality factor should be larger than 1.

### rules
<FIXME!>

## Analysis
<FIXME!>

## Results
<FIXME!>
