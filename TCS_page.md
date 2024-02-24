Trabalho Prático - ESII - GRUPO22

# Histórico de Versões
|Version number | Implemented by |  Revision date | Approved By   | Approved Date   | Reason  |
|---------------|----------------|----------------|---------------|-----------------|---------|
| 2.0           |  João Santos   |    13/01/2023  |  Group22      | 14/01/2023  | implementation of corrections demanded by the course   |   



# Table of Contents

 1. Introduction
 - 1.1 document ID
 - 1.2 Scope
 - 1.3 Repository
 - 1.4 References
 - 1.5 Glossary

 2. Features/items to test

 3. Testing Details

 4. Tests ID
  
 5. Pass or fail criteria





# 1. Introduction
<details>
<summary> Introduction </summary>

### 1.1 Document ID
 TestCaseSpecification_Grupo22

### 1.2 Scope

This Test Case Specification report is being conducted as part of the project for the Software Engineering II course. As the name suggests, the purpose of this report is to specify BlackBoxTests, as well as all documentation related to the approaches made and expected results.

Throughout the module development, unit tests were conducted on the methods that, in our opinion, were crucial for the proper functioning of the application.

This report provides all the necessary information for conducting the tests, as well as the tools and techniques used for this purpose.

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

# 2. Features/Items to test

| Items to test | Description     |  Requisites    |Responsibility | 
|---------------|----------------|-----------------|---------------|
| ProductSystemData |   Item responsible for parsing the csv file, importing the data into the program into separate variables and create a temporary version of the final object ProductSystem  |   Data import, File Parsing, Error handling, handle conversions, validation of data imported  | João Santos e sónia Degtyareva  |    
| FilterData    | Filter the information present in ProductSystemData objects  |  Manipulating and editing information, validating filtering logic, performance,   Data model creation    | João Santos  e sónia Degtyareva |
| ProductSystem | Item responsible for storing a complete version of the supplyChain provided in the CSV file with all the new information necessary for the calculator component.     | Data storage, Data Retrieval, Error handling, Data model creation       | Pedro Pinho e joao Santos       |    
| CircularityCalculator | Item responsible for taking necessary information from productSystem objects, and using it to calculate the necessary information ( mainly circularity index )     | data retrieval, data creation, data validation, accuracy and perforrmance.       |     Hugo Sousa e  Pedro Pinho      |  
| ReportMaker | Item responsible from taking the necessary data from product system and calculator in order to create and export a report with the desired information    | Data creation, Data validation, Data modelling, Performance,  Exporting data   |  Sónia Degtyareva e  Hugo Sousa |   


# 3. Testing Details

To ensure software quality, tests were conducted to make the software robust and resilient to failures. Considering this, techniques such as ECP (Equivalence Class Partitioning) and BVA (Boundary Value Analysis) were employed.

Initially, the most important methods of the entire project were identified, and tables were created taking into account the aforementioned techniques. Subsequently, the testing code was developed using the JUnit framework.

For the ECP technique, tables were created identifying valid and invalid equivalence classes for each method. Test cases were then designed based on these classes. In the case of BVA, inputs were identified where preconditions are ensured, as well as the opposite.

To conclude, a table will be created with test cases for each method, specifying the associated ECP, boundary cases (BVA), expected result, obtained result, and the test result. This approach aims to detect the highest number of errors with the fewest test cases executed.

# 4. Tests ID

In this section, all ECP and BVA tables for each method, conducted by the group, are identified.
## 1. ProductSystemData

- ProductSystemData is the first item to test, it is responsible for 4 mains things : 

`Parsing` - The item (ProductSystemData) is responsible for going through the CSV file provided and ensuring that the structure is correct and there are no errors;

`ReadingCsv` - Reading the information provided through the Csv file into various variables inside the program to correctly work with the information provided;

`Unit assignment` - This item is also responsible for not letting many of the values be taken in as negative values, listen in the user manual.

`Unit conversion` - The program sphereWizard support various units of measurement, listed in the user manual. the item productsystemData is responsible for converting the units into the standardized unit used in the program.


