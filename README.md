# SIMULATION-OF-THIN-FILM-DEPOSITION-ON-A-SILICON-SUBSTRATE-USING-SEMULATOR-3D
EXPERIMENT NO. 3 SIMULATION OF THIN-FILM DEPOSITION ON A SILICON SUBSTRATE USING SEMULATOR 3D

## Aim
To construct and simulate a thin-film deposition process on a silicon substrate using SEMulator 3D and study the effect of deposition thickness on the resulting three-dimensional structure.

## Learning outcomes
•	Create or open a simple wafer-based process model.
•	Add a deposition step to a virtual silicon wafer. 
•	Build and inspect the resulting 3D structure.
•	Compare film thickness settings and record the resulting virtual measurements.

## Software requirements
•	SEMulator 3D installed and licensed on the laboratory computer.
•	A suitable silicon wafer/material library and a basic process/layout template supplied or approved by the instructor.
•	A deposition process primitive supported by the installed software version.
•	Student record sheet for process parameters and screenshots.

## Theory
Thin-film deposition is a key step in MEMS and semiconductor fabrication. A material layer may be deposited on a silicon substrate by processes such as physical vapour deposition (PVD), chemical vapour deposition (CVD), oxidation or other material-growth techniques. Film thickness, conformality and uniformity influence electrical, mechanical and structural behaviour.
SEMulator 3D is a virtual fabrication platform that represents a process flow as a sequence of unit-process steps. Deposition steps can be parameterized by material, thickness and deposition behaviour (for example, conformal or directional behaviour, where supported). The software generates a three-dimensional representation of the wafer after the process sequence is built. This exercise studies geometric process integration; it does not reproduce the full chemistry or equipment physics of a particular drop-casting experiment.

## Suggested simulation task
Model a silicon wafer with a single deposited film. Use the same material and deposition model for all runs, and vary only the nominal film thickness. The instructor should select a material available in the local material library (for example, an oxide or nitride film) and confirm the supported units and deposition options.

<img width="833" height="166" alt="image" src="https://github.com/user-attachments/assets/e2454e56-e326-4171-b47a-bd34b5bd32e3" />

## Simulation workflow
1.	Launch SEMulator 3D and open the instructor-provided project/template, or create a new process model using the available project workflow.

2.	Define or verify the virtual wafer: substrate material = silicon; wafer dimensions and model resolution should follow the instructor's template.

3.	Open the process editor and add a deposition process step after wafer setup. Give the step a descriptive name such as 'Thin Film Deposition'.

4.	Select a film material available in the installed material library. Set the deposition thickness for Run A and retain the other process settings.

5.	Save the process and layout/model files using the laboratory naming convention.

6.	Submit the model for building/execution using the installed SEMulator 3D workflow.

7.	Open the resulting structure in the 3D viewer. Inspect the top surface and a cross-section to verify that the film has been added to the silicon substrate.

8.	Record the measured or specified film thickness using the viewer's measurement/virtual-metrology tools, if available.

9.	Repeat the process for Runs B and C by changing only the nominal deposition thickness. Save each run separately.

10.	Compare the three 3D structures and complete the observation table. Capture screenshots showing the process step and final cross-sections.

## Observation table
<img width="840" height="215" alt="image" src="https://github.com/user-attachments/assets/e54d9665-0f96-4c4f-95ab-9859069c8bd0" />
			
## Analysis
Compare the input and measured thickness values. If the software measurement is not available, report the nominal process setting and mark measured thickness as 'Not available'. Explain how increasing deposited thickness changes the final geometry. Do not claim that the simulated film is experimentally deposited or that the simulation predicts material properties unless those analyses were explicitly performed.

## Output to be attached
•	Screenshot of wafer setup and deposition-step parameters.
•	3D viewer screenshot for each run.
•	Cross-sectional screenshot showing the silicon substrate and deposited film.
•	A short comparison of the three thickness settings.

## Result
A virtual thin-film deposition process was created and executed in SEMulator 3D. The resulting 3D structures were inspected and the effect of changing the nominal deposition thickness was documented.

 
