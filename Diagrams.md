<details>
<summary>High Level Diagram</summary>


![HighLevelDiagram svg drawio](https://github.com/Hugo8220337/ESII_2023_2024/assets/148533705/864816fe-edb1-48e7-aa3c-0ebffec3d5dc)


**Description:** This diagram is meant to broadly illustrate how our program is structured. That being said, the team has outlined the components as such:

**Importer**: This component is responsible for reading and parsing the data to be used in the program.

**Modeling**: This component stores the information taken from the input file, processing it by applying any necessary filters as to which information is to be taken into account.

**ModeledSupplyChain**: This component defines the concrete structure for the information, it is the main body of data that is then used to extract and infer all of the information needed for the remaining functionalities. The standardization of data and units of measure is also carried out within this component.

**Calculator**: This is the component responsible for the calculations necessary to retrieve the circularity index, along with any remaining information that needs to be calculated for the final reports.

**Exporter**: This component pertains to the export functionality, responsible for persisting data into a file, including all relevant information.

</details>

<details>
<summary>Starting Class Diagram</summary>

 The starting class diagram is only supposed to be something we can pick up and further develop as each sprint goes.

![classDiagramsvg drawio](https://github.com/Hugo8220337/ESII_2023_2024/assets/148533705/81fef82b-56d2-4af1-ae1c-7c5ad694a07b)


</details>

