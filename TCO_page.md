Trabalho Prático - ESII - GRUPO22

# Histórico de Versões


|Version number | Implemented by |  Revision date | Approved By   | Approved Date   | Reason  |
|---------------|----------------|----------------|---------------|-----------------|---------|
| 1.0           |   João Santos  |  13/01/2023    |  Group22      | 14/01/2023      | implementation of corrections demenaded by the course. Analysis and aggregation of all the information previously in [5. Test Documentation] into the tables here presented. Correction and restructure of multiple tests and renaming multiple old tests to reflect the new naming metholo  |   




# Table of Contents

1. Introduction
  
- 1.1 Document ID
-  1.2 Scope
-  1.3 Repository
-  1.4 References
-  1.5 Glossary

2. Details
 
-  2.1 Class ProductSystemData
-  2.2 Class FilterData
-  2.3 Class ProductSystem
-  2.4 Class CircularityCalculator
-  2.5 Class ReportMaker

# 1. Introduction

<details>
<summary>Introduction</summary>

### 1.1 Document ID
 TestCaseOutline_Grupo22

### 1.2 Scope

The present Test Case Outline report has been made in the context of the project for the software engineering II course unit. 

The objective of this report is presentar and comparing the expected results in the test case specification document, with the obtained results, along with every step necessary to perform the test.

As pointed out in the Test Case Specification report, as the group developed the program, various methods were identified as vital to the viability of the program's functionalities and those tested through techniques of Equivalence Class Partitioning and Boundary Value Analysis.

 ### 1.3 Repository

The link to the repository where this project is: 
https://gitlab.estg.ipp.pt/grupo22/sphere-wizard/-/wikis/home

 ### 1.4 References

Please Consult the sources page in the wiki at <https://gitlab.estg.ipp.pt/grupo22/sphere-wizard/-/wikis/home>

 ### 1.5 Glossary

Software Testing - A software test is a program that executes another software, validating whether the results are as expected (state testing) or if it follows the expected sequence of events (behavioral testing). In essence, software tests allow programmers to verify if the logic of the developed program aligns with the requirements. The automated execution of tests helps identify "bugs" resulting from changes in the source code.

ECP (Equivalence Class Partitioning) - A technique aimed at reducing the number of necessary tests by dividing the input (or output) domain into classes of data from which test cases can be derived for each operation. The tester must identify equivalence classes of arguments and the states of objects.

BVA (Boundary Value Analysis) - A technique based on the observation of bugs that often occur at boundary values. It focuses on testing special values (null, 0, etc.) and the boundaries of the input (or output) domain immediately above and below (in addition to or instead of intermediate values).

JUnit - An open-source framework for conducting unit tests for Java code. It allows the execution of tests to be easy, regular, and reliable. It includes various features for testing, such as the ability to test each component of a program independently of the rest of the program.

Gradle - A tool that enables the integration and automation of various tasks related to the software development process in multiple programming languages. Gradle determines which project components are up to date, avoiding the recompilation of the entire project.

</details>

# 2. Details
<details>
<summary> 2.1 Class ProductSystemData </summary>

 ### 2.1.1 readCsv(String path, String delimiter)
| Test Case ID | Tester | Summary of Failure | Initial State/ Preconditions | Procedure/User Steps | Requirement/Use Case/Functionality | Inputs | Input Values | Expected Results | Pass/Fail/Untested |
|--------------|--------|-------------------|----------|---------|------------|------|-------|------------------| --------|
| test001_test001_ValidPathAndValidDelimiter()        | João Santos | - | CSV file exists at the specified path with valid format and delimiter | 1. Set up a CSV file with the correct format and delimiter at the specified path. 2. Ensure that the CSV file contains valid data. | Importing data from a CSV file | rightPath, delimiter | "src/test/java/sphereWizard/ProductSystem/test001FilePathImportCorrect.csv", ";" | Processes in `productSystemData` should match the expected `processes` list. | Pass |


| Test Case ID                  | Tester       | Summary of Failure | Initial State/ Preconditions               | Procedure/User Steps                     | Requirement/Use Case/Functionality     | Inputs                          | Input Values                | Expected Results                                       | Pass/Fail/Untested |
|-------------------------------|--------------|-------------------|--------------------------------------------|-------------------------------------------|----------------------------------------|---------------------------------|-----------------------------|---------------------------------------------------------|---------------------|
| test001_test002_InvalidPathValidDelimiter() | João Santos | None              | None                                        | 1. Set up an invalid path that doesn't exist. 2. Specify a valid delimiter. | Importing data from a Csv file  | invalidPath, delimiter        | "nonexistent/path.csv", ";" | A `FileNotFoundException` is expected to be thrown during the method invocation. | Passed              |


| Test Case ID  | Tester| Summary of Failure | Initial State/ Preconditions | Procedure/User Steps                                | Requirement/Use Case/Functionality | Inputs| Input Values| Expected Results | Pass/Fail/Untested |
|--------------|----|----|---------|-------------------|-------------------|-------------------------------|-------------|-------------|---------------------|
| test001_test003_testValidPathAndInvalidDelimiter() | João Santos | None              | N/A                                        | 1. Set up a valid path with correct CSV file. 2. Specify an invalid empty delimiter. | Importing data from a CSV file | rightPath, invalidDelimiter | "src/test/java/sphereWizard/ProductSystem/test001FilePathImportCorrect.csv", "" | A `NumberFormatException` is expected to be thrown during the method invocation. | Passed              |

