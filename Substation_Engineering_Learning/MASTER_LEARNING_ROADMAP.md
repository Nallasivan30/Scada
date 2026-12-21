# Master Learning Roadmap

[Back to README](README.md)

## Foundations track
Electrical and electronics fundamentals (F1 to F8, 142 hours) support the core modules. See the [Foundations index](00_Foundations_Electrical_Electronics/README.md) and [relevance map](00_Foundations_Electrical_Electronics/00_Relevance_Map.md).

## Learning sequence (and why)
```mermaid
flowchart LR
 A[1 Fundamentals] --> B[2 Power System]
 B --> C[3 Layouts]
 C --> D[4 Primary Equipment]
 D --> E[5 SLD]
 D --> F[6 Transformers]
 E --> G[7 Protection]
 F --> G
 G --> H[8 SCADA]
 G --> I[9 Auxiliary]
 D --> J[10 Earthing]
 E --> K[11 Drawings]
 G --> K
 K --> L[12 Testing and Commissioning]
 L --> M[13 O and M]
 M --> N[15 Practical]
 O[14 Standards] -.read alongside.-> N
```
The order goes from physics, to the grid, to the physical yard, to equipment, to drawings, to protection, to site practice. Modules 9, 10 and 14 can run alongside others.

## Teaching mix
40% theory, 30% diagrams and drawings, 20% worked practical examples, 10% quizzes and revision.

## Competency levels
- **Beginner:** can explain it in plain words.
- **Intermediate:** can calculate, read the drawing, and relate it to the field.
- **Advanced:** can review a design or setting and spot errors.

Total estimated time: **302 hours**.

## Module 1: Electrical Engineering Fundamentals
Folder: [01_Electrical_Fundamentals](01_Electrical_Fundamentals/README.md) | Time: 25 hours

**Topics**
- Voltage, current, resistance, power
- AC and DC systems
- Single-phase and three-phase systems
- Active, reactive and apparent power; power factor
- Frequency and voltage levels
- Transformers and electromagnetic induction basics
- Short-circuit fundamentals
- Earthing and grounding fundamentals

**Learning objectives**
- Apply Ohm's law and power formulas
- Explain why the grid is three-phase AC at 50 Hz
- Calculate P, Q, S, pf and line current
- Explain why faults create huge currents and why earthing matters

**Practical outcome:** Calculate the rated current of a 33/11 kV transformer and explain every step.

| Level | You can |
|---|---|
| Beginner | Define each topic and name the equipment or concept |
| Intermediate | Solve numerical examples and read the related drawings |
| Advanced | Critique a drawing or setting and explain trade-offs |

## Module 2: Introduction to Electrical Power Systems
Folder: [02_Power_System_Basics](02_Power_System_Basics/README.md) | Time: 12 hours

**Topics**
- Generation, transmission, distribution
- Grid architecture (Indian regional/national grid)
- Purpose and functions of a substation
- Types of substations; AIS, GIS, hybrid; indoor/outdoor
- Voltage classification
- Power flow through a substation

**Learning objectives**
- Trace power from a generator to a consumer
- Classify any substation by function, voltage and insulation
- Explain why transmission uses high voltage

**Practical outcome:** Look at any substation and describe its role in the grid.

| Level | You can |
|---|---|
| Beginner | Define each topic and name the equipment or concept |
| Intermediate | Solve numerical examples and read the related drawings |
| Advanced | Critique a drawing or setting and explain trade-offs |

## Module 3: Substation Layout and Physical Arrangement
Folder: [03_Substation_Layouts](03_Substation_Layouts/README.md) | Time: 15 hours

**Topics**
- Overall layout and GA drawings
- Busbar arrangements (single, double, main+transfer, ring, breaker-and-a-half)
- Transformer, line, bus coupler, sectionaliser bays
- Control room, relay room, cable trenches
- Earthing and lightning protection layout
- Clearances and safety distances

**Learning objectives**
- Compare busbar schemes for reliability and cost
- Identify bays in a layout
- Explain minimum clearance concepts

**Practical outcome:** Walk through a GA drawing and name every bay.

| Level | You can |
|---|---|
| Beginner | Define each topic and name the equipment or concept |
| Intermediate | Solve numerical examples and read the related drawings |
| Advanced | Critique a drawing or setting and explain trade-offs |

## Module 4: Substation Primary Equipment
Folder: [04_Primary_Equipment](04_Primary_Equipment/README.md) | Time: 35 hours

**Topics**
- Power, auto, distribution transformers
- Circuit breakers (SF6, vacuum), isolators, earth switches
- CT, PT/VT, CVT
- Busbars, insulators, lightning arresters
- Wave traps, coupling capacitors, reactors, capacitor banks
- Neutral grounding equipment
- Station/auxiliary transformers, batteries, chargers, AC/DC boards

