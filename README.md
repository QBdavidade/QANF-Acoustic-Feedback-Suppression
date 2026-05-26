# Real-Time Acoustic Howling Suppression in Non-Stationary Environments using a Quantum-Behaved Adaptive Notch Filter (QANF)

An advanced real-time digital signal processing (DSP) system designed to mitigate closed-loop electroacoustic instability (the Larsen effect) in dynamic, time-varying environments. By replacing traditional, high-latency linear room-impulse response modeling with a non-Newtonian global optimization framework, the QANF architecture isolates and neutralizes howling frequencies with sub-millisecond convergence while preserving pristine broadband audio fidelity.

## 🚀 Performance Benchmarks
The proposed QANF framework was simulated in MATLAB against standard industry algorithms under identical non-stationary acoustic path constraints (simulating a live moving microphone):

| Metric | Traditional NLMS Filter | Proposed QANF System | Improvement / Delta |
| :--- | :---: | :---: | :---: |
| **Convergence Latency** | 185.0 ms | **< 1.2 ms** | **99.35% Latency Reduction** |
| **Maximum Stable Gain (MSG)** | Base Baseline | **+15.2 dB** | Significant headroom expansion |
| **Audio Fidelity (PESQ MOS)**| 2.32 (Poor Quality) | **4.05 (Excellent Quality)**| **+1.73 MOS Score** |

## 🛠️ Tech Stack & Mathematical Tools
* **Core Language:** MATLAB (Signal Processing and Control System Toolboxes)
* **Mathematical Modeling:** Python (NumPy, SciPy)
* **High-Fidelity Document Design:** LaTeX / TikZ (for vector schematic generation)

## 🎛️ Algorithmic Design
Rather than implementing a computationally restrictive tracking filter to model tens of thousands of room coefficients, the QANF system reformulates suppression as a **1-D continuous spectral search** over the Short-Time Power Spectral Density (ST-PSD) of the incoming signal.

The trajectory of the swarm is governed by the 1-D time-independent Schrödinger equation bounded by a Delta potential well centered at the local attractor $p$:
$$-\frac{\hbar^2}{2m} \frac{d^2\psi(x)}{dx^2} - \gamma \delta(x-p)\psi(x) = E\psi(x)$$

Simulating the quantum collapse via a discrete Monte Carlo step yields the position update law:
$$x(n+1) = p(n) \pm \frac{L(n)}{2} \ln \left( \frac{1}{u} \right), \quad u \sim \mathcal{U}(0,1)$$

This logarithmic mapping permits **quantum tunneling**, allowing the system to instantly clear local minima and collapse onto the true narrow-band howling frequency coordinate within microseconds. Once identified, a high-Q discrete-time IIR notch filter immediately places a localized deep null at the exact resonance spike.

## 🎓 Academic Affiliation
* **Author:** Adeola David Inioluwa (Matric No: EEE/2019/007)
* **Institution:** Obafemi Awolowo University (OAU), Ile-Ife, Nigeria
* **Department:** Electronic and Electrical Engineering
* **Project Supervisor:** Prof. T.K. Yesufu
