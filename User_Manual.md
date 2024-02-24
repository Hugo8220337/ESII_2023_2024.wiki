## Introduction

Welcome to the Sphere Wizard User Manual! This guide has been designed to assist you in navigating and utilizing the functionalities of our Circularity Index Calculator. Whether you're a new user or seeking to optimize your experience, this manual aims to provide comprehensive guidance for maximizing the use of our software.

### Product Overview

The Sphere Wizard is a robust Circularity Index Calculator tailored to help users analyze and evaluate the sustainability metrics of their supply chains. This innovative tool empowers users to:

    - Import and standardize data from various sources.
    - Perform comprehensive calculations based on selected criteria.
    - Generate detailed reports showcasing specific segments of the supply chain.
    - Filter and analyze data to gain deeper insights into environmental impacts.

Our goal is to simplify the process of assessing circularity within supply chains, offering an intuitive interface coupled with powerful analytical capabilities.




# How-To Guides
Tasks and rules for said tasks
1. Importing Data from CSV Files

  - The Sphere Wizard program allows for the modelling of a supply chain inside the program, which is read and constructed a CSV file that must be filled out within certain rules. 

| Process Name | Process category |   |   |   |   | |   |   |
|------------------|----------------------|---|---|---|---|--------|---|---|
| Input            |                      |   |   | Output   |   |   |   |   |
| flow             | Categoria            | Quantidade | Unit | flow | Categoria | Quantidade | Unit |
| cascalho         | Recurso do solo      | 1.06       | Kg   | Virgin Material | Circularidade | 1.06 | kg |
| agua             | Recurso de agua      | 0.01       | M3   | Energy for Main Materials Production | Circularidade | 0.05 | MJ |
| ... | ... | ... | ...   | ... | ... |  ... |  ... |

this is the structure of the file to be filled out and provided to the program. 

This table enforces a few rules that must be followed or otherwise, the program won't be able to process the information correctly. The rules are the following: 

- The fields for Process Name and Process category must always be provided;
- To each input flow, there must correspond an output flow;
- No flow can have empty columns;
- There are only a certain amount of units that can be used inside the program, they're listed here : 

| Parameter | Supported Units |
|-----------|-----------------|
| Area      |  Square meters (M²), Decimeter squared (DM²), Decameter squared (DAM²), Hectometer squared (HM²), Centimeter squared (CM²), Kilometer squared (KM²), Millimeter squared (MM²)  |
| Distance  | Meters (M), Centimeters (CM), Millimeters (MM), Decimeters (DM), Decameters (DAM), Hectometers (HM), Kilometers (KM) |
| Energy    |  Joules (J), Megajoules (MJ), Kilowatt-hours (KWH) |
| Volume    |  Cubic meters (M³), Cubic decimeters (DM³), Liters (L), Cubic centimeters (CM³) |
| Mass      | Kilograms (KG), Metric tons (T), Grams (G), Milligrams (MG) |

- While the category for Input flows can be any kind of category, the category for output flows must be one of the following :

| Parameter | Supported Categories |
|-----------|-----------------|
| Category |  Virgin Material, Recycled Material, Energy for Main Materials Production, Energy for Secondary Materials Production |


2. Filters

    The Sphere Wizard program offers a few filters to the user. There are currently two options in terms of filters, by process category, in case the user wants to analyze only a certain part of the supply chain, or by process name in case the user wants to analyze only one or various equal processes.


3. Calculator 

    Here are the formulas used for every calculation in the calculator Component for the Sphere Wizard program: 

| Calculation | Formula |
|-----------|-----------------|
| X |  (L / Lavg) * (U/Uavg)  |
| utilityFactor - F(X) |  0.9 / X |
| LinearFlowIndex - LFI  |  (2V - Rr) / (2M + ((Wf - Wc)/ 2)) |
| CircularityIndex - MCIp    |  MCIp = LFI * F(X) |
| CircularityIndexTotal - MCIt  | (Vpet * Mpet + Vld-Pe * Mld-pe + Vpur*Mpur)/(Mpet + MLd-pe + Mpur)|

4. Generate Reports

When a report is created, the user will receive a document similar to the following one : 

![imagem](https://github.com/Hugo8220337/ESII_2023_2024/assets/148533705/9b024acb-b566-4907-b916-3d151dfa0185)


### Support and Contact Information 🚀

Hey there! 👋 Need a hand? We're here for any problems you might face. Reach out through the channels below:

**Support Channels 🤖**
- Drop us an email at 8220256@estg.ipp.pt for whimsical service.
- If all else fails, send a carrier pigeon. Just kidding, we prefer email.

**User Community 🌌**
Join our quirky community of magic adventurers on the [SphereWizard Forums](https://forums.spherewizard.com). It's where magic happens, or at least where we discuss the latest wizardry. (This site isn't actually real)

Remember, our academy is at your disposal—unless it's fixing your microwave. We're wizards, not electricians! 🧙‍♂️✨

**GitLab Fanatics 🚀**
- Connect with us on GitLab: [@WizardTeam22](https://gitlab.estg.ipp.pt/WizardTeam22)
- Explore the magic behind the code with our student numbers: 8220256/8220114/8220337/8220307.

