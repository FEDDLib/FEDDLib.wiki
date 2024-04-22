# Start of FEDDLib wiki - Year 2024

In this wiki we want to summarize briefly ideas which we discuss in regular meetings

## April 2024

### 06.04
Natalie
*  Implementation Switch from Fixed-Point to Newton Method after certain FixedPoint residual is achieved
*  Add to each AssembledFE Element the corresponding FiniteElement e.g. in order to access directly normal instead of again computing it

### 08.04. 
PR for mesh export and some new things in FEDDLib. Will lead to preprocessing for meshes to, for example, guarantee consistent surface normal direction and element orientation. This is useful to avoid errors in applying surface boundary conditions 

### 15.04. 
Pulled Nonlinear Laplace Assembly example problem into Develop branch

### 16.04. 
Pulled Generalized Newtonian Assembly example problem into Develop branch

### 19.04 
Pulled Mesh orientation features #43 into Develop branch - new function to ensure that computation of normals always delivers outward normals

### 25.04 - FEDDLib Meeting
* Formatieren: Nach ECCOMAS
* Skalierbarkeitstest: In example Ordner mit Dateien
* Nach ECCOMAS: Für August bestimmen wann wir eine FEDDLib Woche machen, da Epetra bald deprecated ist!!!
* Normalen Berechnung und Add to each AssembledFE Element the corresponding FiniteElement e.g. in order to access directly normal instead of again computing it
* Nach ECCOMAS: Restart 

## May 2024
