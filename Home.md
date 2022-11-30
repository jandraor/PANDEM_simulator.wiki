Welcome to the PANDEM simulator wiki!


- **Last working commit:** Nov 9, 2022: b166b371908ec69d2b8ab87f38f24c73c16af1a7

- Arrayed variables should be added one by one to the exports table. They should not be added them using the * operator.

- Stella simulator does not export flows to text files. For a given flow variable,  a workaround consists of creating an auxiliary variable whose equation is equal to such flow, and then exporting the auxiliary instead of the flow.