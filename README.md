# EXPT 1: Computation-of-DFT-using-direct-method

## AIM
To perform and verify DFT using direct method by SCILAB.
## APPARATUS REQUIRED
PC installed with SCILAB
## PROGRAM 
clc; clear; close;

xn = [1, 2, 3, 4, 4, 3, 2, 1];

n1 = 0:1:length(xn)-1;

subplot(2,2,1);

plot2d3(n1, xn);

xlabel("Time (n)");

ylabel("Amplitude");

title("Input Sequence");

xgrid();

xk = fft(xn);

k1 = 0:1:length(xk)-1;

magnitude = abs(xk);

subplot(2,2,2);

plot2d3(k1, magnitude);

xlabel("Frequency (k)");

ylabel("Magnitude (Gainn);

title("Magnitude Spectrum");

xgrid();

angle = atan(imag(xk), real(xk));

subplot(2,2,3); plot2d3(k1, angle); xlabel("Frequency (k)"); ylabel("Phase (Radians)"); title("Phase Spectrum"); xgrid();

// Inverse FFT y = ifft(xk);

n2 = 0:1:length(y)-1;

subplot(2,2,4); plot2d3(n2, real(y)); xlabel("Time (n)"); ylabel("Amplitude"); title("Inverse FFT of X(k)"); xgrid();


### CALCULATIONS:
<img width="1280" height="976" alt="image" src="https://github.com/user-attachments/assets/48b33e07-a06f-43f2-af09-0e4de3fe72dd" />
<img width="2133" height="3315" alt="image" src="https://github.com/user-attachments/assets/62193d4a-49b8-41ba-b671-9b80906db9dc" />
<img width="2160" height="3206" alt="image" src="https://github.com/user-attachments/assets/2a8be78b-f608-4f53-b569-b6996e5cec26" />
<img width="2160" height="3840" alt="image" src="https://github.com/user-attachments/assets/63e3c6f6-d81a-4657-b61a-57e0a88cdc68" />

### SAMPLE OUTPUT:
<img width="2160" height="3268" alt="image" src="https://github.com/user-attachments/assets/4a09f9a6-aa35-46f2-be44-45e8c599ad32" />



## RESULT:
Thus,  DFT using direct method for two given sequences were performed and its result was verified.

