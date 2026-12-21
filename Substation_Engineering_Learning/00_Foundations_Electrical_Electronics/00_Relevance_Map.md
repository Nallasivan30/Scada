# Relevance Map: What You Need for Substations and SCADA

[Foundations index](README.md)

Priority: **Must** = needed daily or in interviews. **Should** = needed to understand relays, SCADA, chargers. **Aware** = understand the idea, details later.

## Electrical
| Topic | Priority | Where it appears in a substation |
|---|---|---|
| Ohm's law, KCL, KVL | Must | Trip circuits, CT burden, DC distribution, battery sizing |
| Resistors | Must | NGR, trip circuit supervision resistors, CT secondary burden, discharge resistors |
| Capacitors | Must | Capacitor banks, CVT divider, coupling capacitors, bushing grading, power supply filtering |
| Inductors and reactance | Must | Shunt reactors, series reactors, wave traps, transformer impedance, relay coils |
| Insulators and dielectrics | Must | Post, disc and bushing insulators, transformer oil, SF6, cable insulation |
| Conductors, resistivity | Must | ACSR, busbars, cables, earth conductors |
| Phasors, impedance, resonance | Must | Relay principles, distance protection, wave trap tuning, fault calculations |
| Power, power factor, 3-phase | Must | Loading, capacitor sizing, metering (covered also in Module 1) |
| Per-unit system | Must | Fault studies, relay settings |
| Harmonics | Should | Transformer inrush, relay filtering, rectifier loads |
| Magnetic circuits, saturation | Must | CT saturation, transformer inrush, differential protection |
| Motors and generators basics | Should | OLTC motor drive, cooling fan motors, breaker spring-charging motor, generator protection |

## Electronics
| Topic | Priority | Where it appears |
|---|---|---|
| Diode and rectifier | Must | Battery charger, DC supply, freewheel diodes across relay coils, polarity protection |
| Zener, LED, optocoupler | Should | Voltage reference, indications, isolation of digital inputs |
| Transistor as a switch | Should | Relay outputs, digital output drivers |
| Transistor amplifier, op-amp | Should | Signal conditioning in transducers and relays |
| Comparators, filters | Should | Threshold detection, anti-aliasing, harmonic filtering in relays |
| ADC, DAC, sampling | Must | Numerical relay analog input, merging units, transducers to RTU |
| Thyristor, IGBT, MOSFET | Aware | Chargers, SMPS, HVDC, STATCOM, static switches |
| Rectifiers and SMPS | Should | Chargers, panel power supplies, relay power supplies |
| UPS, inverter | Should | SCADA servers, communication equipment |
| Logic gates, flip-flops | Must | Interlocks, relay logic, PLC logic, binary signals |
| Binary, hex, data formats | Should | IEC 104 and Modbus register data, GOOSE messages |
| Microprocessor, memory | Should | Architecture of numerical relays, BCU, RTU |
| Serial and Ethernet comms, OSI, TCP/IP | Must | RS-485 Modbus, IEC 104 over TCP/IP, IEC 61850 over Ethernet, fibre, redundancy rings |
| Time sync (GPS, IRIG-B, SNTP, PTP) | Should | Event time stamping, sequence-of-events analysis, disturbance records |
| Transducers (4 to 20 mA, PT100) | Must | MW, MVAr, tap position, oil temperature signals to SCADA |
| Instruments (multimeter, megger, oscilloscope, injection set) | Must | Testing and commissioning |

## Depth guide by role
| If you will mostly work on | Go deepest on |
|---|---|
| SCADA and automation | F6, F5 (signals), F8, then Module 8 |
| Protection and relays | F2, F3, F5 (ADC, filters), Module 7 |
| Design and layout | F1, F2, F3, Modules 3 to 5, 10, 11 |
| Testing and commissioning | F8, F1, F2, Modules 6, 7, 12 |

## Fast-track if short of time
Prioritise: F1, F2, F3, F6 (comms), then core Modules 2 to 8. Return to F4, F5, F7 afterwards.
