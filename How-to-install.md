## Require Package

This package uses OHDSI's DatabaseConnector, oro.dicom package, and so on. In addition, some functions are implemented in Lambda, so you will also need the lambda.r package. In addition, You should also include the R6 package using object-oriented programming techniques such as Java and the C# language.

```
devtools, dplyr, oro.dicom, rapportools, oro.nifti, DatabaseConnector, SqlRender, R6, stringr, parallel, doSNOW
```

## How to install
![install_RCDM](https://github.com/OHDSI/Radiology-CDM/blob/develop/images/tutorial/tutorial-install.gif)

```R
install_github("OHDSI/Radiology-CDM")
```