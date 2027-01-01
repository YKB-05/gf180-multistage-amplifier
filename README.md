# GF180MCU Multistage CMOS Amplifier

An analog IC design study implemented in LTspice with 3.3 V GF180MCU MOSFET models. The project compares common-source (CS), source-follower (SF), two-stage CS and CS-CS-SF topologies, including biasing, loading and power consumption.

## Design files

| Schematic | Purpose |
|---|---|
| [Q2.asc](Q2/Q2.asc) | Baseline common-source stage |
| [Q2f_CS.asc](Q2/Q2f_CS.asc) | Common-source alternative |
| [Q2f_2CS_17dB.asc](Q2/Q2f_2CS_17dB.asc) | Two common-source stages, adjusted for gain |
| [Q2f_CS_CS_SF.asc](Q2/Q2f_CS_CS_SF.asc) | Three-stage CS-CS-SF cascade |
| [Q2f_SF.asc](Q2/Q2f_SF.asc) | Source-follower variant |
| [Q2_FVF_sweep.asc](Q2/Q2_FVF_sweep.asc) | Buffer sweep |

## Recorded simulation results

The existing LTspice logs report the following values (not measurements of fabricated silicon).

| Configuration | Result |
|---|---|
| CS | 19.05 dB voltage gain at 10 kHz |
| Two CS stages (initial) | 2.29 dB at 10 kHz |
| Two CS stages (adjusted) | 17.03 dB at 10 kHz |
| Source follower variant | 1.41 dB at 10 kHz |
| CS-CS-SF | 1.487 mW DC supply power |

The cascade operating-point log reports drain currents of 257, 64.2 and 121 microamps for M1, M2 and M3. Its saved schematic contains an operating-point analysis, not a verified final AC response. See [simulation notes](docs/simulation-results.md).

## Reproduce

Open the desired ASC file in LTspice 26.1.1 or a compatible version and run the configured analysis. Keep the Q2 and GF180_LTspice folders adjacent so the relative model includes resolve. The included typical-corner model files are provided under their upstream Apache 2.0 license; see the model [license](GF180_LTspice/LICENSE.txt) and [notice](GF180_LTspice/NOTICE.txt). Model files are external dependencies, not original amplifier work.

This is a simulation-based coursework portfolio, not a fabricated or production-qualified amplifier.
