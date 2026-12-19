# HAMMING WINDOW BASED FIR FILTER DESIGN
# AIM :
To design a Low Pass FIR filter using Hamming Window and study its frequency characteristics.
# THEORY:

Hamming window is defined as:

w(n)=0.54-0.46cos⁡(2πn/N)

Characteristics:
Reduced side lobes

Better stopband attenuation (~41 dB)

Slightly wider main lobe than rectangular

Reduced ripple

Design Equation:

h(n)=h_d (n)⋅w(n)

Where hd(n) is ideal impulse response.

# ALGORITHM:
1.	Choose N and ωc
2.	Compute ideal impulse response
3.	Generate Hamming window
4.	Multiply and obtain h(n)
5.	Plot magnitude & phase

# MATLAB CODE :
<img width="1269" height="1388" alt="WhatsApp Image 2026-12-19 at 2 52 16 PM" src="https://github.com/user-attachments/assets/d295cc7e-9ce1-4d79-b128-2fd9d669e1f5" />
<img width="1214" height="1600" alt="WhatsApp Image 2026-12-19 at 2 52 16 PM (1)" src="https://github.com/user-attachments/assets/fbeefe43-a171-4a95-896d-6458d73a8583" />

# OUTPUT GRAPH :
<img width="1018" height="1600" alt="WhatsApp Image 2026-12-19 at 2 52 16 PM (2)" src="https://github.com/user-attachments/assets/a9f8d17c-1f61-435a-a7c4-0b5b556c1092" />

# RESULT :
The FIR filter was designed using Hamming window .

