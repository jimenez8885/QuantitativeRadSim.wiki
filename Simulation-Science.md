# Science and Theory

This page explains the scientific principles behind the **Quantitative Simulation of Radiotracer Dynamics and Dosimetric Effects in Tumor Microenvironments** (QuantRadSim).  
It covers the biology, physics, and mathematics used in the simulation.

---

## 1. Nuclear Medicine Basics

Nuclear medicine uses small amounts of radioactive materials (radiotracers) to:
- Diagnose disease (e.g., PET scans)
- Treat disease (e.g., targeted radionuclide therapy)

How it works:
1. A radiotracer is injected into the bloodstream.
2. It travels to a target tissue — often tumors absorb more tracer due to faster metabolism.
3. The tracer emits radiation as it decays.
4. Special detectors (PET or gamma cameras) measure this radiation and produce an image.

---

## 2. Tracer Kinetics in Tissue

The simulator models tracer movement with first-order kinetic equations:

**Uptake rate (k_in)**  
How quickly a tissue absorbs tracer from the bloodstream.

**Washout rate (k_out)**  
How quickly the tracer leaves the tissue.

**Radioactive decay**  
Radioactive atoms lose energy over time at a fixed rate, described by half-life (T½):
\[
A(t) = A_0 \times e^{-\lambda t}, \quad \lambda = \frac{\ln 2}{T_{1/2}}
\]
Where:
- \( A(t) \) = activity at time \( t \)
- \( A_0 \) = initial activity
- \( \lambda \) = decay constant
- \( T_{1/2} \) = half-life

---

## 3. Tumor vs. Healthy Tissue

In our simulation:
- Tumor tissue absorbs tracer faster (higher k_in).
- Healthy tissue absorbs tracer slower (lower k_in).
- The model also tracks damage:
  - High doses = faster tumor destruction but more healthy tissue damage.
  - Low doses = slower tumor destruction but minimal healthy tissue damage.

This trade-off reflects real-world treatment planning.

---

## 4. Dosimetry (Radiation Dose)

Radiation dose is measured in Grays (Gy) or Sieverts (Sv).  
Our simulation uses a simplified dose model:
\[
D \propto \text{Injected Dose} \times \text{Retention Time}
\]
Where retention time is how long the tracer stays in the tissue.

High dose → more energy deposited → more cell destruction, but higher risk to healthy tissue.  
Low dose → slower tumor destruction but reduced risk to healthy tissue.

---

## 5. Heatmap Visualization

The simulation uses a color-coded heatmap to represent tracer concentration and radiation dose over time:
- **Red/Yellow** = high tracer concentration / high dose.
- **Blue/Green** = low tracer concentration / low dose.

This allows users to visually understand the relationship between dose, tracer distribution, and treatment outcomes. More options will be released at a later date. 
