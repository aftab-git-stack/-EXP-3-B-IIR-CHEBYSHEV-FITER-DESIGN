# EXPERIMENT 3: IIR CHEBYSHEV FILTER DESIGN

## AIM

To design IIR Chebyshev Low Pass Filter (LPF), High Pass Filter (HPF) and Band Pass Filter (BPF) using SCILAB and analyze their frequency responses.

## APPARATUS REQUIRED

- Personal Computer (PC)
- SCILAB software

## THEORY

An IIR (Infinite Impulse Response) filter is a digital filter in which the present output depends on present and past input samples as well as past output samples.

A Chebyshev filter is a type of IIR filter that provides a sharper transition between passband and stopband compared to a Butterworth filter. It allows ripples in either the passband or stopband depending on its type.

In this experiment, Type-I Chebyshev filter is used. It has ripples in the passband and a monotonically decreasing response in the stopband.

The magnitude response of a Type-I Chebyshev filter is given by:

\[
|H(j\omega)|^2 = \frac{1}{1+\epsilon^2 T_N^2(\omega/\omega_c)}
\]

Where:

- N = Filter order
- ε = Ripple factor
- Tₙ = Chebyshev polynomial of order N
- ω = Input angular frequency
- ωc = Cutoff angular frequency

### 1. Low Pass Filter (LPF)

A Low Pass Filter allows frequencies below the cutoff frequency to pass through and attenuates frequencies above the cutoff frequency.

### 2. High Pass Filter (HPF)

A High Pass Filter allows frequencies above the cutoff frequency to pass through and attenuates frequencies below the cutoff frequency.

### 3. Band Pass Filter (BPF)

A Band Pass Filter allows frequencies within a specified frequency range to pass through and attenuates frequencies below and above that range.

## COMMON INPUT SPECIFICATIONS

- Filter type: Chebyshev Type-I
- Filter order: 4
- Sampling frequency: 8000 Hz
- Cutoff frequency for LPF and HPF: 1000 Hz
- Lower cutoff frequency for BPF: 1000 Hz
- Upper cutoff frequency for BPF: 2500 Hz
- Passband ripple parameter: 0.1

---

## PROGRAM (LPF)

```scilab
clc;
clear;
close;

// Filter specifications
N = 4;
fc = 1000;
fs = 8000;
delta = [0.1 0];

// Normalized cutoff frequency
Wn = fc/fs;

// Design Chebyshev Low Pass Filter
hz = iir(N,"lp","cheb1",Wn,delta);

// Calculate frequency response
[H,f] = frmag(hz,512);

// Plot frequency response
scf(1);
plot(f*fs,20*log10(H+1e-10));
xtitle("IIR Chebyshev Low Pass Filter","Frequency (Hz)","Magnitude (dB)");
xgrid();

// Display filter
disp("Chebyshev LPF:");
disp(hz);
```

## PROGRAM (HPF)

```scilab
clc;
clear;
close;

// Filter specifications
N = 4;
fc = 1000;
fs = 8000;
delta = [0.1 0];

// Normalized cutoff frequency
Wn = fc/fs;

// Design Chebyshev High Pass Filter
hz = iir(N,"hp","cheb1",Wn,delta);

// Calculate frequency response
[H,f] = frmag(hz,512);

// Plot frequency response
scf(2);
plot(f*fs,20*log10(H+1e-10));
xtitle("IIR Chebyshev High Pass Filter","Frequency (Hz)","Magnitude (dB)");
xgrid();

// Display filter
disp("Chebyshev HPF:");
disp(hz);
```

## PROGRAM (BPF)

```scilab
clc;
clear;
close;

// Filter specifications
N = 4;
f1 = 1000;
f2 = 2500;
fs = 8000;
delta = [0.1 0];

// Normalized cutoff frequencies
Wn = [f1/fs f2/fs];

// Design Chebyshev Band Pass Filter
hz = iir(N,"bp","cheb1",Wn,delta);

// Calculate frequency response
[H,f] = frmag(hz,512);

// Plot frequency response
scf(3);
plot(f*fs,20*log10(H+1e-10));
xtitle("IIR Chebyshev Band Pass Filter","Frequency (Hz)","Magnitude (dB)");
xgrid();

// Display filter
disp("Chebyshev BPF:");
disp(hz);
```

---

## INPUT

Common filter specifications:

- Filter order: 4
- Sampling frequency: 8000 Hz
- Filter approximation: Chebyshev Type-I
- Passband ripple parameter: 0.1

Cutoff frequencies:

- LPF: 1000 Hz
- HPF: 1000 Hz
- BPF: 1000 Hz to 2500 Hz

---

## RESULT

Thus, IIR Chebyshev Type-I Low Pass Filter (LPF), High Pass Filter (HPF) and Band Pass Filter (BPF) were successfully designed using SCILAB. Their frequency responses were obtained and analyzed. The LPF passes low frequencies, the HPF passes high frequencies, and the BPF passes frequencies within the specified frequency range.
## EXPECTED OUTPUTS

| Filter | Expected response |
|---|---|
| LPF | Passes frequencies below 100 Hz |
<img width="1535" height="846" alt="image" src="https://github.com/user-attachments/assets/935d3cc5-a112-4a79-bb4e-db4f60f8a6e6" />

| HPF | Passes frequencies above 100 Hz |
<img width="1535" height="862" alt="image" src="https://github.com/user-attachments/assets/2d48e3dd-0357-4c1c-a753-60a7dd5c5949" />


| BPF | Passes frequencies between 100 Hz and 300 Hz |
<img width="1535" height="796" alt="image" src="https://github.com/user-attachments/assets/5d5a1d89-c332-47ef-bb65-7c2fcc066479" />


| BSF | Rejects frequencies between 100 Hz and 300 Hz |
<img width="1533" height="782" alt="image" src="https://github.com/user-attachments/assets/9254e653-908d-4e28-9a2d-e160df1a7fe6" />

CALCULATION
<img width="1535" height="786" alt="image" src="https://github.com/user-attachments/assets/2ed91f7d-40a7-439d-b905-f8bbc708bf06" />

The frequency response graphs should show the corresponding passband and stopband characteristics. Chebyshev Type-I filters exhibit passband ripple.

## RESULT

Thus, the IIR Chebyshev Low Pass, High Pass, Band Pass and Band Stop filters were designed successfully using Scilab. Their frequency responses were obtained and analyzed.