### 1.1 Parsing Functionality 

> ECP table for parsing functionality 

| Use Case | Criteria | Valid Equivalence Class | Invalid Equivalence Class | 
|------|----------|-------------------------|---------------------------|
| Caso 1 (valid file) | File Path | Valid path | !valid path | 
| Caso 2 (valid delimiter) | Delimiter | Valid Delimiter | !valid Delimiter | 
| Caso 3 (empty file path) | File Path | empty | none |  
| Caso 4 (null delimiter) | Delimiter | null | none |  

> BVA for parsing functionality

. Should accept a valid file path, along with a valid delimiter. Consequentially the only valid situation is when a `filepath is correct, the document is well formed and the delimiter was correctly given` - this is both the maximum and minimum valid values;
Consequentially if any `filepath is incorrect, the document is mal-formed or the delimiter given was not the correct one ";"` is both the maximum and minimum invalid values.

### 1.2 ReadCsv Functionality 

> ECP table for ReadCsv functionality 

| Use Case | Criteria | Valid Equivalence Class | Invalid Equivalence Class | 
|------|----------|-------------------------|---------------------------|
| Caso 1 (valid content) | CSV content | Well-formed document | !Well-formed document | 
| Caso 2 (empty content)| CSV content | empty | non-empty | 
| Caso 3 (empty content in file) | CSV content | missing columns, missing statements| none |  


> BVA for readCSV functionality

. Should be able to `read any document that adheres to the rules set in the (User Manual) section of this gitlab`, this would be both, the maximum value and minimum value for the valid cases since the document is required to follow those rules.
Consequentially if `there are any issues with adhering to the rules`, this being both the maximum and minimum value for the invalid cases, the program should be able to handle it gracefully, informing the user that the document is malformed.

### 1.3 Unit assignment

> ECP table for Unit assignment

| Use Case | Criteria | Valid Equivalence Class | Invalid Equivalence Class | 
|------|----------|-------------------------|---------------------------|
| Caso 1 (valid units) | unit measurements| units support by the program | units not supported by the program | 
| Caso 2 (unit values)| unit values | values for units that are valid (e.g. weight being positive)| negative values for elements that don't accept negative values (e.g. negative weights) | 
| Caso 3 (null values) | unit values | null values | !null values|  

> BVA for unit assignment

- In our program, variables regarding unit measurements are always enumerators, thus the values for those enumeratos (e.g KG) are the only valid values, thus they are both the minimun and maximum valid values.
Consequentially any unit not supported by the program (e.g. lbs) are both the minimum and maximum invalid values.

### 1.4 Unit Conversion

> ECP table for Unit Conversion

| Use Case | Criteria | Valid Equivalence Class | Invalid Equivalence Class | 
|------|----------|-------------------------|---------------------------|
| Caso 1 (valid values) | values | numeric value within the valid range | numeric values outside valid range| 
| Caso 2 (units)| values | values for units are valid meaning, non zero, since converter can convert both positive and negative values | values are 0. | 
| Caso 3 (null values) | values | null values | !null values|  

> BVA for unit conversion

- The unit conversion should be tested, when it comes to BVA in terms of values.

