# COMPUTATION OF DISCRETE FOURIER TRANSFORM (DFT) OF A DISCRETE-TIME SIGNAL
#  Aim :
To compute and plot the Discrete Fourier Transform (DFT) of a given discrete-time signal using MATLAB.
# Apparatus / Software Required:
•	Computer / Laptop

•	MATLAB software
# Theory :
A discrete-time signal may contain multiple frequency components.
The Discrete Fourier Transform (DFT) converts a signal from the time domain into the frequency domain and shows the strength of each frequency present in the signal.
MATLAB computes DFT efficiently using the Fast Fourier Transform (FFT) algorithm.

Mathematical Expression:
X(k)=∑_(n=0)^(N-1)▒〖x(n)" " 〗 e^(-j2πkn/N)

Where:
	x(n)→ input signal.
  X(k)→ frequency spectrum.
  N→ number of samples.

# Algorithm :
	1) Start the program
	2) Define the discrete-time signal x(n)
	3) Find the length of the signal
	4) Compute the DFT using fft()
	5) Calculate magnitude spectrum using abs()
	6) Plot the DFT using stem()
	7)Stop the program

# MATLAB CODE :

<img width="1307" height="1600" alt="WhatsApp Image 2026-12-19 at 12 45 33 PM" src="https://github.com/user-attachments/assets/39942d1d-8490-493f-9316-6b792fe63f82" />

<img width="1600" height="874" alt="WhatsApp Image 2026-12-19 at 12 46 52 PM" src="https://github.com/user-attachments/assets/df7079e3-423c-4bbb-9d3b-6a01413fe0e5" />


# OUTPUT GRAPH :

<img width="928" height="1600" alt="WhatsApp Image 2026-12-19 at 12 47 52 PM" src="https://github.com/user-attachments/assets/00909a11-f139-4d83-98fb-4a45df7fbd52" />

# Result :
Thus, the Discrete Fourier Transform of the given discrete-time signal was successfully computed and plotted using MATLAB.



