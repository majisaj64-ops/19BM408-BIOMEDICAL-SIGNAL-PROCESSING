# HANNING WINDOW BASED FIR FILTER DESIGN

# AIM:

To design a Low Pass FIR filter using Hanning (Hann) Window and analyze its response.
# THEORY :

Hanning window is defined as:

w(n)=0.5-0.5cos⁡(2πn/N)

Characteristics:

1)Smooth tapering at ends

2)Reduced spectral leakage

3)Moderate stopband attenuation (~31 dB)

4)Wider main lobe than Hamming

Design Equation:

h(n)=h_d (n)⋅w(n)

# ALGORITHM :
1.	Select N and ωc
2.	Compute ideal response
3.	Generate Hanning window
4.	Multiply and obtain FIR coefficients
5.	Plot response

# MATLAB CODE :
<img width="1306" height="1023" alt="WhatsApp Image 2026-12-19 at 2 55 20 PM" src="https://github.com/user-attachments/assets/d6d78198-b07f-4a53-9a12-b090698098b8" />
<img width="1552" height="1600" alt="WhatsApp Image 2026-12-19 at 2 55 21 PM" src="https://github.com/user-attachments/assets/990b9b28-cca1-4568-858d-6be922293033" />

# OUTPUT GRAPH :
<img width="1101" height="1600" alt="WhatsApp Image 2026-12-19 at 2 55 21 PM (1)" src="https://github.com/user-attachments/assets/5328f6c1-eebe-4684-ab5d-4717a210600b" />

# RESULT :
The FIR filter was designed using Hanning window.