| Test Case ID                  | Tester       | Summary of Failure | Initial State/ Preconditions | Procedure/User Steps                                           | Requirement/Use Case/Functionality                         | Inputs                      | Input Values | Expected Results                                        | Pass/Fail/Untested |
|-------------------------------|--------------|-------------------|------------------------------|-----------------------------------------------------------------|------------------------------------------------------------|-----------------------------|---------------|----------------------------------------------------------|---------------------|
| test001_test004_testEmptyPath | João Santos | None              | N/A                          | 1. Set up an empty path. 2. Specify a valid delimiter.         | Importing data from a CSV file with an empty path           | emptyPath, delimiter        | "", ";"        | A `FileNotFoundException` is expected to be thrown.       | Passed              |


| Test Case ID                          | Tester       | Summary of Failure | Initial State/ Preconditions               | Procedure/User Steps                                           | Requirement/Use Case/Functionality                             | Inputs                          | Input Values                                       | Expected Results                                        | Pass/Fail/Untested |
|---------------------------------------|--------------|-------------------|--------------------------------------------|-----------------------------------------------------------------|----------------------------------------------------------------|---------------------------------|-----------------------------------------------------|----------------------------------------------------------|---------------------|
| test001_test005_testValidPathAndEmptyDelimiter | João Santos | None              | N/A                                        | 1. Set up a valid path with correct CSV file. 2. Specify an empty delimiter. | Importing data from a CSV file       | rightPath, emptyDelimiter     | "src/test/java/sphereWizard/ProductSystem/test001FilePathImportCorrect.csv", "" | A `NumberFormatException` is expected to be thrown. | passed |


| Test Case ID                  | Tester       | Summary of Failure | Initial State/ Preconditions               | Procedure/User Steps                                           | Requirement/Use Case/Functionality                             | Inputs                     | Input Values | Expected Results                                        | Pass/Fail/Untested |
|-------------------------------|--------------|-------------------|--------------------------------------------|-----------------------------------------------------------------|----------------------------------------------------------------|----------------------------|--------------|----------------------------------------------------------|---------------------|
| test001_test006_testNullPath  | João Santos | None              | N/A                                        | 1. Set up a null path. 2. Specify a valid delimiter.            | Importing data from a CSV file              | nullPath, delimiter        | null, ";"     | A `NullPointerException` is expected to be thrown.       | Passed              |


| Test Case ID                  | Tester       | Summary of Failure | Initial State/ Preconditions               | Procedure/User Steps                                           | Requirement/Use Case/Functionality                             | Inputs                     | Input Values                                       | Expected Results                                        | Pass/Fail/Untested |
|-------------------------------|--------------|-------------------|--------------------------------------------|-----------------------------------------------------------------|----------------------------------------------------------------|----------------------------|-----------------------------------------------------|----------------------------------------------------------|---------------------|
| test001_test007_testValidPathAndNullDelimiter | João Santos | None              | N/A                                        | 1. Set up a valid path with correct CSV file. 2. Specify a null delimiter. | Importing data from a CSV file           | rightPath, nullDelimiter   | "src/test/java/sphereWizard/ProductSystem/test001FilePathImportCorrect.csv", null | A `NullPointerException` is expected to be thrown.       | Passed              |


| Test Case ID                              | Tester       | Summary of Failure | Initial State/ Preconditions               | Procedure/User Steps                                           | Requirement/Use Case/Functionality                             | Inputs                   | Input Values                                       | Expected Results                                        | Pass/Fail/Untested |
|-------------------------------------------|--------------|-------------------|--------------------------------------------|-----------------------------------------------------------------|----------------------------------------------------------------|--------------------------|-----------------------------------------------------|----------------------------------------------------------|---------------------|
| test001_test008_MeasurementsShouldNeverBeZero | Joao Santos | None              | N/A                                        | 1. Set up a CSV file with quantities equal to zero. 2. Specify a valid delimiter. | Ensuring quantities in the CSV file are never zero             | filePath, delimiter      | "src/test/java/sphereWizard/ProductSystem/test004MeasurementsShouldNeverBeZero.csv", ";" | An `IllegalArgumentException` to be thrown. | passed |



 ### 2.1.2 convert(Flow)

| Test Case ID                  | Tester       | Summary of Failure | Initial State/ Preconditions | Procedure/User Steps                                             | Requirement/Use Case/Functionality                             | Inputs                         | Input Values                                | Expected Results                                | Pass/Fail/Untested |
|-------------------------------|--------------|-------------------|------------------------------|-------------------------------------------------------------------|----------------------------------------------------------------|--------------------------------|---------------------------------------------|--------------------------------------------------|---------------------|
| test003_test001_MassConversion | João Santos | None              | `Converter` instantiated.    | 1. Set up an ArrayList of input flows with mass values in grams. 2. Perform mass conversion using `Converter`. | Mass conversion using `Converter`                                 | inputFlows, Converter instance | Flow objects with mass values in grams           | Mass values in input flows should be correctly converted. | Passed              |

| Test Case ID                  | Tester       | Summary of Failure | Initial State/ Preconditions | Procedure/User Steps                                             | Requirement/Use Case/Functionality                             | Inputs                         | Input Values                                | Expected Results                                | Pass/Fail/Untested |
|-------------------------------|--------------|-------------------|------------------------------|-------------------------------------------------------------------|----------------------------------------------------------------|--------------------------------|---------------------------------------------|--------------------------------------------------|---------------------|
| test003_test002_VolumeConversion | João Santos | None              | `Converter` instantiated.    | 1. Set up an ArrayList of input flows with volume values in cubic centimeters. 2. Perform volume conversion using `Converter`. | Volume conversion using `Converter`                               | inputFlows, Converter instance | Flow objects with volume values in cubic centimeters | Volume values in input flows should be correctly converted. | Passed              |

