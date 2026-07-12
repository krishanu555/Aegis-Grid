[11:32 am, 12/07/2026] Deepra: Modern power distribution grids are highly complex, interdependent systems operating under constant stress from unpredictable industrial loads, phase imbalances, and renewable energy Injection. When an operational anomaly occurs, its impact is rarely localized. Instead, it triggers catastrophic cascading failures:

[Localized Impedance Spike/Lagging Phase Shift]

[Total Harmonic Distortion (THD)]

[Microscopic Core Thermal Saturation]

[Dielectric Insulation Melting & Substation Explosion]

Traditional SCADA (Supervisory Control and Data Acquisition) infrastructure is fundamentally reactive. It monitors macroscopic variables (such as voltage or total current draw) but remains blind to underlying, microscopic physical degradation-like eddy current heating or core saturation-until a physical breaker trips or a hardware asset catastrophically fails.
[11:33 am, 12/07/2026] Deepra: 2. System Architecture: "Aegis-Grid

Aegis-Grid is an end-to-end cyber-physical platform featuring a high-fidelity digital twin running parallel to a low-voltage hardware emulation loop. It splits its control plane into two functional validation levels:

LEVEL 2: THE CYBER-THIN

Stato-Space Simulation Matrix (V. 1, 2, 6, Temp, Harmonic Loss) |

Shared Real-Tine State

LEVEL 2: THE AUTONOMOUS BRAIN

Closed-Loop Remediation Engine & Access-Controlled Logic

0-SV Safe Telesstry Loop

LOW-POWER HARDNARE EHILATION LAVER ESP32/Arduino Hardware Loop (Potentiameters/LEDs)

Level 1: The Predictive Simulation Twin

The software engine continuously evaluates the mathematical state-space constraints of the entire electrical topology. It reads active line telemetry and models the real-time physical properties of

passive grid assets:

Transformers: Modeling core magnetic saturation, flhar age, and IR coil temperature

distribution.

Inductors & Capacitors: Modeling real-time reactive impedance (XL. Xcl. phase angle shifts (9), and current-voltage wave alignment

The Physics Pipeline: When an anomaly is introduced, the twin computes the secondary and tertiary impacts-such as calculating Total Harmonic Distortion (THD) and localized core heating-befors mechanical destruction occuns
[11:33 am, 12/07/2026] Deepra: Level 2: The Autonomous Remediation Brain

Operating as a closed-loop controller, this engine continuously cross-references twin analytics against safety margins. If it predicts a failure trajectory, it initiates automated mitigation protocols:

Role-Based Access Control (RBAC): The system enforces cryptographic signature verification (simulated via secure auth tokens) before accepting structural changes.

Autonomous Execution: if allowed, the brain triggers instantaneous grid configuration changes: automated load-shedding of low-priority zones, phase-balancing, or switching on localized capacitor banks to correct the system's power factor.

3. Hardware-Software Co-Design (The "Eliminator" Architecture)

To eliminate the extreme hazards associated with high-voltage Alternating Current (AC), this project completely removes high power hardware from the development environment, replacing it with a Safe Low-Voltage Hardware-in-the-Loop (HIL) Simulator.

The Safe Telemetry Loop (OV-5V DC)

The physical infrastructure is represented by a microprocessing unit (ESP32 or Arduino):

Grid Grievance Controls (Inputs): Physical potentiometers knobs) are wired to the microcontroller's Analog-to-Digital Converter (ADC) pins. Turming Knob A scales a software variable representing "Industrial Inductive Load." Tuming Knob introduces "Transmission Line Contamination/Impedance."

The Grid Breakers (Outputs): A matrix of colored LEDs represents physical substation

Green LEDs: Active consumer power grids.

Yellow LEDs: Dynamic Capacitor Banks

Red LEDse: High-Voltage Safety Trip Overload freakers.

Data travels between the physical microcontrotter and the Digital Twin software platform via a low latency serial connection or local MOTT data pipefire.
[11:33 am, 12/07/2026] Deepra: 4. Live Hackathon Demonstration Strategy

To prove technical depth to the evaluation panel, the presentation should execute a strict, visual "Attack, Cascade, and Autonomous Defense" workflow.

Phase 1: Perfect Grid Equilibrium

Show the software dashboard operating cleanly. The system model is entirely highlighted in green the power factor is locked optimally at 0.90, line temperatures are resting at ambient baselines. and the physical green LEDs on your hardware board are illuminated.

Phase 2: Injected Anomaly & Hidden Degradation

Manually rotate the physical hardware knob to dramatically increase the system's inductive load.
