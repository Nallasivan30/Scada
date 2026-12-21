# Diagrams

[Back to README](../README.md)

Diagrams are embedded as Mermaid in each module file. Shared overview diagram:

## Power flow from generation to consumer
```mermaid
flowchart LR
 G[Generating station 11-25 kV] --> GT[Step-up transformer]
 GT --> T[Transmission 220/400/765 kV]
 T --> S1[EHV substation 400/220 kV]
 S1 --> S2[Grid substation 220/132 kV]
 S2 --> S3[Distribution substation 132/33 kV]
 S3 --> S4[33/11 kV substation]
 S4 --> D[Distribution transformer 11 kV / 415 V]
 D --> C[Consumers 415 V / 230 V]
```
Module 2 expands this.