| Test Case ID                  | Tester       | Summary of Failure | Initial State/ Preconditions | Procedure/User Steps                                             | Requirement/Use Case/Functionality                             | Inputs                         | Input Values                               | Expected Results                                | Pass/Fail/Untested |
|-------------------------------|--------------|-------------------|------------------------------|-------------------------------------------------------------------|----------------------------------------------------------------|--------------------------------|--------------------------------------------|--------------------------------------------------|---------------------|
| test003_test003_DistanceConversion | João Santos | None              | `Converter` instantiated.    | 1. Set up an ArrayList of input flows with distance values in hectometers. 2. Perform distance conversion using `Converter`. | Distance conversion using `Converter`                            | inputFlows, Converter instance | Flow objects with distance values in hectometers | Distance values in input flows should be correctly converted. | Passed              |

| Test Case ID                  | Tester       | Summary of Failure | Initial State/ Preconditions | Procedure/User Steps                                             | Requirement/Use Case/Functionality                             | Inputs                         | Input Values                              | Expected Results                                | Pass/Fail/Untested |
|-------------------------------|--------------|-------------------|------------------------------|-------------------------------------------------------------------|----------------------------------------------------------------|--------------------------------|-------------------------------------------|--------------------------------------------------|---------------------|
| test003_test004_EnergyConversion | João Santos | None              | `Converter` instantiated.    | 1. Set up an ArrayList of input flows with energy values in megajoules. 2. Perform energy conversion using `Converter`. | Energy conversion using `Converter`                             | inputFlows, Converter instance | Flow objects with energy values in megajoules | Energy values in input flows should be correctly converted. | Passed              |

| Test Case ID                  | Tester       | Summary of Failure | Initial State/ Preconditions | Procedure/User Steps                                             | Requirement/Use Case/Functionality                             | Inputs                         | Input Values                              | Expected Results                                | Pass/Fail/Untested |
|-------------------------------|--------------|-------------------|------------------------------|-------------------------------------------------------------------|----------------------------------------------------------------|--------------------------------|-------------------------------------------|--------------------------------------------------|---------------------|
| test003_test005_AreaConversion | João Santos | None              | `Converter` instantiated.    | 1. Set up an ArrayList of input flows with area values in square decimeters. 2. Perform area conversion using `Converter`. | Area conversion using `Converter`                              | inputFlows, Converter instance | Flow objects with area values in square decimeters | Area values in input flows should be correctly converted. | Passed              |



### 2.1.3 UnitAsignment

| Test Case ID                        | Tester       | Summary of Failure | Initial State/ Preconditions | Procedure/User Steps                                       | Requirement/Use Case/Functionality                             | Inputs                     | Input Values                   | Expected Results                                | Pass/Fail/Untested |
|-------------------------------------|--------------|-------------------|------------------------------|-------------------------------------------------------------|----------------------------------------------------------------|----------------------------|---------------------------------|--------------------------------------------------|---------------------|
| test004_test001_UnitAssignmentMass  | João Santos | None              | `ArrayList` initialized with an input flow for mass.         | 1. Set up an ArrayList of input flows with mass value in kilograms. 2. Retrieve the unit of the input flow. | Unit assignment for mass in an input flow                      | inputFlows                | Flow object with mass value in kilograms | The unit of the input flow should be `Mass.KG`. | Passed              |
              


| Test Case ID                        | Tester       | Summary of Failure | Initial State/ Preconditions | Procedure/User Steps                                       | Requirement/Use Case/Functionality                             | Inputs                     | Input Values                   | Expected Results                                | Pass/Fail/Untested |
|-------------------------------------|--------------|-------------------|------------------------------|-------------------------------------------------------------|----------------------------------------------------------------|----------------------------|---------------------------------|--------------------------------------------------|---------------------|
| test004_test002_UnitAssignmentArea  | João Santos | None              | `ArrayList` initialized with an input flow for area.         | 1. Set up an ArrayList of input flows with area value in square centimeters. 2. Retrieve the unit of the input flow. | Unit assignment for area in an input flow                      | inputFlows                | Flow object with area value in square centimeters | The unit of the input flow should be `Area.CM2`. | Passed              |




| Test Case ID                        | Tester       | Summary of Failure | Initial State/ Preconditions | Procedure/User Steps                                       | Requirement/Use Case/Functionality                             | Inputs                     | Input Values                   | Expected Results                                | Pass/Fail/Untested |
|-------------------------------------|--------------|-------------------|------------------------------|-------------------------------------------------------------|----------------------------------------------------------------|----------------------------|---------------------------------|--------------------------------------------------|---------------------|
| test004_test003_UnitAssignmentVolume | João Santos | None              | `ArrayList` initialized with an input flow for volume.       | 1. Set up an ArrayList of input flows with volume value in cubic meters. 2. Retrieve the unit of the input flow. | Unit assignment for volume in an input flow                    | inputFlows                | Flow object with volume value in cubic meters | The unit of the input flow should be `Volume.M3`. | Passed              |