**Learning objectives**
- Explain purpose, principle, ratings and location of each equipment
- Compare breaker types and CT/PT/CVT
- Read an equipment nameplate

**Practical outcome:** Identify all equipment in a bay photo and state each function.

| Level | You can |
|---|---|
| Beginner | Define each topic and name the equipment or concept |
| Intermediate | Solve numerical examples and read the related drawings |
| Advanced | Critique a drawing or setting and explain trade-offs |

## Module 5: Understanding Single Line Diagrams (SLD)
Folder: [05_Single_Line_Diagrams](05_Single_Line_Diagrams/README.md) | Time: 20 hours

**Topics**
- Purpose of SLD and standard symbols
- Equipment naming and tagging
- Voltage levels and bay arrangements
- Transformer, CT, PT, breaker, isolator representation
- Protection and metering on SLD
- Reading 11/33/66/110/132/220/400 kV SLDs end to end

**Learning objectives**
- Read any basic SLD independently
- Trace a power path including switching steps
- Draw a simple SLD

**Practical outcome:** Read a 132/33 kV SLD and explain it to someone else.

| Level | You can |
|---|---|
| Beginner | Define each topic and name the equipment or concept |
| Intermediate | Solve numerical examples and read the related drawings |
| Advanced | Critique a drawing or setting and explain trade-offs |

## Module 6: Transformer Engineering
Folder: [06_Transformer_Engineering](06_Transformer_Engineering/README.md) | Time: 25 hours

**Topics**
- Construction and accessories
- OLTC/DETC
- Buchholz, WTI/OTI, PRD
- Nameplate and vector groups
- Cooling methods
- Protection, testing, commissioning, maintenance

**Learning objectives**
- Explain each accessory and its alarm/trip role
- Decode a vector group
- List routine and commissioning tests

**Practical outcome:** Interpret a full power transformer nameplate.

| Level | You can |
|---|---|
| Beginner | Define each topic and name the equipment or concept |
| Intermediate | Solve numerical examples and read the related drawings |
| Advanced | Critique a drawing or setting and explain trade-offs |

## Module 7: Protection and Relay Engineering
Folder: [07_Protection_and_Relays](07_Protection_and_Relays/README.md) | Time: 40 hours

**Topics**
- Protection fundamentals, zones, primary/backup
- Relay types: electromechanical, static, numerical
- Overcurrent, earth fault, differential, REF
- Distance, busbar, breaker failure
- Over/under voltage, frequency
- Trip/close circuits, interlocking
- Relay coordination and settings
- Relay testing; intro to IEC 61850

**Learning objectives**
- Explain how a fault is detected and cleared
- Choose a protection for each equipment
- Perform a simple overcurrent grading

**Practical outcome:** Explain protection of a transformer bay on a drawing.

| Level | You can |
|---|---|
| Beginner | Define each topic and name the equipment or concept |
| Intermediate | Solve numerical examples and read the related drawings |
| Advanced | Critique a drawing or setting and explain trade-offs |

## Module 8: Control and SCADA Systems
Folder: [08_SCADA_and_Control_Systems](08_SCADA_and_Control_Systems/README.md) | Time: 20 hours

**Topics**
- Local/remote control
- SCADA architecture, RTU, PLC, HMI, BCU
- DI/DO/AI/AO
- Alarms and events
- Protocols (IEC 61850, 60870-5-101/104, Modbus)
- Networks and redundancy

**Learning objectives**
- Draw a basic SCADA architecture
- Explain signal types and protocols
- Describe a remote breaker operation

**Practical outcome:** Trace one breaker status from field to control centre.

| Level | You can |
|---|---|
| Beginner | Define each topic and name the equipment or concept |
| Intermediate | Solve numerical examples and read the related drawings |
| Advanced | Critique a drawing or setting and explain trade-offs |

## Module 9: Control, Protection and Auxiliary Systems
Folder: [09_Auxiliary_Systems](09_Auxiliary_Systems/README.md) | Time: 15 hours

**Topics**
- AC and DC auxiliary supply
- Battery systems and chargers
- Annunciation, metering, synchronising
- Interlocking schemes
- Fire protection, HVAC, lighting
- Cabling and control wiring

**Learning objectives**
- Explain why DC supply is critical
- Describe battery sizing basics
- Explain interlock types

**Practical outcome:** Explain what happens to protection if the DC fails.

| Level | You can |
|---|---|
| Beginner | Define each topic and name the equipment or concept |
| Intermediate | Solve numerical examples and read the related drawings |
| Advanced | Critique a drawing or setting and explain trade-offs |

