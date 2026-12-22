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
* **Low-Pass Filter Application:** Filters a Gaussian noise source at a `1 MHz` sample rate. Two `QT GUI Range` sliders adjust the cutoff frequency ($f_c$) and transition width (`samp_rate / 1000` to `samp_rate / 2`), with the averaged frequency response shown on a `QT GUI Sink` and routed to an `Audio Sink`.
* **Custom FIR Low-Pass Filter:** Built from scratch using discrete-time taps (`Delay`, `Multiply Const`, and `Add` blocks) at a `1 MHz` sample rate. Each tap coefficient is controlled by a slider between `-1` and `1` to tune the frequency response to match the built-in low-pass filter.

<!-- Uncomment when plots are uploaded:
![Custom FIR Frequency Response](02-dsp-fir-filters/screenshots/custom_frequency_response.png)
-->

---

## Unit 3 — Saving Signals & Amplitude Modulation (ASK / AM)

**Objectives:** Record a raw radio waveform to disk, replay it offline, and demonstrate digital and analog amplitude modulation.

* **Save & Replay FM Signal:** Modifies the FM receiver with a `File Sink` connected to the `Osmocom Source` to play and record a live FM broadcast simultaneously. A second flow graph replaces `Osmocom Source` with `File Source` to replay the saved raw waveform.
* **Digital AM (ASK):** Modulates a `1 MHz` sinusoidal carrier (`amplitude = 1`, `sample rate = 32 kHz`) with a square-wave message signal via a `Multiply` block and two `Throttle` blocks. Three `QT GUI Time Sink` blocks display the carrier, message, and modulated output.
* **Analog AM:** Same flow graph structure using an analog modulating signal instead of a square wave, visualizing the time-domain response of all three signals.

<!-- Uncomment when plots are uploaded:
![Digital ASK Time Response](03-am-ask-modulation/screenshots/digital_am.png)
![Analog AM Time Response](03-am-ask-modulation/screenshots/analog_am.png)
-->

---

## Unit 4 — 433 MHz Keyfob Replay & Jamming

**Objectives:** Demonstrate a replay test and a signal jamming test on a lab garage door receiver operating in the 433 MHz band.

* **Capture & Replay:** Locates the exact center frequency of the keyfob in the 433 MHz band using Frequency and Waterfall sinks, records the signal to a `File Sink`, and retransmits it from a `File Source` to trigger the test receiver.
* **Signal Jamming:** Continuously transmits noise on the target 433 MHz center frequency with RF, BB, and IF gain sliders to keep the channel busy and block the keyfob signal from reaching the receiver. *(Flow graph omitted from this repository; documented via lab observations/screenshots only.)*

<!-- Uncomment when screenshots are uploaded:
![433 MHz Waterfall](04-rf-security-433mhz/screenshots/keyfob_waterfall.png)
-->

---

## Running the Flow Graphs

1. Open any `.grc` file in **GNU Radio Companion**.
2. Update file paths in `Wav File Source`, `File Sink`, or `File Source` blocks to point to local files (raw IQ captures and `.wav` files are excluded from this repo).
3. Connect a HackRF One before running the hardware-based flow graphs in Units 1, 3 (FM capture), and 4.