| Test Case ID                        | Tester       | Summary of Failure | Initial State/ Preconditions | Procedure/User Steps                                       | Requirement/Use Case/Functionality                             | Inputs                     | Input Values                   | Expected Results                                | Pass/Fail/Untested |
|-------------------------------------|--------------|-------------------|------------------------------|-------------------------------------------------------------|----------------------------------------------------------------|----------------------------|---------------------------------|--------------------------------------------------|---------------------|
| test004_test004_UnitAssignmentDistance | João Santos | None              | `ArrayList` initialized with an input flow for distance.     | 1. Set up an ArrayList of input flows with distance value in meters. 2. Retrieve the unit of the input flow. | Unit assignment for distance in an input flow                  | inputFlows                | Flow object with distance value in meters   | The unit of the input flow should be `Distance.M`. | Passed              |


| Test Case ID                        | Tester       | Summary of Failure | Initial State/ Preconditions | Procedure/User Steps                                       | Requirement/Use Case/Functionality                             | Inputs                     | Input Values                   | Expected Results                                | Pass/Fail/Untested |
|-------------------------------------|--------------|-------------------|------------------------------|-------------------------------------------------------------|----------------------------------------------------------------|----------------------------|---------------------------------|--------------------------------------------------|---------------------|
| test004_test005_UnitAssignmentEnergy | João Santos | None              | `ArrayList` initialized with an input flow for energy.       | 1. Set up an ArrayList of input flows with energy value in joules. 2. Retrieve the unit of the input flow. | Unit assignment for energy in an input flow                   | inputFlows                | Flow object with energy value in joules     | The unit of the input flow should be `Energy.J`. | Passed              |

</details>

<details>
 <summary> 2.2 Class FilterData </summary>

### 2.2.1 SendByCategory()

| Test Case ID                               | Tester       | Summary of Failure | Initial State/ Preconditions                           | Procedure/User Steps                                                                       | Requirement/Use Case/Functionality                                        | Inputs                         | Input Values                   | Expected Results                                                             | Pass/Fail/Untested |
|--------------------------------------------|--------------|-------------------|--------------------------------------------------------|--------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------|--------------------------------|---------------------------------|------------------------------------------------------------------------------|---------------------|
| test005_test001_SendByCategoryShouldBeCorrect | Joao Santos | None              | `ProductSystemData` initialized and CSV file successfully read during setup. | 1. Create a `SendFilteredData` filter using the initialized `ProductSystemData`. 2. Retrieve processes adhering to the specified category using the filter. | Sending processes by category using the filter                               | Filter object (`SendFilteredData`), ProductSystemData instance (`dataReader`) | Initialized CSV file path, Delimiter | The processes adhering to the specified category should be correctly filtered. | Passed              |

| Test Case ID                                     | Tester       | Summary of Failure | Initial State/ Preconditions                           | Procedure/User Steps                                            | Requirement/Use Case/Functionality                           | Inputs                         | Input Values       | Expected Results                                                             | Pass/Fail/Untested |
|--------------------------------------------------|--------------|-------------------|--------------------------------------------------------|-----------------------------------------------------------------|--------------------------------------------------------------|--------------------------------|---------------------|------------------------------------------------------------------------------|---------------------|
| test005_test002_SendByCategoryInvalidCategoryShouldThrowException | João Santos | None              | `SendFilteredData` filter object created with valid dataReader during setup. | 1. Create a `SendFilteredData` filter using the initialized `ProductSystemData`. 2. Attempt to retrieve processes with an invalid category. | Exception handling for invalid category in sendByCategory filter | Filter object (`SendFilteredData`), ProductSystemData instance (`dataReader`) | Invalid category string | An `EmptyListException` should be thrown for an invalid category.            | Passed              |

| Test Case ID                                  | Tester       | Summary of Failure | Initial State/ Preconditions                           | Procedure/User Steps                                            | Requirement/Use Case/Functionality                           | Inputs                         | Input Values | Expected Results                                                             | Pass/Fail/Untested |
|-----------------------------------------------|--------------|-------------------|--------------------------------------------------------|-----------------------------------------------------------------|--------------------------------------------------------------|--------------------------------|---------------|------------------------------------------------------------------------------|---------------------|
| test005_test003_SendByNullCategoryShouldThrowException | João Santos | None              | `SendFilteredData` filter object created with valid dataReader during setup. | 1. Create a `SendFilteredData` filter using the initialized `ProductSystemData`. 2. Attempt to retrieve processes with a null category. | Exception handling for null category in sendByCategory filter | Filter object (`SendFilteredData`), ProductSystemData instance (`dataReader`) | null          | An `EmptyListException` should be thrown for a null category.                | Passed              |

| Test Case ID                                       | Tester       | Summary of Failure | Initial State/ Preconditions                           | Procedure/User Steps                                            | Requirement/Use Case/Functionality                           | Inputs                         | Input Values | Expected Results                                                             | Pass/Fail/Untested |
|----------------------------------------------------|--------------|-------------------|--------------------------------------------------------|-----------------------------------------------------------------|--------------------------------------------------------------|--------------------------------|---------------|------------------------------------------------------------------------------|---------------------|
| test005_test004_SendByEmptyStringCategoryShouldNotReturnProcesses | João Santos | None              | `SendFilteredData` filter object created with valid dataReader during setup. | 1. Create a `SendFilteredData` filter using the initialized `ProductSystemData`. 2. Attempt to retrieve processes with an empty string category. | Exception handling for empty string category in sendByCategory filter | Filter object (`SendFilteredData`), ProductSystemData instance (`dataReader`) | Empty string    | An `EmptyListException` should be thrown for an empty string category.       | Passed              |



