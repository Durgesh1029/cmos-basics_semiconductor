# CMOS Power Dissipation & Low-Power VLSI Design

A visual reference for understanding power dissipation in CMOS circuits, transistor-level leakage mechanisms, and low-power design techniques used in digital VLSI. This repository is intended for students, semiconductor enthusiasts, and VLSI interview preparation.

## CMOS Power Dissipation Infographic

![CMOS Power Dissipation and Low-Power Design Techniques](./CMOS_Power_Dissipation_Verified(1).png)

The infographic brings together the fundamental power equations, CMOS inverter operation, switching waveforms, MOSFET leakage mechanisms, and practical power optimization techniques.

## 1. Power Dissipation in CMOS

The total power consumed by a CMOS circuit consists of dynamic and static power:

$$P_{total}=P_{dynamic}+P_{static}$$

$$P_{dynamic}=P_{switch}+P_{glitch}+P_{sc}$$

### Dynamic Power

| Mechanism | Description |
| --- | --- |
| Capacitive switching | Charging and discharging load and parasitic capacitances. |
| Short-circuit power | Temporary direct current path from VDD to GND when both NMOS and PMOS conduct during an input transition. |
| Glitch power | Unnecessary switching caused by unequal signal arrival times and logic hazards. |

The capacitive switching power of a node is given by:

$$P_{switch}=\alpha C_L V_{DD}^{2} f$$

- $\alpha$: average number of functional 0-to-1 transitions per clock cycle
- $C_L$: effective load capacitance
- $V_{DD}$: supply voltage
- $f$: clock frequency

If the activity factor already accounts for glitch transitions, glitch power must not be counted separately.

The average short-circuit power is:

$$P_{sc}=V_{DD}\overline{I_{sc}}$$

### Static (Leakage) Power

$$P_{static}\approx V_{DD}I_{leak}$$

Leakage exists even when a powered circuit is not switching, and also contributes to power consumption during active operation.

| Leakage mechanism | Physical origin |
| --- | --- |
| Subthreshold leakage | Weak-inversion conduction between drain and source below threshold voltage. |
| Gate oxide tunneling | Quantum tunneling of carriers through the gate dielectric. |
| Reverse-biased junction leakage | Minority-carrier generation and diffusion, and band-to-band tunneling at sufficiently high fields. |
| Gate-induced drain leakage (GIDL) | Strong electric field near the drain-side gate edge, often causing band-to-band tunneling. |
| Punchthrough | Reduced source-to-channel barrier due to drain influence in short-channel devices. |

**Related reliability mechanism:** Hot-carrier injection (HCI) can create interface traps or inject energetic carriers into the gate dielectric. It can degrade transistor characteristics over time, but is not a principal standby leakage mechanism.

## 2. Low-Power VLSI Design Techniques

| Technique | Purpose |
| --- | --- |
| Clock gating | Reduce unnecessary clock and sequential switching activity using integrated clock gating (ICG) cells. |
| Operand isolation | Prevent unnecessary transitions in inactive combinational datapaths. |
| Power gating | Reduce standby leakage using sleep transistors, with isolation and retention where required. |
| Voltage and frequency scaling (DVFS) | Reduce supply voltage and operating frequency while meeting performance requirements. |
| Multiple voltage domains | Use different supply voltages for different blocks, with level shifters where required. |
| Multi-threshold voltage (Multi-Vth) | Use high-Vth cells where timing permits and low-Vth cells on performance-critical paths. |
| High-k metal gate (HKMG) | Reduce direct gate tunneling for a given equivalent oxide thickness. |
| Halo/pocket implants | Suppress short-channel effects in planar MOSFETs, including DIBL and punchthrough. |
| Lightly doped drain (LDD) | Reduce peak drain electric field and hot-carrier stress. |
| Gate sizing and floorplanning | Reduce unnecessary cell and interconnect capacitance while meeting timing constraints. |
| Path balancing | Minimize glitches caused by unequal propagation delays. |

## 3. Key Takeaways

- Dynamic power has a quadratic dependence on supply voltage and a linear dependence on switching activity, capacitance, and frequency, assuming other parameters remain constant.
- Clock gating primarily targets dynamic power, whereas power gating primarily targets standby leakage.
- High-Vth cells generally reduce subthreshold leakage at the cost of increased delay.
- Dynamic power often dominates active switching, while leakage becomes particularly important in standby. The relative contribution depends on technology, temperature, voltage, and workload.
- Low-power VLSI design requires balancing power, performance, and area (PPA).

## Repository Contents

```text
.
├── README.md
├── CMOS_Power_Dissipation_Verified.png   # High-resolution infographic
└── CMOS_Power_Dissipation_Verified.svg   # Editable vector infographic
```

## Reference

- *Low Power VLSI* study notes — CMOS power dissipation (pp. 2–18) and power reduction techniques (pp. 19–38).

The diagrams are conceptual illustrations and are not drawn to physical scale. The material is intended for educational use.

---

## Author

**Durgesh Dongre**  
M.Tech, Electrical Engineering (SPCOM)  
Indian Institute of Technology Kanpur (IIT Kanpur), India  

**Technical interests:** VLSI Design | Digital IC Design | RTL Design | Physical Design | Static Timing Analysis | Low-Power VLSI | Semiconductor Technology