. Each unit should be tested to see if it successfully converts, values in the upper bound range of double variables since those are the ones we'll be using inside the program.
. They should also be tested for values -1, 0 and 1 since these are cases close to extreme situations ( converter doesn't take in 0 values ).


## 2. FilterDataTest

- The group has found that all methods in this class are crucial for the function of the program and have decided to thoroughly test them. The reason for this is because this class is used by the ProductSystemData class to filter all the processes by `name`, `category` or `all` before sending the desired processes to the class ProductSystem, where aditional info will be calculated and the modellation of the supply chain will be complete.
    Previously this analyzis was made on paper and was identified in the test Documentation section of the wiki in the documents for each test specification. Following the critique to the first milestone, the group has decided to write all the ECP and BVA tables necessary in this section of the wiki in order to show that such analysis was done and that code coverage isn't extended ( or if it is, not by much ) by the further detailing of laying the tests down into tables.

- Dependencies of the filterData class: All methods in class depends on the correct functionality of `readCSV()` method in order to initialize the necessary data for testing. This happens because FilterData is dependant on there existing a productSystemData object. 

### 2.1. SendByCategory(String category) method 

- All test methods identified under this section are destined to test the sendByCategory method takes in a String as the desired category of the process(es) to send to productSystem.


> ECP table for SendByCategory(String category)

| Test | Criteria | Valid Equivalence Class | Invalid Equivalence Class | Expected Result | 
|------|----------|-------------------------|---------------------------|-----------------|
| test005_test001_SendByCategoryShouldBeCorrect() | Category | Valid Category | Invalid Category | Processes with the specified category should be returned | 
| test005_test002_SendByCategoryInvalidCategoryShouldThrowException() |  Invalid Category | Nonexistent category | - | EmptyListException should be thrown | 



> BVA table for SendByCategory(String category)

| Test | Criteria | Boundary Value | Expected Value | 
|------|----------|-----------------|-----------------|
| test005_test003_SendByNullCategoryShouldThrowException()| Category | null | EmptyListException should be thrown | 
| test005_test004_SendByEmptyStringCategoryShouldNotReturnProcesses()| Category | Empty String | EmptyListException should be thrown | 


### 2.2. SendByName(String name) method 

- All test methods identified under this section are destined to test the sendByName method; it takes in a String as the desired name of the process(es) to send to productSystem.

> ECP table for SendByCategory(String name)

| Test | Criteria | Valid Equivalence Class | Invalid Equivalence Class | Expected Result | 
|------|----------|-------------------------|---------------------------|-----------------|
| test006_test001_SendByProcessNameShouldBeCorrect() | Name | Valid Name| any name not present in processes | Processes with the specified name should be returned | 
| test006_test002_SendByNameNonExistentNameShouldThrowException() | Name | empty | none | EmptyListException should be thrown | 



> BVA table for SendByName(String name)

| Test                                                      | Criteria | Boundary Value                        | Expected Value                           |
|-----------------------------------------------------------|----------|---------------------------------------|------------------------------------------|
| test006_test003_SendByNullNameShouldThrowException()      | name     | null                                  | EmptyListException should be thrown     |
| test006_test001_SendByNameShouldBeCorrect()                | name     | smallest string present in processes | processes should be returned            |
| test006_test004_SendByEmptyStringNameShouldNotReturnProcesses() | name     | empty ("")                            | EmptyListException should be thrown     |





### 2.3. SendAll() method 

. There is only one test for this method since it doesn't make sense to do ECP and BVA analysis for this method. There is not a scenario where it is possible to send a !ProductSystemData object to FilterData so it doesn't make sense to try to test is in a BVA approach.

> ECP Table 

| Test | Criteria | Valid Equivalence Class | Invalid Equivalence Class | Expected Result | 
|------|----------|-------------------------|---------------------------|-----------------|
| test007_sendAllShouldSendWholeProductSystem | - | - | - | Entire product system should be returned | 

> BVA table 

| Test | Criteria | Boundary Value | Expected Value | 
|------|----------|-----------------|-----------------|
| test007_sendAllShouldSendWholeProductSystem | - | - | Entire product system should be returned |


## 3. ProductSystem

- The group has found that a lot of methods in this class are crucial for the function of the program and have decided to thoroughly test them. The most important methods to test are `calculateWasteEliminated()`, `calculateRecycledInput()`, `calculateMass()`, `calculateNecessaryEnergyForPrimaryMaterials()` and `calculateNecessaryEnergyForSecondaryMaterials()`.
  These methods are crucial for the program, since they complete the modelling of the supplychain; once the program gets to this class, the productSystem object will track all necessary variables to calculate the circularity index and form the report.

    Previously this analysis was made on paper and was identified in the test Documentation section of the wiki in the documents for each test specification. Following the critique to the first milestone, the group has decided to write all the ECP and BVA tables necessary in this section of the wiki in order to show that such analysis was done and that code coverage isn't extended ( or if it is, not by much ) by the further detailing of laying the tests down into tables.

- Dependencies of the ProductSystem class: All methods in class depends on the correct functionality of `readCSV()` method in order to initialize the necessary data for testing. This happens because ProductSystemData is a variable of the ProductSystem class.


### 3.1. calculateWasteEliminated() method 

. There is only one test for this method since it doesn't make sense to do ECP and BVA analysis for this method.

Why does this ECP table only have one possible value? Notice that the method calculateWasteEliminated() is used to access the productSystemData's information about flows, taking it's values where necessary and adding them as total waste to be eliminated so it only makes logical sense to test the result of the sum within an acceptable range.

Why don't we test let's say for waste being lower than 0 ? if you notice back in the document, the method ReadCSV() doesn't accept values under 0 for weight, thus this will never happen when we're at this part of the program; So it follows that negative waste values are not within the valid range of inputs for this particular use case. We found that this reasoning applies to all methods in this test case, so the tests here only serve to confirm that calculation is done correctly.

- ECP table 

| Test | Criteria | Valid Equivalence Class | Invalid Equivalence Class | Expected Result |
|------|----------|-------------------------|---------------------------|-----------------|
| test009_WasteShouldBeCorrectWithinRange | flows for waste calculation | flow in ProductSystemData object  | - | Calculated waste eliminated should match the expected value within an acceptable tolerance (e.g., 0.01) | 

- BVA table 

| Test | Criteria | Boundary Value | Expected Result | 
|------|----------|-----------------|-----------------|
| test009_WasteShouldBeCorrectWithinRange | Valid Range | Non-negative values | Calculated waste eliminated should match the expected value within an acceptable tolerance (0.01) |  


### 3.2. calculateRecycledInput() method 

- ECP table

| Test | Criteria | Valid Equivalence Class | Invalid Equivalence Class | Expected Result | 
|------|----------|-------------------------|---------------------------|-----------------|
| test010_RecycledInputShouldBeCorrectWithinRange | Flows for recycled input calculation | Flows in ProductSystemData object | - | Calculated recycled input should match the expected value within an acceptable tolerance (0.01) | 

- BVA table

| Test | Criteria | Boundary Value | Expected Result | 
|------|----------|-----------------|-----------------|
| test010_RecycledInputShouldBeCorrectWithinRange | Valid Range | Non-negative values | Calculated recycled input should match the expected value within an acceptable tolerance (0.01) | |


### 3.3. calculateMass() method 

- ECP table

| Test | Criteria | Valid Equivalence Class | Invalid Equivalence Class | Expected Result |
|------|----------|-------------------------|---------------------------|-----------------|
| test011_MassShouldBeCorrectWithinRange | Flows for mass calculation | Flows in ProductSystemData object | - | Calculated mass should match the expected value within an acceptable tolerance (0.01) | 


- BVA table

| Test | Criteria | Boundary Value | Expected Result | 
|------|----------|-----------------|-----------------|
| test011_MassShouldBeCorrectWithinRange | Valid Range | Non-negative values | Calculated mass should match the expected value within an acceptable tolerance (0.01) |

### 3.4. calculateNecessaryEnergyForPrimaryMaterials() method 

- ECP table

| Test | Criteria | Valid Equivalence Class | Invalid Equivalence Class | Expected Result | 
|------|----------|-------------------------|---------------------------|-----------------|
| test012_NecessaryEnergyForPrimaryMaterialsShouldBeCorrectWithinRange  | Flows for necessary energy calculation | Flows in ProductSystemData object | - | Calculated necessary energy for primary materials should match the expected value within an acceptable tolerance (0.01) | 


- BVA table

| Test | Criteria | Boundary Value | Expected Result | 
|------|----------|-----------------|-----------------|
|  test012_NecessaryEnergyForPrimaryMaterialsShouldBeCorrectWithinRange | Valid Range | Non-negative values | Calculated necessary energy for secondary materials should match the expected value within an acceptable tolerance (0.01) | 


### 3.5 calculateNecessaryEnergyForSecondaryMaterials() method

- ECP table

| Test | Criteria | Valid Equivalence Class | Invalid Equivalence Class | Expected Result |
|------|----------|-------------------------|---------------------------|-----------------|
| test013_NecessaryEnergyForSecondaryyMaterialsShouldBeCorrectWithinRange  | Flows for necessary energy calculation | Flows in ProductSystemData object | - | Calculated necessary energy for secondary materials should match the expected value within an acceptable tolerance (0.01) |



- BVA table


| Test | Criteria | Boundary Value | Expected Result |
|------|----------|-----------------|------------------|
| test013_NecessaryEnergyForSecondaryyMaterialsShouldBeCorrectWithinRange | Valid Range | Non-negative values | Calculated necessary energy for secondary materials should match the expected value within an acceptable tolerance (0.01) |



### Section Conclusion : The testing of the ProductSystem's chosen methods has been performed. The testing involved both Equivalence Class Partitioning (ECP) and Boundary Value Analysis (BVA) to ensure that the methods correctly calculate the desired values within acceptable ranges. This proves that the item product system has passed all necessary testing and was successfuly implemented.


## 4. CircularityCalculator

- The group has found that most methods in circularityCalculator are worth studying and testing. These methods work for the final calculations prior to the creation of the report. this is the component that effectively calculates the MCI provided to the user, therefore the item to test here is the CircularityCalculator component itself, and it'll only pass testing if all it's method are correctly implemented.

    Previously this analysis was made on paper and was identified in the test Documentation section of the wiki in the documents for each test specification.

    We have found that the CircularityCalculator's BVA and ECP tests suffer from the same effect the ones in FilterData do, all the methods in circularityCalculator do is access the productSystem object's data, traverse it's flows and do various calculations with said flows, so for the most part the methods are either right or wrong in terms of ECP testing and for BVA tests, the only possible situation would be with a large/small number of flows, However " a large number of flows " is very relative, so the group decided to use a placeholder normal document that we expect the program to be able to process and we will be performing the tests for this class with that same document.

- Dependencies of the CircularityCalculator class: All methods in this class depend on there existing a productSystem object from where the calculator can take necessary information about the supplychain, utility or lifetime of product.

### Calculatex() method

- ECP table

| Test | Criteria | Valid Equivalence Class | Invalid Equivalence Class | Expected Result |
|------|----------|-------------------------|---------------------------|-----------------|
| Test016_CalculateXWithValidData | Flows for calculation | Valid flows in the productSystem | None | Calculated x value should be within the expected range |
| *Test002_CalculatexWithEmptyFlows* | - | Empty flows in the productSystem | None | This situation should be impossible to create since productSystemData doesn't allow for the creation of empty flows. |


- BVA table 

| Test | Criteria | Boundary Value | Expected Result | 
|------|----------|-----------------|-----------------|-------|
| - | Flows for calculation | Large number of flows | Calculated x value should be within the expected range |
| CalculatexWithMinimumFlows | Flows for calculation | Minimum number of flows | This test is covered by Test016_CalculateXwithValidData | 


### CalculateUtilityFactor() method

- ECP table

| Test | Criteria | Valid Equivalence Class | Invalid Equivalence Class | Expected Result | 
|------|----------|-------------------------|---------------------------|-----------------|--------|
| Test017_test001_CalculateUtilityFactorWithValidData | x value for calculation | Valid X value | Invalid x value (e.g., zero) | Calculated utility factor should be within the expected range |
| CalculateUtilityFactorWithZeroX | x value as 0 | Non-zero x value | Zero x value | - |


- BVA table 

| Test | Criteria | Boundary Value | Expected Result | 
|------|----------|-----------------|-----------------|
| Test017_test001_CalculateUtilityFactorWithValidData | x value for calculation ( this value should be able to be high or low )  | Large x value | Calculated utility factor should be within the expected range | 


### CalculateLinearFlowIndex() method

- ECP table

| Test | Criteria | Valid Equivalence Class | Invalid Equivalence Class | Expected Result | 
|------|----------|-------------------------|---------------------------|-----------------|
| Test018_CalculateLinearFlowIndexWithValidData | Utility factor for calculation | Valid utility factor | Invalid utility factor (e.g., negative) | Calculated linear flow index should be within the expected range | 


- BVA table 

| Test | Criteria | Boundary Value | Expected Result | 
|------|----------|-----------------|-----------------|
| Test018_CalculateLinearFlowIndexWithValidData | Utility factor for calculation | Large utility factor | Calculated linear flow index should be within the expected range | 
| Test018_CalculateLinearFlowIndexWithValidData | Utility factor for calculation | Minimum utility factor | Calculated linear flow index should be within the expected range | 

### CalculateCircularityIndex() method

- ECP table

| Test | Criteria | Valid Equivalence Class | Invalid Equivalence Class | Expected Result | 
|------|----------|-------------------------|---------------------------|-----------------|--------|
| Test019_CalculateCircularityIndexWithValidData() | Linear flow index for calculation | Valid linear flow index | Invalid linear flow index (e.g., negative) | Calculated circularity index should be within the expected range | 

- BVA table 

| Test | Criteria | Boundary Value | Expected Result | 
|------|----------|-----------------|-----------------|
| Test019_CalculateCircularityIndexWithValidData() | Linear flow index for calculation | Large linear flow index | Calculated circularity index should be within the expected range | 

### Section Conclusion : having tested most of the methods in circularity calculator, the group has found that the item circularity calculator has been proven to have been implemented correctly.

## 5. ReportMaker

- Finally The group has tested the ReportMaker. The method works for the final step of the program, proving that effectively, the program does provide the main desired thing, a report that represents the supply chain along with it's circularity index.

    Previously this analysis was made on paper and was identified in the test Documentation section of the wiki in the documents for each test specification.

- Dependencies of the ReportMaker class: the class depends on there existing a productSystem object along with a calculator object, for those are tasked with creating important information necessary for the report class to create the file it is supposed to export in a pre-determined format. 

### ExportInformationToCsv() method

#### ExportInformationToCsv Method:

- ECP table

| Test | Criteria | Valid Equivalence Class | Invalid Equivalence Class | Expected Result |
|------|----------|-------------------------|---------------------------|-----------------|
| Test021_ValidExport | Product System and Calculator | Valid instances of ProductSystem and CircularityCalculator | Non valid instances of ProductSystem and Calculator ( this can never happen ) | CSV file should be created successfully with expected data | 
| ExportWithInvalidCircularityCalculator | Product System and Calculator | Invalid CircularityCalculator instance (e.g., null) | - | this situation cannot be recreated | 
| ExportWithInvalidFilePath | Product System and Calculator | Valid instances of ProductSystem and CircularityCalculator | Invalid file path (e.g., null or empty) | FileNotFound should be thrown |
| untested |
| ExportWithInvalidProductSytem | Product System and Calculator | invalid instances of ProductSystem and valid CircularityCalculator | - | this situation is not recreatable | 

- BVA table

| Test | Criteria | Boundary Value | Expected Result |
|------|----------|-----------------|-----------------|
| Test001_test001_ValidExport | File Path and Filename | Valid file path and filename | CSV file should be created successfully with expected data |



### Section conclusion : the group has found that report maker item has been sufficiently tested and thus it has been deemed correctly implemented.


# 5 Pass or fail Criteria

Through the IntelliJ IDE and the JUnit plugin, we can define an expected result, and when running all tests, the comparison is made between the obtained result and the expected result. If they match, the test is identified as "Passed"; otherwise, it is marked as "Failed."

The criteria used to determine passing and failing tests rely on the information provided by the JUnit plugin, which automatically compares the expected result with the obtained result. In case of differences, test failure is notified. This process is illustrated in the following image:


![imagem](https://github.com/Hugo8220337/ESII_2023_2024/assets/148533705/f83f19dc-3459-4158-9686-ada2eb8be57d)


This mechanism, integrated into IntelliJ and facilitated by the JUnit plugin, streamlines the process of defining, running, and assessing automated tests. It provides an effective means of evaluating code quality through automated testing, with immediate feedback on test outcomes, contributing to more agile and reliable software development.


