# GNU_Radio_lab-project
Analysis and manipulation of signals trough GNU Radio Companion and HackRF One: transmitter and receiver, custom FIR filters, AM/ASK modulation, 433 MHz RF security analysis, covering FM transceivers.

# Software Defined Radio (SDR) & Communication Systems Labs

This section is about digital signal processing (DSP), wireless modulation, and RF security experiments built with **GNU Radio Companion** and a **HackRF One** transceiver.

All RF transmission and signal capture were conducted in a controlled university laboratory environment on dedicated test hardware (a portable FM receiver and an isolated 433 MHz test receiver).

## Hardware & Software 

* **SDR Hardware:** HackRF One (transceiver board + antenna)
* **Test Equipment:** Portable FM radio receiver, 433 MHz keyfob + test receiver
* **Software:** GNU Radio Companion, Kali Linux


## DSP, Low-Pass FIR Filters

* **Audio Player and Mixer:** Plays two `.wav` files simultaneously through a single `Audio Sink`. Each `Wav File Source` has its own volume slider (`Multiply Const` + `QT Range`), combined using an `Add` block.
* **Low-Pass Filter:** Filters a Gaussian noise source at a fixed sample rate. Two `QT GUI Range` sliders adjust the cutoff frequency ($f_c$) and transition width, with the averaged frequency response shown on a `QT GUI Sink` and routed to an `Audio Sink`.
* **Custom FIR Low-Pass Filter:** Built by using discrete-time taps (`Delay`, `Multiply Const`, and `Add` blocks) at a `1 MHz` sample rate. Each tap coefficient is controlled by a slider between `-1` and `1` to tune the frequency response to match the built-in low-pass filter.

<img width="1920" height="1080" alt="Custom_Frequency_Response_ Group_5 png" src="https://github.com/user-attachments/assets/b8db9c66-e4c2-4b1d-8363-46ca407ca2fa" />

---

## Saving Signals and Amplitude Modulation (ASK / AM)

* **Save & Replay FM Signal:** Modifies a provided FM receiver with a `File Sink` connected to the `Osmocom Source` to play and record a live FM signal. Later the  `Osmocom Source` is replaced with `File Source` to replay the saved raw waveform.
* **Digital AM (ASK):** Modulates a `1 MHz` sinusoidal carrier (`amplitude = 1`, `sample rate = 32 kHz`) with a square-wave message signal via a `Multiply` block and two `Throttle` blocks. Three `QT GUI Time Sink` blocks show the carrier, message, and modulated output.
* **Analog AM:** Same flow graph structure but using an analog modulating signal instead of a square wave. Then visualize the time-domain response of all three signals.

<img width="1918" height="1078" alt="Digital_AM_Group_5" src="https://github.com/user-attachments/assets/e215d2df-14e2-46e5-baf5-ecd756ae7eb7" />
<img width="1918" height="1077" alt="Analog_AM_Group_5" src="https://github.com/user-attachments/assets/8ff39e80-58dd-4783-9e17-8db63b51c0bf" />

---

## 433 MHz Keyfob replication and Jamming

* **Capture and Replay:** Locates the exact center frequency of the keyfob in the 433 MHz band using Frequency and Waterfall sinks. Then records the signal to a `File Sink`, and trasnmit it again from a `File Source` to trigger the receiver (a light bulb).
* **Signal Jamming:** Continuously transmits noise on the target 433 MHz center frequency with RF, BB, and IF gain sliders to keep the channel busy and block the keyfob signal from reaching the receiver.



