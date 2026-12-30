# Phase-Modulation
# EXP NO: 5 PHASE MODULATION using SCILAB

**AIM:**

To write a program for Phase Modulation using SCILAB and to observe and measure the frequency deviation and the modulation index of PM.

**APPARATUS REQUIRED:**

•	Computer with i3 Processor

•	SCI LAB software

**THEORY:**

Phase modulation is a type of modulation in which the phase of the high-frequency (carrier) signal is varied in accordance with the instantaneous value of the modulating signal.

***PHASE DEVIATION Δφ AND MODULATION INDEX mp:***

The phase deviation Δφ represents the maximum shift in the phase of the modulated signal with respect to the phase of the carrier.

We define the modulation index \(m_p\) as the maximum phase deviation.

$$ m_p = \Delta \phi $$

***PHASE MODULATION GENERATION:***

The circuits used to generate phase modulation must vary the phase of a high-frequency signal (carrier) as a function of the amplitude of a low-frequency signal (modulating signal). In practice, phase modulation is generated using a phase modulator circuit.

**ALGORITHM:**

***1. Define Parameters:***

Fs: Sampling frequency.

T: Duration of the signal.

Fc: Carrier frequency.

Fm: Frequency of the modulating signal.

Beta: Modulation index, which controls the extent of phase deviation.

***2. Generate Signals:***

Modulating signal: Sinusoidal signal used for modulation.

Carrier signal: The high-frequency carrier signal.

Modulated signal: PM modulated signal calculated by varying the carrier phase according to the modulating signal.

***3. PM Modulation:***

Modulated signal is obtained by varying the phase of the carrier signal according to the instantaneous amplitude of the modulating signal.

***4. Visualization:***

Plots the modulating signal, carrier signal, and PM modulated signal for analysis.

**PROCEDURE:**

•	Refer Algorithms and write code for the experiment.

•	Open SCILAB in System

•	Type your code in New Editor

•	Save the file

•	Execute the code

•	If any Error, correct it in code and execute again
Verify the generated waveform using Tabulation and Model Waveform

**MODEL GRAPH:**

<img width="1600" height="1282" alt="image" src="https://github.com/user-attachments/assets/f4705440-fd4d-4fce-9d7f-b157dadbb9ff" />



**PROGRAM:**
~~~

Am=2.96;
fm=361;
Ac=1.8*Am;
fc=10*fm;
fs=10*fc;
t=0:1/fs:2/fm;
bp=3.74;
em=Am*cos(2*3.14*fm*t);
ec=Ac*cos(2*3.14*fc*t);
ePM=Ac*cos(2*3.14*fc*t+bp*cos(2*3.14*fm*t));
subplot(3,1,1);
plot(t,em);
subplot(3,1,2);
plot(t,ec);
subplot(3,1,3);
plot(t,ePM);


~~~


**OUTPUT WAVEFORM:**

<img width="1600" height="1282" alt="image" src="https://github.com/user-attachments/assets/c240010b-cbaa-4591-a940-b03f39e0d06c" />



**TABULATION:**
<img width="1280" height="687" alt="image" src="https://github.com/user-attachments/assets/924c430c-250c-443b-943a-90db892df452" />

**CALCULATION:**
<img width="720" height="1280" alt="image" src="https://github.com/user-attachments/assets/3beb5718-e4ed-4497-8c33-abe2e0541cd7" />

**RESULT:**

Thus, the Phase modulation is successfully done and the output is experimentally verified.
MARKS SPLITUP
<img width="1600" height="755" alt="image" src="https://github.com/user-attachments/assets/24cb01a8-272f-48a0-a574-c7b140516e73" />

