The Radiology_Image table is a table in which the following information extracted from the header in the DICOM file is stored.

Field|Required|Type|Description
:------------------------------|:--------|:--------------|:-----------------------------------------------
|Image_ID|Yes|INT|A unique identifier for image (Primary Key).|
|Source_ID|Yes|varchar(128)|A Dicom file Image ID|
|Radiology_occurrence_ID|No|varchar(255)|A foreign key identifier that refers to the radiology occurrence|
|Person_ID|Yes|INT|A foreign key identifier to the Person for whom the patient is scanned by imaging device. The demographic details of that Person are stored in the PERSON table.|
|Person_orientation_concept|No|varchar(3)|A foreign key to the predefined Concept identifier in the Standardized Vocablularies reflecting the type of source data from which the patient orientation is scanned <p>(reference to figure and patient orientation information) <p> figure <br />(http://dicom.nema.org/medical/dicom/current/output/html/figures/PS3.3_C.7.3.1.1.2-1.svg) <p>patient orientation information(https://www.dabsoft.ch/dicom/3/C.7.6.1.1.1/)|
|Image_type|Yes|varchar(255)|Image-specific attributes (e.g. ORIGINAL, DERIVED).|
|Radiology_phase_concept_id|No|INT|A date to indicate when the Cohort was initiated in the COHORT table|
|Image_no|Yes|INT|Number of image in phase.|
|Phase_total_no|Yes|varchar(128)|total number of phase.|
|Image_resolution_Rows|No|varchar(255)|Rows resolution of image data.|
|Image_resolution_Columns|Yes|INT|Columns resolution of image data.|
|Image_Window_Level_Center|No|INT|window level in image center.|
|Image_Window_Level_Width|Yes|varchar(255)|window level in image width.|
|Image_slice_thickness|No|float|unit of slice thickness.|
|Image_filepath|No|varchar(255)|ID for image storage path(management separate file paths by this ID)|

### Conventions
  * Source_ID was originally used as a primary key for the image, but it was confirmed that duplicate values exist, so Image_ID was used as primary key using AI and Source_ID was used as InstanceID extracted from DICOM file. It will be deleted later.