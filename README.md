# CMOS Technology Scaling Impact on 6T SRAM Hold Stability

## Overview
This repository contains a comparative hold stability analysis of a conventional 6-Transistor (6T) SRAM cell implemented across 180nm, 90nm, and 45nm CMOS technology nodes. The project investigates the impact of intrinsic CMOS scaling on static noise margin (SNM) while maintaining a constant cell topology. 

Hold-mode stability was evaluated using the butterfly curve method derived from DC voltage transfer characteristics of the cross-coupled inverters using the Cadence Virtuoso design environment.

---

## 1. 180nm CMOS Implementation
At the 180nm node, the SRAM cell operates with a 1.8V supply voltage. The butterfly curve shows wide, symmetric lobes, indicating a high Static Noise Margin (SNM) and robust bistable operation. The large separation between stable operating points provides strong immunity to DC noise perturbations.

<table align="center">
  <tr>
    <th align="center">Schematic</th>
    <th align="center">Hold Stability (SNM)</th>
  </tr>
  <tr>
    <td align="center"><img src="6t_180.jpeg" width="450"></td>
    <td align="center"><img src="6t_180_SNM.jpeg" width="450"></td>
  </tr>
</table>

---

## 2. 90nm CMOS Implementation
At the 90nm node, the supply voltage is scaled down to 1.2V. The butterfly lobes experience a visible shrinkage compared to the 180nm node. As the supply voltage decreases, the inverter gain approaches the switching region, resulting in moderate noise margins.

<table align="center">
  <tr>
    <th align="center">Schematic</th>
    <th align="center">Hold Stability (SNM)</th>
  </tr>
  <tr>
    <td align="center"><img src="6t_90.jpeg" width="450"></td>
    <td align="center"><img src="6t_90_SNM.jpeg" width="450"></td>
  </tr>
</table>

---

## 3. 45nm CMOS Implementation
At the deeply scaled 45nm node, the supply voltage is further reduced to 1.0V. The butterfly curve reveals extreme compression of the lobes. While bistable operation is preserved, the diminished SNM demonstrates how reduced voltage headroom and enhanced short-channel effects impose substantial limits on hold robustness and reliable data retention.

<table align="center">
  <tr>
    <th align="center">Schematic</th>
    <th align="center">Hold Stability (SNM)</th>
  </tr>
  <tr>
    <td align="center"><img src="6t_45.jpeg" width="450"></td>
    <td align="center"><img src="6t_45_SNM.jpeg" width="450"></td>
  </tr>
</table>

---
## Conclusion
The analysis visually confirms that as supply voltage scales down from 1.8V to 1.0V, the butterfly lobe width and corresponding SNM decrease monotonically. This highlights voltage scaling as the dominant factor dictating hold stability degradation in deeply scaled technologies.inant factor dictating hold stability degradation in deeply scaled technologies.
