# RECTANGULAR WINDOW BASED FIR FILTER DESIGN
# AIM :
To design a Low Pass FIR filter using Rectangular Window and analyze its magnitude and phase response using MATLAB.
# Theory :
Rectangular Window
The Rectangular window is defined as:
        w(n)=1≤n≤N
Characteristics:
Narrowest main lobe

Highest side lobes

High ripple (Gibbs phenomenon)

Sharp transition width

It simply truncates the ideal impulse response.

Design Equations
Ideal Low Pass Impulse Response:

h_d (n)=(sin⁡ω_c (n-α))/(π(n-α))

Where:

α=N/2

Actual filter:

h(n)=h_d (n)⋅w(n)

# ALGORITHM :
1.	Choose filter order N
2.	Choose cutoff frequency ωc
3.	Generate ideal impulse response
4.	Generate rectangular window
5.	Multiply both
6.	Plot frequency response

# MATLAB CODE :
<img width="1295" height="1034" alt="WhatsApp Image 2026-12-19 at 2 49 21 PM" src="https://github.com/user-attachments/assets/291dcda4-3193-4b1f-b486-dbbdb1a8b8eb" />
<img width="1600" height="1315" alt="WhatsApp Image 2026-12-19 at 2 49 21 PM (1)" src="https://github.com/user-attachments/assets/b09b6e33-7c56-4221-a251-e0b653632f04" />

# OUTPUT GRAPH :
<img width="1600" height="1257" alt="WhatsApp Image 2026-12-19 at 2 49 21 PM (2)" src="https://github.com/user-attachments/assets/dacfe35d-727b-43ed-9b0e-573546bee67c" />

# RESULT :
The FIR filter was designed using Rectangular window.
