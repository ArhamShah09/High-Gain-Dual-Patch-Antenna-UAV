# High-Gain Dual-Patch Antenna for UAV Links at 2.4 GHz

A CST Studio Suite antenna-design project that develops a higher-gain dual-patch antenna for 2.4 GHz UAV telemetry and control links. The work progresses from a single inset-fed microstrip patch baseline (DA1) to a dual-patch configuration (DA2), with the final comparison and results presented in DA3.

**Course:** Antenna and Microwave Engineering (BECE305L)  
**Semester:** 5  
**Simulation software:** CST Studio Suite 2026  
**Final design substrate:** Rogers RO4003C  
**Operating frequency:** 2.4 GHz

## Project Objective

UAV telemetry and control links require compact antennas with sufficient gain and reliable impedance matching. The initial single-patch design provided a 2.4 GHz baseline. The project then introduced a second patch to form a dual-patch antenna configuration, with the objective of increasing gain while keeping the resonance close to 2.4 GHz.

## Project Progression

### DA1 – Single inset-fed microstrip patch

The initial design used an inset-fed rectangular microstrip patch. The DA1 report documents the analytical design process, CST model construction, parameter sweeps, and electromagnetic performance analysis.

DA1 design parameters documented in the report:

| Parameter | Value |
|---|---:|
| Target frequency | 2.40 GHz |
| Substrate | FR-4 |
| Relative permittivity | 4.3 |
| Substrate thickness | 1.6 mm |
| Substrate dimensions | 50 × 60 × 1.6 mm³ |
| Optimized patch length | 29.15 mm |
| Inset depth | 8.50 mm |
| Inset gap | 1.00 mm |

The DA1 report records a resonance at 2.398 GHz, S11 of −23.78 dB, 78.1 MHz −10 dB bandwidth, VSWR 1.123, peak directivity 6.17 dBi, and peak realized gain 2.36 dBi. These are the values written in the individual DA1 report.

### DA2 – Dual-patch configuration

The project was extended by adding a second patch to form a dual-patch antenna. The final supplied CST project file is included under `CST-Design/`.

The DA3 poster documents the dual-patch configuration using Rogers RO4003C with relative permittivity 3.55, loss tangent 0.0027, and substrate thickness 1.524 mm.

### DA3 – Final comparison

The final DA3 poster reports the following DA1-to-DA2 comparison:

| Metric | DA1 | DA2 |
|---|---:|---:|
| Peak gain | 2.36 dBi | 8.89 dBi |
| Realized gain | −0.17 dBi | 8.72 dBi |
| Efficiency | 42.5% | 78.3% |
| Resonance | 2.398 GHz | 2.388 GHz |
| Bandwidth | 78.1 MHz | 38.5 MHz |
| S11 depth | −22.5 dB | −35.6 dB |

The poster attributes the higher gain to the dual-patch arrangement, which narrows the radiation beam and increases directivity. The trade-off is a reduction in bandwidth from 78.1 MHz to 38.5 MHz.

**Important data-consistency note:** The DA1 individual report states a peak realized gain of 2.36 dBi and S11 of −23.78 dB, whereas the DA3 comparison poster lists DA1 realized gain as −0.17 dBi and S11 depth as −22.5 dB. The final poster's DA1 and DA2 comparison values are reproduced as printed, while the DA1 report values are separately identified above. These differences should be checked against the original CST exports before using the numbers in a formal technical publication.

## Final Design Specifications from DA3 Poster

| Parameter | Value |
|---|---|
| Operating frequency | 2.4 GHz |
| Substrate | Rogers RO4003C |
| Relative permittivity | 3.55 |
| Loss tangent | 0.0027 |
| Thickness | 1.524 mm |
| Solver | CST Time Domain |

## Repository Structure

```text
High-Gain-Dual-Patch-Antenna-UAV/
├── CST-Design/
│   └── Final_Dual_Patch_Antenna.cst
├── Documentation/
│   ├── DA1_Single_Patch_Design_Report.docx
│   └── DA1_Review_Report.pdf
├── Results/
│   ├── DA1-Single-Patch/
│   │   └── (single-patch CST plots and field results)
│   └── DA2-Dual-Patch/
│       └── (dual-patch CST screenshots and result evidence)
├── Presentation/
│   ├── Final_Project_Poster_DA3.pdf
│   └── Project_Poster.pdf
├── Literature-Review/
│   └── (research papers supplied during project reviews)
└── README.md
```

## Reproducibility

The supplied native CST project file is included. To inspect or continue the design, open `CST-Design/Final_Dual_Patch_Antenna.cst` in a compatible CST Studio Suite installation.

The archive did not contain a separate parameterized source script, exported raw S-parameter data, or a complete set of final simulation exports. Some screenshots and reported values are therefore retained as project evidence rather than presented as independently reproduced measurements.

The original DA3 hardware/demo video was not included in this repository package because it is approximately 101 MB. Keep the original uploaded archive as the source copy of that video.

## Team

- A. Ayush (24BEC1299)
- Shah Arham Hardik (24BEC1188)
- Rishi Srivastava (24BEC1257)

**Faculty:** Prasad Jones Christy Dass S

## Scope

This repository preserves the supplied CST design file, DA1 report, DA1 and DA2 simulation evidence, final DA3 poster, and supporting literature. No missing design files or measurement results have been fabricated.
