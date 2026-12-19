# DIF–FAST FOURIER TRANSFORM (FFT) USING RADIX-2 ALGORITHM
 
# Aim :
To compute the Fast Fourier Transform (FFT) of a discrete-time signal using the Radix-2 Decimation-in-Frequency (DIF) algorithm using MATLAB.
  
# Apparatus / Software Required :
Computer / Laptop

MATLAB software

# Theory :
The Fast Fourier Transform (FFT) is an efficient algorithm used to compute the Discrete Fourier Transform (DFT).
In the Radix-2 Decimation-in-Frequency (DIF) FFT:
	The frequency components are split first
	The input signal is combined initially
	Decimation happens in the frequency domain
	Butterfly operations start with larger blocks and proceed to smaller blocks
The Radix-2 DIF FFT requires the signal length to be a power of 2:

N=2^m

Key Difference from DIT:

DIT → decimation in time, bit-reversed input
  
DIF → decimation in frequency, bit-reversed output

 Key Features of DIF-FFT:
 
Decimation is done in frequency domain

Input is in natural order

Output is in bit-reversed order

FFT computation is done in log₂N stages

Twiddle factors are applied after subtraction

#  Algorithm :
1)Start the program

2)Define a discrete-time signal with length N=2^m

3)Perform FFT using Radix-2 DIF method

4)Compute the magnitude spectrum

5)Plot the FFT output

6)Stop the program

# MATLAB CODE :
DIT
<img width="1239" height="1469" alt="WhatsApp Image 2026-12-19 at 12 55 27 PM" src="https://github.com/user-attachments/assets/f0e54d34-cf3a-4f17-8fa6-a0919b5f2387" />

<img width="1361" height="1186" alt="WhatsApp Image 2026-12-19 at 12 55 28 PM" src="https://github.com/user-attachments/assets/fe14d46d-5c46-4e88-896c-95748506d856" />

DIF
<img width="1118" height="1360" alt="WhatsApp Image 2026-12-19 at 2 20 03 PM" src="https://github.com/user-attachments/assets/b59b7793-8775-405a-a295-3d24e1e1327a" />
<img width="1035" height="1321" alt="WhatsApp Image 2026-12-19 at 2 20 04 PM" src="https://github.com/user-attachments/assets/454c570e-68f1-44b2-b3be-42634e4e18e6" />


# OUTPUT GRAPH :
DIT
<img width="827" height="1600" alt="WhatsApp Image 2026-12-19 at 12 55 28 PM (1)" src="https://github.com/user-attachments/assets/77331ad6-5dd1-4bd7-b2bc-60bacf1bab71" />

DIF
<img width="1119" height="1352" alt="WhatsApp Image 2026-12-19 at 2 20 04 PM (1)" src="https://github.com/user-attachments/assets/4ef71bc2-1ee9-460d-8842-f14dea40d346" />


# RESULT :
Thus, the Fast Fourier Transform of the given discrete-time signal was successfully computed using the Radix-2 Decimation-in-Frequency (DIF) FFT algorithm in MATLAB.

