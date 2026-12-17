# EXP 3 A: DESIGN OF LOW PASS BUTTERWORTH FILTER USING BILINEAR TRANSFORMATION TECHNIQUE

# AIM: 

To perform design of Butterworth Filter Using Impulse Invariant and Bilinear Transformation Techniques using SCILAB.

# APPARATUS REQUIRED: 
PC installed with SCILAB. 

# PROGRAM: 

clc; clear; clf;

wp = input("Enter the pass band frequency (Radians )= "); ws = input("Enter the stop band frequency (Radians )= "); ap = input("Enter the pass band attenuation (dB)= "); as = input("Enter the stop band attenuation (dB)= "); T = input("Enter the Value of sampling Time= ");

omegap = (2 / T) * tan(wp / 2); omegas = (2 / T) * tan(ws / 2); disp(omegap, "omegap="); disp(omegas, "omegas=");

num_N = log10((10^(0.1 * as) - 1) / (10^(0.1 * ap) - 1)); den_N = 2 * log10(omegas / omegap); N = ceil(num_N / den_N); disp(N, "N=", "Round off value of N=");

omegac = omegap / ((10^(0.1 * ap) - 1)^(1 / (2 * N))); disp(omegac, "omegac=");

[pols, gn] = zpbutt(N, 1); s = poly(0, 's'); Hs_norm = gn / real(poly(pols, 's')); disp(Hs_norm, "Normalised Analog LPF Transfer function H(S)=");

Hs = horner(Hs_norm, s / omegac); disp(Hs, "Analog LPF Transfer function H(S)=");

z = poly(0, 'z'); Hz = horner(Hs, (2 / T) * ((z - 1) / (z + 1))); disp(Hz, "Digital LPF Transfer function H(Z)=");

[Hw, w] = frmag(Hz, 512); plot(2 * w, abs(Hw)); xgrid(); xtitle("Frequency Response of Butterworth IIR LPF", "Normalized Digital Frequency w", "Magnitude");

# CALCULATION : 
<img width="780" height="1280" alt="image" src="https://github.com/user-attachments/assets/03f2abf5-3776-48d3-bc36-219a24b623b4" />
<img width="906" height="1280" alt="image" src="https://github.com/user-attachments/assets/77047700-c9e0-4345-9c33-468994f4ec74" />
<img width="810" height="1280" alt="image" src="https://github.com/user-attachments/assets/71131c9d-b020-4bc3-9eb2-1765ff007e48" />
<img width="1280" height="804" alt="image" src="https://github.com/user-attachments/assets/3ee16410-72fc-4fc1-8c7a-d2ea127ca118" />


# OUTPUT: 
<img width="623" height="1279" alt="image" src="https://github.com/user-attachments/assets/ee2fc221-075b-4657-aaeb-1d325099aef8" />



# RESULT: 

Thus, design of Butterworth Low pass IIR filter waveforms were plotted and output was verified.

