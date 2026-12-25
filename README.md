# Waveform sampling and reconstruction in eSim

**23EVC31 · Mixed Signal IC Laboratory · Experiment 8** · [All 7 eSim projects and results](https://github.com/aadhivlsi-cell/Exp3_ADC/blob/main/eSim-Mixed-Signal-IC-Lab.md)

A 10 kHz clock samples a 1 kHz sine wave. An LM741 Sallen–Key low-pass filter reconstructs the signal from the pulse-amplitude modulated samples.

[Download project ZIP](https://github.com/aadhivlsi-cell/Exp8_Sampling/archive/refs/heads/main.zip) · [Circuit, waveforms and results](Exp8_Results.pdf) · [Simulation data](Waveforms.csv)

## Run the simulation

1. Extract the ZIP. Rename the folder containing `Exp8_Sampling.proj` to `Exp8_Sampling` so the folder and project names match.
2. In FOSSEE eSim, choose **Open Project** and select that folder.
3. Select the project in the sidebar and click **Simulation**. The Ngspice netlist is ready, so skip KiNg for the first run.
4. Select `vin`, `clk`, `pam`, `vout` and click **Plot**.

Zoom to 2–4 ms. Compare the phase and amplitude of the input and reconstructed output.

[Editable KiCad schematic](Exp8_Sampling.kicad_sch) · [Ngspice netlist](Exp8_Sampling.cir.out) · [Setup and model notes](README.txt)

## More eSim experiments

- 3 · [2-bit flash ADC](https://github.com/aadhivlsi-cell/Exp3_ADC)
- 4 · [4-bit binary-weighted DAC](https://github.com/aadhivlsi-cell/Exp4_DAC)
- 5 · [LM741 voltage follower](https://github.com/aadhivlsi-cell/Exp5_LM741)
- 6 · [Non-inverting Schmitt trigger](https://github.com/aadhivlsi-cell/Exp6_Schmitt)
- 7 · [Sample and hold circuit](https://github.com/aadhivlsi-cell/Exp7_SampleHold)
- 9 · [PWM LED dimmer](https://github.com/aadhivlsi-cell/Exp9_PWM)