### 2.2.2 SendByProcessName()

| Test Case ID                                   | Tester       | Summary of Failure | Initial State/ Preconditions                           | Procedure/User Steps                                            | Requirement/Use Case/Functionality                           | Inputs                         | Input Values       | Expected Results                                                             | Pass/Fail/Untested |
|------------------------------------------------|--------------|-------------------|--------------------------------------------------------|-----------------------------------------------------------------|--------------------------------------------------------------|--------------------------------|---------------------|------------------------------------------------------------------------------|---------------------|
| test006_test001_SendByProcessNameShouldBeCorrect | João Santos | None              | `SendFilteredData` filter object created with valid dataReader during setup. | 1. Create a `SendFilteredData` filter using the initialized `ProductSystemData`. 2. Attempt to retrieve processes with a specified process name. | Sending processes by process name using the filter                  | Filter object (`SendFilteredData`), ProductSystemData instance (`dataReader`) | Process name string | The processes adhering to the specified process name should be correctly filtered. | Passed              |

| Test Case ID                                      | Tester       | Summary of Failure | Initial State/ Preconditions                           | Procedure/User Steps                                            | Requirement/Use Case/Functionality                           | Inputs                         | Input Values       | Expected Results                                                             | Pass/Fail/Untested |
|---------------------------------------------------|--------------|-------------------|--------------------------------------------------------|-----------------------------------------------------------------|--------------------------------------------------------------|--------------------------------|---------------------|------------------------------------------------------------------------------|---------------------|
| test006_test002_SendByNonExistentNameShouldThrowException | João Santos | None              | `SendFilteredData` filter object created with valid dataReader during setup. | 1. Create a `SendFilteredData` filter using the initialized `ProductSystemData`. 2. Attempt to retrieve processes with a non-existent process name. | Exception handling for non-existent name in sendByName filter   | Filter object (`SendFilteredData`), ProductSystemData instance (`dataReader`) | Non-existent name string | An `EmptyListException` should be thrown for a non-existent process name.  | Passed              |


| Test Case ID                                      | Tester       | Summary of Failure | Initial State/ Preconditions                           | Procedure/User Steps                                            | Requirement/Use Case/Functionality                           | Inputs                         | Input Values | Expected Results                                                             | Pass/Fail/Untested |
|---------------------------------------------------|--------------|-------------------|--------------------------------------------------------|-----------------------------------------------------------------|--------------------------------------------------------------|--------------------------------|---------------|------------------------------------------------------------------------------|---------------------|
| test006_test003_SendByNullNameShouldThrowException | João Santos | None              | `SendFilteredData` filter object created with valid dataReader during setup. | 1. Create a `SendFilteredData` filter using the initialized `ProductSystemData`. 2. Attempt to retrieve processes with a null process name. | Exception handling for null name in sendByName filter                  | Filter object (`SendFilteredData`), ProductSystemData instance (`dataReader`) | null          | An `EmptyListException` should be thrown for a null process name.             | Passed              |

| Test Case ID                                       | Tester       | Summary of Failure | Initial State/ Preconditions                           | Procedure/User Steps                                            | Requirement/Use Case/Functionality                           | Inputs                         | Input Values | Expected Results                                                             | Pass/Fail/Untested |
|----------------------------------------------------|--------------|-------------------|--------------------------------------------------------|-----------------------------------------------------------------|--------------------------------------------------------------|--------------------------------|---------------|------------------------------------------------------------------------------|---------------------|
| test006_test004_SendByEmptyStringNameShouldNotReturnProcesses | João Santos | None              | `SendFilteredData` filter object created with valid dataReader during setup. | 1. Create a `SendFilteredData` filter using the initialized `ProductSystemData`. 2. Attempt to retrieve processes with an empty string process name. | Exception handling for empty string name in sendByName filter      | Filter object (`SendFilteredData`), ProductSystemData instance (`dataReader`) | Empty string    | An `EmptyListException` should be thrown for an empty string process name.    | Passed              |

### 2.2.3 sendAll()

| Test Case ID                                  | Tester       | Summary of Failure | Initial State/ Preconditions                           | Procedure/User Steps                                            | Requirement/Use Case/Functionality                           | Inputs                         | Input Values | Expected Results                                                        | Pass/Fail/Untested |
|-----------------------------------------------|--------------|-------------------|--------------------------------------------------------|-----------------------------------------------------------------|--------------------------------------------------------------|--------------------------------|---------------|------------------------------------------------------------------------|---------------------|
| test007_sendAllShouldSendWholeProductSystem   | João Santos | None              | `SendFilteredData` filter object created with valid dataReader during setup. | 1. Create a `SendFilteredData` filter using the initialized `ProductSystemData`. 2. Attempt to retrieve the entire product system using sendAll. | Sending the entire product system using the filter                   | Filter object (`SendFilteredData`), ProductSystemData instance (`dataReader`) | N/A           | The entire product system should be correctly returned.                 | Passed              |

| Test Case ID                                 | Tester       | Summary of Failure | Initial State/ Preconditions                           | Procedure/User Steps                                            | Requirement/Use Case/Functionality                           | Inputs                         | Input Values       | Expected Results                                                                 | Pass/Fail/Untested |
|----------------------------------------------|--------------|-------------------|--------------------------------------------------------|-----------------------------------------------------------------|--------------------------------------------------------------|--------------------------------|---------------------|----------------------------------------------------------------------------------|---------------------|
| test008_FilterShouldNotReturnEmptyResults   | João Santos | None              | `SendFilteredData` filter object created with valid dataReader during setup. | 1. Create a `SendFilteredData` filter using the initialized `ProductSystemData`. 2. Attempt to retrieve processes by a non-existent process name and category. | Exception handling for empty results in sendByName and sendByCategory filters | Filter object (`SendFilteredData`), ProductSystemData instance (`dataReader`) | Non-existent name and category strings | An `EmptyListException` should be thrown for both non-existent name and category. | Passed              |


