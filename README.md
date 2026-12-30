<img src="assets/banner.png" width="100%" alt="Huayu Zhang — Analog &amp; Mixed-Signal IC Design">

I’m an M.S. student in Electrical and Computer Engineering at UC San Diego. I designed a 9-bit SAR ADC for a 65 nm tapeout and a dual-loop regulator for a smart ring at VisionX.

<b>Design interests</b> &nbsp; Data converters · Power management ICs · RF front ends · Biomedical circuits

<a href="mailto:huz028@ucsd.edu"><img src="assets/email.svg" height="16" alt=""> huz028@ucsd.edu</a> &nbsp; · &nbsp; <a href="https://www.linkedin.com/in/huayu-zhang-776201383/"><img src="assets/linkedin.svg" height="16" alt=""> LinkedIn ↗</a> &nbsp; · &nbsp; <a href="https://github.com/KKKevinZhang?tab=repositories">All repositories ↗</a>

## Silicon tapeout

<table>
<tr>
<td width="41%" valign="middle"><a href="https://github.com/KKKevinZhang/9-bit-SAR-ADC"><img width="100%" src="assets/sar-adc.webp" alt="Layout of the 9-bit SAR ADC core with CDAC, comparator and SAR controller"></a></td>
<td width="59%" valign="middle">
<sub><strong>TSMC 65 nm · UC SAN DIEGO</strong></sub><br>
<strong><a href="https://github.com/KKKevinZhang/9-bit-SAR-ADC">9-bit differential SAR ADC ↗</a></strong>
<p>I designed the ADC core, routed the top-level chip for all seven ADCs and completed full-chip DRC and LVS checks.</p>
<p>At <b>10 MS/s</b>, the ADC achieved <b>49.93 dB SNDR</b> in post-layout simulation with extracted parasitics and dummy metal fill.</p>
</td>
</tr>
</table>

## Industry experience

<strong>VisionX LLC </strong>· Santa Clara, CA &nbsp; <em>Jun – Aug 2026</em><br>
<b>Analog/Mixed-Signal IC Design Intern</b><br>
Designed a <a href="https://github.com/KKKevinZhang/Internship-VNX-_PMIC_LDO">dual-loop LDO ↗</a> with a keep-alive path that maintains 1.8 V while the main regulator is off. Simulated wake-up transients and load steps from 1 µA to 10 mA.

<strong>Xiaomi Corporation </strong>· Beijing, China &nbsp; <em>Jan – Mar 2024</em><br>
<b>Electronic Design Engineer</b><br>
Designed a power network using synchronous buck converters and LDOs, then optimized the high-voltage PCB layout to reduce power-loop inductance and switching spikes.

## Selected projects

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/KKKevinZhang/Zero-IF-Receiver"><img width="100%" src="assets/receiver.webp" alt="Simulated receiver conversion gain and noise figure"></a><br>
<sub><strong>RFIC · 65 nm CMOS</strong></sub><br>
<strong><a href="https://github.com/KKKevinZhang/Zero-IF-Receiver">2.1–2.7 GHz zero-IF receiver ↗</a></strong>
<p>Integrated the LNA, passive mixer and baseband filter, then verified the signal chain in SpectreRF.</p>
<sub>Simulation · 31.68 dB conversion gain</sub>
</td>
<td width="50%" valign="top">
<a href="https://github.com/KKKevinZhang/ECG-Amplifier-Employing-Driven-Right-Leg-Feedback"><img width="100%" src="assets/ecg.webp" alt="ECG instrumentation amplifier and driven-right-leg feedback path"></a><br>
<sub><strong>BIOMEDICAL IC · 180 nm CMOS</strong></sub><br>
<strong><a href="https://github.com/KKKevinZhang/ECG-Amplifier-Employing-Driven-Right-Leg-Feedback">Low-power ECG amplifier ↗</a></strong>
<p>Used driven-right-leg feedback to reject 60 Hz interference and evaluated mismatch across 100 Monte Carlo runs.</p>
<sub>Typical simulation · 127.4 dB CMRR at 2.74 µW</sub>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/KKKevinZhang/Two-Stage-Folded-Cascode-OTA"><img width="100%" src="assets/ota.webp" alt="Two-stage OTA with a folded-cascode input stage and a common-source output stage"></a><br>
<sub><strong>ANALOG IC · 180 nm CMOS</strong></sub><br>
<strong><a href="https://github.com/KKKevinZhang/Two-Stage-Folded-Cascode-OTA">Two-stage folded-cascode OTA ↗</a></strong>
<p>Sized transistors using g<sub>m</sub>/I<sub>D</sub> lookup tables and compensated the amplifier for a 2 pF load.</p>
<sub>Simulation · 76.9 dB gain · 86.9 MHz UGBW</sub>
</td>
<td width="50%" valign="top">
<a href="https://github.com/KKKevinZhang/Gate-Driver-Circuit-Design-and-PCB-Layout-Optimization-for-SiC-MOSFET"><img width="100%" src="assets/sic.webp" alt="Four-layer SiC double-pulse test board with gate driver and control electronics"></a><br>
<sub><strong>POWER ELECTRONICS · HARDWARE</strong></sub><br>
<strong><a href="https://github.com/KKKevinZhang/Gate-Driver-Circuit-Design-and-PCB-Layout-Optimization-for-SiC-MOSFET">SiC MOSFET gate driver ↗</a></strong>
<p>Built a double-pulse test platform to compare single-loop and multi-loop power routing on a four-layer PCB.</p>
<sub>Bench test · 13.3% lower turn-on energy</sub>
</td>
</tr>
</table>

## Education

<strong>University of California, San Diego</strong> &nbsp; <em>Expected Dec 2026</em><br>
M.S. in Electrical and Computer Engineering · Electronic Circuits and Systems

<strong>Southeast University</strong> &nbsp; <em>Jun 2025</em><br>
B.E. in Electrical Engineering and Automation · Nanjing, China

## Technical skills &amp; tools

- **IC design** · Transistor sizing, frequency compensation, low-noise design, bias circuits
- **Verification** · PVT corners, Monte Carlo analysis, transient noise, FFT and RF simulation
- **Layout** · Device matching, top-level routing, DRC/LVS, parasitic extraction

![Cadence Virtuoso · SpectreRF · Calibre · Innovus · Altium Designer · Ansys Q3D · MATLAB · Python](assets/tools.svg)
