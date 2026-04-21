# optical-fiber-dsp
#  Optical Fiber Impairment and DSP Compensation System

##  Overview

This project simulates **optical fiber transmission impairments** and demonstrates how **Digital Signal Processing (DSP)** techniques can compensate for signal degradation.

It models real-world fiber effects like dispersion and applies an **LMS adaptive equalizer** to recover the original signal.

---

##  Objectives

* Simulate signal distortion in optical fiber
* Model dispersion using convolution
* Add channel noise
* Implement LMS equalization
* Compare system performance before and after compensation

---

##  Theory

###  Optical Fiber Impairments

In real systems, signals degrade due to:

* Chromatic dispersion
* Attenuation
* Noise

---

###  Dispersion Model

Dispersion spreads the signal over time and is modeled using convolution:

Output = Input * Channel Response

---

###  LMS Equalizer

The **Least Mean Squares (LMS)** algorithm adapts filter weights to minimize error:

* Learns channel distortion
* Recovers original signal

---

###  Bit Error Rate (BER)

BER measures system reliability:

BER = Incorrect Bits / Total Bits

---

##  System Flow

```text
Signal → Fiber Dispersion → Noise → LMS Equalizer → BER Analysis
```

---

##  Implementation

###  Signal Generation

Random signal used as transmitted data

###  Fiber Channel

Simple FIR filter models dispersion

###  Noise

AWGN added based on SNR

###  Equalizer

LMS adaptive filter applied

---

##  Results

###  Before Equalization

* Signal highly distorted
* High BER

###  After Equalization

* Signal recovered
* BER reduced

---

##  Observations

* Dispersion causes signal spreading
* Noise increases distortion
* LMS equalizer effectively reduces errors

---

##  How to Run

```bash
python optical_fiber_dsp_system.py
```

---

##  Tech Stack

* Python
* NumPy
* Matplotlib

---

##  Applications

* Optical fiber communication systems
* Signal processing in telecom
* High-speed data transmission

---

## Future Improvements

* Add realistic fiber parameters
* Implement advanced equalizers
* Extend to QAM signals
* Integrate with optical system simulation

---

##  Conclusion

This project demonstrates how signal degradation in optical fiber can be mitigated using DSP techniques, which is critical in modern high-speed communication systems.

---