</details>

<details>
<summary> 2.3 Class ProductSystem</summary>

### 2.3.1 calculateWasteEliminated()

| Test Case ID                         | Tester       | Summary of Failure | Initial State/ Preconditions                                   | Procedure/User Steps                                                     | Requirement/Use Case/Functionality                                  | Inputs                             | Input Values                                                      | Expected Results                                                    | Pass/Fail/Untested |
|--------------------------------------|--------------|-------------------|----------------------------------------------------------------|--------------------------------------------------------------------------|-------------------------------------------------------------------|------------------------------------|--------------------------------------------------------------------|---------------------------------------------------------------------|---------------------|
|  test009_WasteShouldBeCorrectWithinRange | João Santos | None              | `ProductSystem` instance created with valid `ProductSystemData` during setup. | 1. Create a `ProductSystem` instance using the initialized `ProductSystemData`. 2. Calculate waste eliminated.                           | Waste calculation within the specified range.                     | ProductSystemData instance (`productSystemData`), Expected values | N/A                                                                | The waste eliminated should be within the expected range (0.01 tolerance). | Passed              |


### 2.3.2 calculateRecycledInput()

| Test Case ID                                   | Tester       | Summary of Failure | Initial State/ Preconditions                                   | Procedure/User Steps                                                     | Requirement/Use Case/Functionality                                  | Inputs                             | Input Values                                                      | Expected Results                                                 | Pass/Fail/Untested |
|------------------------------------------------|--------------|-------------------|----------------------------------------------------------------|--------------------------------------------------------------------------|-------------------------------------------------------------------|------------------------------------|--------------------------------------------------------------------|------------------------------------------------------------------|---------------------|
| test010_RecycledInputShouldBeCorrectWithinRange | João Santos | None              | `ProductSystem` instance created with valid `ProductSystemData` during setup. | 1. Create a `ProductSystem` instance using the initialized `ProductSystemData`. 2. Calculate recycled input.                          | Recycled input calculation within the specified range.             | ProductSystemData instance (`productSystemData`), Expected values | N/A                                                                | The recycled input should be within the expected range (0.01 tolerance). | Passed              |


### 2.3.3 calculateMass()

| Test Case ID                            | Tester       | Summary of Failure | Initial State/ Preconditions                                   | Procedure/User Steps                                                     | Requirement/Use Case/Functionality                                  | Inputs                             | Input Values                                                      | Expected Results                                            | Pass/Fail/Untested |
|-----------------------------------------|--------------|-------------------|----------------------------------------------------------------|--------------------------------------------------------------------------|-------------------------------------------------------------------|------------------------------------|--------------------------------------------------------------------|-------------------------------------------------------------|---------------------|
| test011_MassShouldBeCorrectWithinRange | João Santos | None              | `ProductSystem` instance created with valid `ProductSystemData` during setup. | 1. Create a `ProductSystem` instance using the initialized `ProductSystemData`. 2. Calculate mass.                                  | Mass calculation within the specified range.                     | ProductSystemData instance (`productSystemData`), Expected values | N/A                                                                | The mass should be within the expected range (0.01 tolerance). | Passed              |


### 2.3.4 calculateNecessaryEnergyForPrimaryMaterials()

| Test Case ID                                            | Tester       | Summary of Failure | Initial State/ Preconditions                                   | Procedure/User Steps                                                     | Requirement/Use Case/Functionality                                  | Inputs                             | Input Values                                                      | Expected Results                                                              | Pass/Fail/Untested |
|---------------------------------------------------------|--------------|-------------------|----------------------------------------------------------------|--------------------------------------------------------------------------|-------------------------------------------------------------------|------------------------------------|--------------------------------------------------------------------|-------------------------------------------------------------------------------|---------------------|
| test012_NecessaryEnergyForPrimaryMaterialsShouldBeCorrectWithinRange | João Santos | None              | `ProductSystem` instance created with valid `ProductSystemData` during setup. | 1. Create a `ProductSystem` instance using the initialized `ProductSystemData`. 2. Calculate necessary energy for primary materials. | Necessary energy calculation for primary materials within the specified range. | ProductSystemData instance (`productSystemData`), Expected values | N/A                                                                | The necessary energy for primary materials should be within the expected range (0.01 tolerance). | Passed              |


### 2.3.5 calculateNecessaryEnergyForSecondaryMaterials()

| Test Case ID                                                      | Tester       | Summary of Failure | Initial State/ Preconditions                                   | Procedure/User Steps                                                     | Requirement/Use Case/Functionality                                  | Inputs                                    | Input Values                                                      | Expected Results                                                              | Pass/Fail/Untested |
|-------------------------------------------------------------------|--------------|-------------------|----------------------------------------------------------------|--------------------------------------------------------------------------|-------------------------------------------------------------------|-------------------------------------------|--------------------------------------------------------------------|-------------------------------------------------------------------------------|---------------------|
| test013_NecessaryEnergyForSecondaryyMaterialsShouldBeCorrectWithinRange | João Santos | None              | `ProductSystem` instance created with valid `ProductSystemData` during setup. | 1. Create a `ProductSystem` instance using the initialized `ProductSystemData`. 2. Calculate necessary energy for secondary materials. | Necessary energy calculation for secondary materials within the specified range. | ProductSystemData instance (`productSystemData`), Expected values | N/A                                                                | The necessary energy for secondary materials should be within the expected range (0.01 tolerance). | Passed              |


