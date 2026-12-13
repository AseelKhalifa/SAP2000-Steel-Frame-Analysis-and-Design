# SAP2000-Steel-Frame-Analysis-and-Design
Structural analysis, steel member optimization and model validation of a two-bay braced steel frame using SAP2000 and CSA S16-19.
# Steel Frame Structural Analysis & Design – SAP2000

## Project Overview

This project involves the structural modelling, analysis, design and optimization of a two-bay, single-storey steel frame with X-bracing using SAP2000.

The objective was to evaluate structural behaviour under combined gravity and wind loading, optimize hollow structural sections (HSS), and validate the numerical results using engineering principles.

## Structural Specifications

| Parameter | Specification |
|---|---|
| Structure | Two-bay braced steel frame |
| Bay width | 5 m each |
| Storey height | 3 m |
| Vertical point loads | 100 kN per upper joint |
| Distributed wind load | 35 kN/m |
| Load combination | 1.0 Dead + 1.0 Wind |
| Steel design standard | CSA S16-19 |
| Section database | CISC 10 |

## Engineering Analysis

- Two-dimensional structural modelling
- Support reactions and load-path analysis
- Axial force, shear force and bending moment diagrams
- Structural deflection analysis
- Member releases and boundary conditions
- Steel member utilization and capacity checks
- Automated HSS section selection and optimization

## Design Results

The initial steel design identified an overstressed left column with a utilization ratio of 1.018. Following section optimization and reanalysis, this ratio was reduced to 0.789.

The final model successfully passed both SAP2000 verification checks:

- Analysis and design sections matched for all steel members.
- All steel members passed the stress/capacity check.

## Model Validation

The initial analysis results were validated using static equilibrium and structural engineering principles.

- Total horizontal reaction: 105 kN
- Total vertical reaction: 300 kN, within rounding precision
- Verification of moment equilibrium
- Conceptual assessment of shear and bending moment behaviour

## Software and Technical Skills

SAP2000 | Structural Analysis | Steel Design | CSA S16-19 | HSS Optimization | Finite Element Modelling | Engineering Validation | Technical Documentation

## Author

Aseel Khalifa  
Civil Engineering – McMaster University

Academic structural engineering project completed as part of CIVENG 2X03.
