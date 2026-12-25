23EVC31    /    EXPERIMENT 8    /    WAVEFORM SAMPLING AND RECONSTRUCTION

Open in eSim on Windows

1. Click Extract All. Keep the folder name Exp8_Sampling.
2. In eSim, choose Open Project. Select the folder that directly contains
   Exp8_Sampling.proj. Click Exp8_Sampling in the project list.
3. Click Simulation below KiNg. Skip conversion on this first run.
   The converted file and all model files are included.
4. Select vin, clk, pam and vout. Click Plot. Use separate plots with
   the same time axis. Zoom to 2-4 ms to match the printable lab sheet.

What the four signals show

  vin    Original sine wave, 1 kHz, 1 V peak, zero offset.
  clk    10 kHz sampling clock at 0 and 5 V, nominal 50 percent duty.
  pam    Pulse-amplitude modulated samples. When the clock is high, S1
         connects the input to PAM. When low, S1 connects PAM to ground.
  vout   Reconstructed signal from a second-order Sallen-Key filter built
         around the LM741. The gain of two compensates for the 50 percent
         sampling duty. Some residual ripple and phase lag are expected.

The clock produces 10 samples in one input cycle, 50 in the 5 ms run.
The recovered 1 kHz component is about 0.989 V peak with 34.1 degrees of
lag. This is the amplitude of the fundamental. Individual instantaneous
peaks include ripple. Values on the PDF are from the final 3 ms, sampled
uniformly by interpolation for the spectral calculation.

Manual and design choices

The output example on page 50 and the stated experiment on pages 49-51
are the basis for the simulation. Page 48 instead shows a microphone
preamplifier. It has no clock or sampling switch. Its editable drawing
and PDF are in Reference_48 for comparison only. It is independent of
the simulated circuit. No TLV2760 model is required to run Experiment 8.

The manual specifies 0 to 5 ms and a maximum time step of 10 us. Signal,
clock and component values were chosen for this implementation.
U1 uses +/-12 V. S1 is a 2-ohm switch model. R1 is 4.5 kilohms, R2 is
9 kilohms, R3 and R4 are 10 kilohms each, C1 and C2 are 10 nF each.
The nominal cutoff is about 2.50 kHz.

Only if you edit the schematic and convert it again

  KiNg > Analysis > Transient
    Start Time           0   sec
    Step Time           10   us
    Stop Time            5   ms
  Enter numbers in the fields and choose units from the dropdowns.
  Check Step Time and Stop Time if the TSTEP error appears.

  Source Details
    v1 sine      0, 1, 1000, 0, 0
    v2 pulse     0, 5, 0, 100n, 100n, 49.9u, 100u
    v3 and v4    fixed values of +12 and -12 V

  Subcircuits
    xu1   choose the lm_741 folder in Exp8_Sampling
    xs1   choose the gate_spdt folder in Exp8_Sampling
  Browse to the folders only if prompted. Click Convert, then Simulation.
  Conversion can reset the solver options in the prepared netlist.

Files

  Exp8_Results.pdf                 Printable circuit and measurements
  Waveforms.csv                    Time (s) and all four signals (V)
  Exp8_Sampling.kicad_sch          Editable sampling circuit
  Exp8_Sampling.cir                eSim netlist
  Exp8_Sampling.cir.out            Ready-to-run Ngspice circuit
  Exp8_Sampling_Previous_Values.xml   Saved conversion settings
  Reference_48                     Microphone circuit drawing only

Verification

  KiCad electrical checks, the eSim netlister and the eSim plot reader
  were run in this workspace. The converter's source and timing tabs were
  checked headlessly with PyQt5 compatibility imports. Ngspice 44.2 ran
  the simulation. The Windows desktop was not accessed.

Filter reference

  Texas Instruments, Analysis of the Sallen-Key Architecture
  https://www.ti.com/lit/an/sloa024b/sloa024b.pdf

Model source and license

FOSSEE eSim team, IIT Bombay
https://github.com/FOSSEE/eSim/tree/master/library/SubcircuitLibrary/lm_741

lm_741.sub, npn_1.lib and pnp_1.lib are supplied in source form under the
GNU GPL v3. See LICENSE. On 25 December 2026, a local path comment was
removed and the closing parenthesis of each transistor model was marked
as a continuation line. Device parameters and model topology are unchanged.