## Module 10: Earthing and Lightning Protection
Folder: [10_Earthing_and_Lightning_Protection](10_Earthing_and_Lightning_Protection/README.md) | Time: 15 hours

**Topics**
- Earth mat, equipment and neutral earthing
- Step and touch potential
- Soil resistivity, earth resistance
- Lightning protection (shield wires, masts, arresters)
- Drawings, calculations and standards

**Learning objectives**
- Explain step/touch voltage
- Understand earthing drawings
- Explain lightning protection zones

**Practical outcome:** Read an earthing layout and identify risers and pits.

| Level | You can |
|---|---|
| Beginner | Define each topic and name the equipment or concept |
| Intermediate | Solve numerical examples and read the related drawings |
| Advanced | Critique a drawing or setting and explain trade-offs |

## Module 11: Substation Engineering Drawings and Documents
Folder: [11_Engineering_Drawings](11_Engineering_Drawings/README.md) | Time: 20 hours

**Topics**
- SLD, GA, layouts
- AC/DC and protection schematics
- Wiring, interconnection, terminal plans
- Cable schedules and routing
- BOQ, datasheets, specifications
- Setting documents, test reports, commissioning documents

**Learning objectives**
- Read a schematic and follow a trip path
- Use a cable schedule
- Know when each document is used in a project

**Practical outcome:** Trace a CT circuit from CT terminal to relay terminal.

| Level | You can |
|---|---|
| Beginner | Define each topic and name the equipment or concept |
| Intermediate | Solve numerical examples and read the related drawings |
| Advanced | Critique a drawing or setting and explain trade-offs |

## Module 12: Testing and Commissioning
Folder: [12_Testing_and_Commissioning](12_Testing_and_Commissioning/README.md) | Time: 25 hours

**Topics**
- Pre-commissioning checks
- Insulation and contact resistance
- Transformer, breaker, CT/PT tests
- Relay secondary and primary injection
- Functional, interlock, trip circuit checks
- SCADA point-to-point and end-to-end
- Documentation

**Learning objectives**
- Explain purpose of each test
- Read a test report
- Know the safety boundary of each activity

**Practical outcome:** Prepare a pre-commissioning checklist for a bay.

| Level | You can |
|---|---|
| Beginner | Define each topic and name the equipment or concept |
| Intermediate | Solve numerical examples and read the related drawings |
| Advanced | Critique a drawing or setting and explain trade-offs |

## Module 13: Substation Operation and Maintenance
Folder: [13_Operation_and_Maintenance](13_Operation_and_Maintenance/README.md) | Time: 15 hours

**Topics**
- Normal operating conditions and switching
- Monitoring and alarms
- Preventive, predictive, breakdown maintenance
- Common failures
- Permit-to-work, LOTO, safety

**Learning objectives**
- Describe a safe switching sequence
- Interpret common alarms
- Explain PTW and LOTO

**Practical outcome:** Write a switching sequence to take a bay out of service.

| Level | You can |
|---|---|
| Beginner | Define each topic and name the equipment or concept |
| Intermediate | Solve numerical examples and read the related drawings |
| Advanced | Critique a drawing or setting and explain trade-offs |

## Module 14: Standards, Codes and Technical References
Folder: [14_Standards_and_Regulations](14_Standards_and_Regulations/README.md) | Time: 8 hours

**Topics**
- IEC, IEEE, IS standards
- CEA regulations
- IEC 61850, 60076, 62271, 60255, 60529
- Mandatory versus good practice

**Learning objectives**
- Know which standard governs which equipment
- Distinguish regulation from practice

**Practical outcome:** Given an equipment, name the governing standards.

| Level | You can |
|---|---|
| Beginner | Define each topic and name the equipment or concept |
| Intermediate | Solve numerical examples and read the related drawings |
| Advanced | Critique a drawing or setting and explain trade-offs |

## Module 15: Practical Substation Engineering Knowledge
Folder: [15_Practical_Engineering](15_Practical_Engineering/README.md) | Time: 12 hours

**Topics**
- Identifying equipment and bays in the field
- Nameplates and CT/PT ratios
- Relay panels, alarms, wiring tracing
- Correlating SLD with the field
- Communicating with seniors
- Common fresher mistakes

**Learning objectives**
- Do a site-walk mentally using an SLD
- Report an issue clearly
- Avoid common errors

**Practical outcome:** Complete a mock site walk-down report.

| Level | You can |
|---|---|
| Beginner | Define each topic and name the equipment or concept |
| Intermediate | Solve numerical examples and read the related drawings |
| Advanced | Critique a drawing or setting and explain trade-offs |

