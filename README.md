# NRZ-L vs. NRZ-I Line Coding Simulation

Data Communications course project at the German Jordanian University (2025).
A Python simulation that compares two line coding schemes, NRZ-L and NRZ-I,
in terms of their waveforms, DC component, transition density and bit error rate
over a noisy (AWGN) channel.

## What the Simulation Does
- Generates test bit patterns (long runs of 1s and 0s, alternating bits, random bits)
- Encodes the bits with NRZ-L (1 = +A, 0 = -A) and NRZ-I (1 = transition, 0 = no transition)
- Plots the waveforms of both schemes
- Measures the DC level (mean) and transition density of each signal
- Adds white Gaussian noise (AWGN) and decodes the signal again
- Simulates the bit error rate (BER) for Eb/N0 from 0 to 12 dB using 200,000 random bits

## Results

### Waveforms
![NRZ-L waveform](images/nrz_l_waveform.png)
![NRZ-I waveform](images/nrz_i_waveform.png)

### Bit Error Rate
![BER curve](images/ber_curve.png)

| Eb/N0 | BER NRZ-L | BER NRZ-I |
|---|---|---|
| 0 dB | 0.0784 | 0.1460 |
| 2 dB | 0.0378 | 0.0720 |
| 4 dB | 0.0125 | 0.0246 |
| 6 dB | 0.0024 | 0.0048 |
| 8 dB | 0.0002 | 0.0004 |

NRZ-I has about twice the bit error rate of NRZ-L. A single wrong decision about the
signal level breaks two transitions, so one noise error causes two bit errors when decoding.
In return, NRZ-I does not depend on the signal polarity, so it still works if the wires are swapped.

## How to Run
```
pip install numpy matplotlib
python nrz_line_coding.py
```
You can change the settings at the top of the file, such as the number of bits,
the signal amplitude or the Eb/N0 range.

## Tech Stack
Python, NumPy, Matplotlib
