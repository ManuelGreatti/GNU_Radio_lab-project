# GNU_Radio_lab-project
Analysis and manipulation of signals trough GNU Radio Companion and HackRF One: transmitter and receiver, custom FIR filters, AM/ASK modulation, 433 MHz RF security analysis, covering FM transceivers.

# Software Defined Radio (SDR) & Communication Systems Labs

This section is about digital signal processing (DSP), wireless modulation, and RF security experiments built with **GNU Radio Companion** and a **HackRF One** transceiver.

All RF transmission and signal capture were conducted in a controlled university laboratory environment on dedicated test hardware (a portable FM receiver and an isolated 433 MHz test receiver).

## Hardware & Software 

* **SDR Hardware:** HackRF One (transceiver board + antenna)
* **Test Equipment:** Portable FM radio receiver, 433 MHz keyfob + test receiver
* **Software:** GNU Radio Companion, Kali Linux

## Repository Structure

```text
gnu-radio-sdr-labs/
├── unit-1-fm-transceiver/
│   ├── receive_fm_radio.grc
│   ├── transmit_fm_radio.grc
│   └── screenshots/
├── unit-2-dsp-fir-filters/
│   ├── audio_mixer.grc
│   ├── fir_lowpass_filter.grc
│   ├── custom_fir_lowpass_filter.grc
│   └── screenshots/
├── unit-3-am-ask-modulation/
│   ├── save_fm_signal.grc
│   ├── replay_fm_signal.grc
│   ├── digital_ask_am.grc
│   ├── analog_am.grc
│   └── screenshots/
├── unit-4-rf-security-analysis/
│   ├── capture_keyfob_433mhz.grc
│   ├── replay_keyfob_433mhz.grc
│   └── screenshots/
├── .gitignore
└── README.md
