<img width="780" height="1280" alt="image" src="https://github.com/user-attachments/assets/5135ec82-4142-471d-aab5-faea10e90bc0" /># IIR-FILTER-DESIGN
# EXP 3 A: DESIGN OF LOW PASS BUTTERWORTH FILTER USING BILINEAR TRANSFORMATION TECHNIQUE

# AIM: 

To perform design of Butterworth Filter Using Impulse Invariant and Bilinear Transformation Techniques using SCILAB.

# APPARATUS REQUIRED: 
PC installed with SCILAB. 

# PROGRAM: 


clc;
clear;
close;

// Input specifications
wp = input('Enter the pass band frequency (Radians) = ');
ws = input('Enter the stop band frequency (Radians) = ');
alphap = input('Enter the pass band attenuation (dB) = ');
alphas = input('Enter the stop band attenuation (dB) = ');
T = input('Enter the value of sampling time = ');

// Pre-warping using Bilinear Transformation
omegap = (2/T)*tan(wp/2);
disp(omegap, 'omegap = ');

omegas = (2/T)*tan(ws/2);
disp(omegas, 'omegas = ');

// Calculation of filter order
N = log10(((10^(0.1*alphas))-1)/((10^(0.1*alphap))-1)) / (2*log10(omegas/omegap));

disp(N, 'N = ');

N = ceil(N);
disp(N, 'Rounded value of N = ');

// Calculation of cut-off frequency
omegac = omegap / (((10^(0.1*alphap))-1)^(1/(2*N)));

disp(omegac, 'omegac = ');

// Normalized Analog LPF Transfer Function
disp('Normalized Analog LPF Transfer Function H(S) = ');

hs_Normalised = analpf(N, 'butt', [0,0], 1);
disp(hs_Normalised);

// Analog LPF Transfer Function
disp('Analog LPF Transfer Function H(S) = ');

hs = analpf(N, 'butt', [0,0], omegac);
disp(hs);

// Bilinear Transformation
z = poly(0, 'z');

Hz = horner(hs, (2/T)*((z-1)/(z+1)));

disp('Digital LPF Transfer Function H(Z) = ');
disp(Hz);

// Frequency Response!

HW = frmag(Hz, 512);

// Plot Frequency Response
w = 0:%pi/511:%pi;

plot(w/%pi, abs(HW));

xlabel('Normalized Digital Frequency (w)');
ylabel('Magnitude');
title('Frequency Response of Butterworth IIR LPF');

# CALCULATION : 
<img width="780" height="1280" alt="image" src="https://github.com/user-attachments/assets/03f2abf5-3776-48d3-bc36-219a24b623b4" />
<img width="906" height="1280" alt="image" src="https://github.com/user-attachments/assets/77047700-c9e0-4345-9c33-468994f4ec74" />
<img width="810" height="1280" alt="image" src="https://github.com/user-attachments/assets/71131c9d-b020-4bc3-9eb2-1765ff007e48" />
<img width="1280" height="804" alt="image" src="https://github.com/user-attachments/assets/3ee16410-72fc-4fc1-8c7a-d2ea127ca118" />


# OUTPUT: 
<img width="1600" height="1316" alt="image" src="https://github.com/user-attachments/assets/e3404d0a-c718-4cd0-a6b6-a96de00ee7d6" />


# RESULT: 

Thus, design of Butterworth Low pass IIR filter waveforms were plotted and output was verified.

