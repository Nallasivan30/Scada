# Foundations Formula Sheet (Electrical and Electronics)

[Back to Revision Notes](README.md) | [Foundations index](../00_Foundations_Electrical_Electronics/README.md)

Formulas for F2 to F8 are listed now for reference; they are taught in those sub-modules.

## DC and materials (F1)
| Quantity | Formula |
|---|---|
| Ohm's law | V = IR |
| Power | P = VI = I²R = V²/R |
| Resistance | R = ρL/A |
| Series R | R1 + R2 + ... |
| Parallel R | 1/R = 1/R1 + 1/R2 + ... |
| Voltage divider | Vout = Vin R2/(R1+R2) |
| Current divider | I1 = I R2/(R1+R2) |
| Capacitance | C = Q/V = εA/d |
| Capacitor energy | ½CV² |
| Cap series / parallel | 1/C = Σ1/Ci / C = ΣCi |
| Inductor | v = L di/dt; L = μN²A/l |
| Inductor energy | ½LI² |
| RC / RL time constant | τ = RC / τ = L/R |
| Step response | x(t) = xf + (xi − xf)e^(−t/τ) |
| Resonance | f0 = 1/(2π√LC) |
| Thevenin | Isc = Vth/Zth |

## AC (F2, Module 1)
| Quantity | Formula |
|---|---|
| Frequency / period | f = 1/T |
| RMS (sine) | Vpeak/√2 |
| Average (half-wave of sine) | 0.637 Vpeak |
| Reactances | XL = 2πfL; Xc = 1/(2πfC) |
| Impedance (series RLC) | Z = √(R² + (XL − Xc)²) |
| Phase angle | φ = tan⁻¹((XL − Xc)/R) |
| Power factor | cos φ = R/Z = P/S |
| Quality factor (series) | Q = XL/R = (1/R)√(L/C) |
| Single-phase power | P = VI cos φ; Q = VI sin φ; S = VI |
| Three-phase power | S = √3 VL IL; P = S cos φ; Q = S sin φ |
| Star / delta | VL = √3 Vph / IL = √3 Iph |
| Capacitor for pf | Qc = P(tan φ1 − tan φ2) |
| Reactor / capacitor MVAr | Q = V²/X (line voltage, per star phase equivalent) |

## Per-unit
| Item | Formula |
|---|---|
| Base current | Ibase = Sbase/(√3 Vbase) |
| Base impedance | Zbase = Vbase²/Sbase |
| Per-unit | value / base |
| Change of base | Zpu,new = Zpu,old × (Sbase,new/Sbase,old) × (Vbase,old/Vbase,new)² |
| Fault current | Isc(pu) = 1/Zpu; Isc = Isc(pu) × Ibase |
| Fault MVA | √3 V Isc |

## Magnetism and machines (F3)
| Item | Formula |
|---|---|
| Flux density | B = Φ/A |
| EMF (transformer) | E = 4.44 f N Φm |
| Turns ratio | V1/V2 = N1/N2 = I2/I1 |
| Voltage regulation | (V_nl − V_fl)/V_nl × 100% |
| Efficiency | Pout/Pin |
| Synchronous speed | Ns = 120f/P |
| Slip | s = (Ns − N)/Ns |

## Semiconductors and analog (F4, F5)
| Item | Formula |
|---|---|
| Silicon diode forward drop | about 0.6 to 0.7 V (Ge 0.3 V) |
| Half-wave rectifier DC | Vdc = Vm/π |
| Full-wave rectifier DC | Vdc = 2Vm/π |
| Ripple factor | r = Vac,rms/Vdc |
| Filter capacitor (approx) | ΔV = I/(fC) (f = ripple frequency) |
| Zener resistor | Rs = (Vin − Vz)/(Iz + IL) |
| BJT | IC = β IB; IE = IB + IC |
| Switch base resistor | RB = (Vin − 0.7)/IB, IB ≥ IC/β × 2 to 5 |
| Op-amp inverting gain | −Rf/Rin |
| Op-amp non-inverting gain | 1 + Rf/Rin |
| Summing amp | Vout = −Rf(V1/R1 + V2/R2 + ...) |
| Cut-off frequency (RC) | fc = 1/(2πRC) |
| ADC resolution | LSB = Vfs/2ⁿ |
| Nyquist | fs ≥ 2 fmax |
| 4 to 20 mA scaling | Value = Min + (I − 4)/16 × (Max − Min) |
| PT100 | about 100 Ω at 0 °C, about 138.5 Ω at 100 °C |

## Digital and communication (F6)
| Item | Fact |
|---|---|
| Binary to decimal | sum of bit × 2ⁿ |
| De Morgan | (A·B)' = A' + B'; (A+B)' = A'·B' |
| Hex digit | 4 bits |
| IPv4 | 32 bits (four bytes) |
| Subnet /24 | 255.255.255.0, 254 hosts |
| Baud vs bit rate | bit rate = baud × bits per symbol |
| Fibre | multimode (short, 850/1300 nm), single-mode (long, 1310/1550 nm) |

## Instruments and power electronics (F7, F8)
| Item | Formula |
|---|---|
| Battery capacity | Ah = I × t (derate for age, temperature, discharge rate) |
| Battery energy | Wh = V × Ah |
| Buck converter | Vout = D × Vin |
| Boost converter | Vout = Vin/(1 − D) |
| Insulation resistance | R = V/I (megger) |
| Polarisation index | IR(10 min)/IR(1 min) |