### 2.3.6 GettersAndSetters()


| Test Case ID                         | Tester       | Summary of Failure | Initial State/ Preconditions                                   | Procedure/User Steps                                                     | Requirement/Use Case/Functionality                                  | Inputs                                    | Input Values                                                      | Expected Results                                               | Pass/Fail/Untested |
|--------------------------------------|--------------|-------------------|----------------------------------------------------------------|--------------------------------------------------------------------------|-------------------------------------------------------------------|-------------------------------------------|--------------------------------------------------------------------|-----------------------------------------------------------------|---------------------|
| test014_VerifyGettersAndSetters       | João Santos | None              | `ProductSystem` instance created with valid `ProductSystemData` during setup. | 1. Create a `ProductSystem` instance using the initialized `ProductSystemData`. 2. Set product lifetime and utility. 3. Get and verify the updated values. | Verification of getters and setters in the `ProductSystem` class. | ProductSystemData instance (`productSystemData`), Expected values | N/A                                                                | The updated lifetime and utility values should match the expected values. | Passed              |
| test015_VerifyModifications           | João Santos | None              | `ProductSystem` instance created with valid `ProductSystemData` during setup. | 1. Create a `ProductSystem` instance using the initialized `ProductSystemData`. 2. Create a new `ProductSystemData` instance. 3. Set the new `ProductSystemData` in the `ProductSystem` instance. 4. Get and verify the updated `ProductSystemData`. | Verification of modifications in the `ProductSystem` class.      | ProductSystemData instances (`productSystemData`, `newproductSystemData`) | N/A                                                                | The updated `ProductSystemData` should match the expected new `ProductSystemData`. | Passed              |

</details>

<details>
<summary> 2.4 Class CircularityCalculator</summary>

### 2.4.1 CalculateX()

| Test Case ID                      | Tester       | Summary of Failure | Initial State/ Preconditions                                   | Procedure/User Steps                                                     | Requirement/Use Case/Functionality                                  | Inputs                                   | Input Values                                                      | Expected Results                          | Pass/Fail/Untested |
|-----------------------------------|--------------|-------------------|----------------------------------------------------------------|--------------------------------------------------------------------------|-------------------------------------------------------------------|------------------------------------------|--------------------------------------------------------------------|-------------------------------------------|---------------------|
| test016_CalculateXWithValidData   | João Santos | None              | `ProductSystem` and `ProductSystemData` instances created with valid data during setup. | 1. Create `ProductSystemData` and `ProductSystem` instances using valid data. 2. Create a `CircularityCalculator` instance with the `ProductSystem`. 3. Call the `calculateX` method. 4. Get and verify the calculated `X` value. | Calculation of X using the `calculateCircularityIndexTotal` method. | ProductSystemData and ProductSystem instances (`productSystemData`, `productSystem`), Expected value | N/A                                                                | The calculated `X` value should match the expected value (9.0). | Passed              |


### 2.4.2 CalculateUtilityFactor()

| Test Case ID                                  | Tester       | Summary of Failure | Initial State/ Preconditions                                   | Procedure/User Steps                                                     | Requirement/Use Case/Functionality                                  | Inputs                                   | Input Values                                                      | Expected Results                                       | Pass/Fail/Untested |
|-----------------------------------------------|--------------|-------------------|----------------------------------------------------------------|--------------------------------------------------------------------------|-------------------------------------------------------------------|------------------------------------------|--------------------------------------------------------------------|--------------------------------------------------------|---------------------|
| test017_test001_CalculateUtilityFactorWithValidData | João Santos | None              | `ProductSystem` and `ProductSystemData` instances created with valid data during setup. `calculateX` method invoked before calculating utility factor. | 1. Create `ProductSystemData` and `ProductSystem` instances using valid data. 2. Create a `CircularityCalculator` instance with the `ProductSystem`. 3. Calculate `X` using the `calculateX` method. 4. Call the `calculateUtilityFactor` method. 5. Get and verify the calculated `UtilityFactor`. 6. Calculate the expected result based on the formula. | Calculation of Utility Factor with valid data. | ProductSystemData and ProductSystem instances (`productSystemData`, `productSystem`), Expected value | N/A                                                                | The calculated `UtilityFactor` should match the expected result. | Passed              |

| Test Case ID                                | Tester       | Summary of Failure | Initial State/ Preconditions                                   | Procedure/User Steps                                                     | Requirement/Use Case/Functionality                                  | Inputs                                   | Input Values                                                      | Expected Results                                       | Pass/Fail/Untested |
|---------------------------------------------|--------------|-------------------|----------------------------------------------------------------|--------------------------------------------------------------------------|-------------------------------------------------------------------|------------------------------------------|--------------------------------------------------------------------|--------------------------------------------------------|---------------------|
| Test017_test002_CalculateUtilityFactorWithZeroX | João Santos | None              | `ProductSystem` and `ProductSystemData` instances created with valid data during setup. `calculateX` method invoked before calculating utility factor. | 1. Create `ProductSystemData` and `ProductSystem` instances using valid data. 2. Create a `CircularityCalculator` instance with the `ProductSystem`. 3. Calculate `X` using the `calculateX` method. 4. Call the `calculateUtilityFactor` method. 5. Get and verify the calculated `UtilityFactor`. 6. Calculate the expected result based on the formula. | Calculation of Utility Factor with zero `X`.          | ProductSystemData and ProductSystem instances (`productSystemData`, `productSystem`), Expected value | N/A                                                                | The calculated `UtilityFactor` should match the expected result, considering `X` is zero. | Passed              |

