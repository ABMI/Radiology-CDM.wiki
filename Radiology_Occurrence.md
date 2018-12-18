The Radiology_Occurrence table is a collection of information gathered from only one of the collected DICOM files.

Field|Required|Type|Description
:------------------------------|:--------|:--------------|:-----------------------------------------------
|Radiology_occurrence_ID|Yes|BIGINT|A unique identifier for radiology process (Primary Key).|
|Radiology_occurrence_date|Yes|DATE|The date of image data scan.|
|Radiology_occurrence_datetime|No|DATETIME|The date and time of image data scan|
|Person_ID|Yes|BIGINT|A foreign key identifier to the Person who is experiencing the condition. The demographic details of that Person are stored in the PERSON table.|
|Condition_occurrence_id|No|INT|A foreign key identifier that refers to the condtion of indication of image in condition_occurence table if it exists.|
|Device_concept_id|Yes|BIGINT|A foreign key identifier that referes to the diagnostic imaging devie defined in the CDM.|
|Radiology_modality_concept|Yes|varchar(5)|A foreign key identifier that refers to the image modality (eg, CT, X-ray, MRI, PET-CT) Information|
|Person_orientation_concept|No|varchar(10)|A foreign key to the predefined Concept identifier in the Standardized Vocablularies reflecting the type of source data from which the patient orientation is scanned <br />(reference: figure(http://dicom.nema.org/medical/dicom/current/output/html/figures/PS3.3_C.7.3.1.1.2-1.svg) <p>patient orientation information( https://www.dabsoft.ch/dicom/3/C.7.6.1.1.1/) )|
|Radiology_protocol_concept_id|Yes|varchar(64)|A foreign key to the predefined Concept identifier in the Standardized Vocablularies reflecting the type of source data about image process information.<br /> (eg.,non-contrast brain CT, contrast brain CT,  brain angio CT).|
|Image_total_count|Yes|INT|Total number of images collected from the patient|
|Anatomic_site_concept_id|No|INT|A foreign key to a Standard Concept identifier for the anatomic location of imaging.|
|Radiology_Comment|No|varchar(2048)|user-defined comments on image.|
|Image_dosage_unit_concept|No|varchar(4)|A foreign key to a Standard Concept identifier for the image dosage unit <br />(eg CT, X-ray : KVp, MRI : Tesla).|
|Dosage_value_as_number|Yes|INT|Radiation doses of condition (eg, kilovolt peak for CT/ 1.5T for MRI)|
|Image_exposure_time_unit_concept_id|No|INT|A foreign key to a Standard Concept identifier for the exposure time unit <br />(e.g msec, min).|
|Image_exposure_time|No|float|The duration of exposure to the radiation.|
|Radiology_dirpath|Yes|varchar(255)|Path where the image is stored in the local drive.|
|Visit_occurrence_id|No|BIGINT|A foreign key to the visit in the VISIT table during which the Condition was determined (diagnosed).|

* In the case of Radiology_protocol_concept_id, we will create phase_concept table separately later and use it as a foreign key.