### 2.4.3 CalculateLinearFlowIndex()

| Test Case ID                            | Tester       | Summary of Failure | Initial State/ Preconditions                                   | Procedure/User Steps                                                     | Requirement/Use Case/Functionality                              | Inputs                                   | Input Values                                                      | Expected Results                                       | Pass/Fail/Untested |
|-----------------------------------------|--------------|-------------------|----------------------------------------------------------------|--------------------------------------------------------------------------|---------------------------------------------------------------|------------------------------------------|--------------------------------------------------------------------|--------------------------------------------------------|---------------------|
| test018_CalculateLinearFlowIndexWithValidData | João Santos | None              | `ProductSystem` and `ProductSystemData` instances created with valid data during setup. | 1. Create `ProductSystemData` and `ProductSystem` instances using valid data. 2. Create a `CircularityCalculator` instance with the `ProductSystem`. 3. Call the `calculateLinearFlowIndex` method. 4. Get and verify the calculated `LinearFlowIndex`. | Calculation of Linear Flow Index with valid data.             | ProductSystemData and ProductSystem instances (`productSystemData`, `productSystem`), Expected value | N/A                                                                | The calculated `LinearFlowIndex` should match the expected result (0.9602633576265607). | Passed              |


### 2.4.4 calculateCircularityIndex()

| Test Case ID                                   | Tester       | Summary of Failure | Initial State/ Preconditions                                   | Procedure/User Steps                                                     | Requirement/Use Case/Functionality                           | Inputs                                   | Input Values                                                      | Expected Results                                       | Pass/Fail/Untested |
|------------------------------------------------|--------------|-------------------|----------------------------------------------------------------|--------------------------------------------------------------------------|---------------------------------------------------------------|------------------------------------------|--------------------------------------------------------------------|--------------------------------------------------------|---------------------|
| test019_CalculateCircularityIndexWithValidData | João Santos | None              | `ProductSystem` and `ProductSystemData` instances created with valid data during setup. | 1. Create `ProductSystemData` and `ProductSystem` instances using valid data. 2. Create a `CircularityCalculator` instance with the `ProductSystem`. 3. Call the `calculateCircularityIndex` method. 4. Get and verify the calculated Circularity Index (MCIp). | Calculation of Circularity Index (MCIp) with valid data.        | ProductSystemData and ProductSystem instances (`productSystemData`, `productSystem`), Expected value | N/A                                                                | The calculated Circularity Index (MCIp) should match the expected result (0.9039736642373439). | Passed              |


### 2.4.5 Getters and Setters
| Test Case ID         | Tester       | Summary of Failure | Initial State/ Preconditions                                   | Procedure/User Steps                                                     | Requirement/Use Case/Functionality               | Inputs                                   | Input Values                                                      | Expected Results                                | Pass/Fail/Untested |
|-----------------------|--------------|-------------------|----------------------------------------------------------------|--------------------------------------------------------------------------|------------------------------------------------|------------------------------------------|--------------------------------------------------------------------|-------------------------------------------------|---------------------|
| test020_VerifyGetAndSet | João Santos | None              | `ProductSystem` and `ProductSystemData` instances created with valid data during setup. | 1. Create `ProductSystemData` and `ProductSystem` instances using valid data. 2. Create a `CircularityCalculator` instance with the initial `ProductSystem`. 3. Create a new `ProductSystem` instance. 4. Set the new `ProductSystem` using `setProductSystem`. 5. Retrieve the `ProductSystem` using `getProductSystem`. 6. Assert that the retrieved `ProductSystem` matches the one that was set. | Verification of getters and setters in CircularityCalculator. | ProductSystem and CircularityCalculator instances (`productSystem`, `circularityCalculator`), New ProductSystem instance | N/A                                                                | The retrieved ProductSystem should match the one that was set. | Passed              |

</details>

<details>
<summary>  2.5 Class ReportMaker </summary>

### 2.5.1 exportInformationToCsv(Filepath)

| Test Case ID                   | Tester       | Summary of Failure | Initial State/ Preconditions                                              | Procedure/User Steps                                                                                                        | Requirement/Use Case/Functionality               | Inputs                      | Input Values                                                         | Expected Results                                        | Pass/Fail/Untested |
|---------------------------------|--------------|-------------------|------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------|-----------------------------|----------------------------------------------------------------------|---------------------------------------------------------|---------------------|
| Test021_ValidExport     | João Santos | None              | `ProductSystemData`, `ProductSystem`, and `CircularityCalculator` instances initialized and calculated during setup. | 1. Create a `ReportMaker` object with the initialized `ProductSystem` and `CircularityCalculator`. 2. Execute `exportInformationToCsv` method with a valid file path. 3. Check if the file was created. 4. Check the content of the file for expected data. | Functionality of exporting information to CSV file. | ProductSystem, CircularityCalculator, ReportMaker | Valid file path ("src/test/java/sphereWizard/Exporter/testFilePath.csv") | 1. File should be created. 2. File content should match the expected format. | Passed              |


</details>