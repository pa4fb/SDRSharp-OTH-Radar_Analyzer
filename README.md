# OTH Radar Analyzer v1.0.20 — Technical documentation

## 1. Quick start

OTH Radar Analyzer measures pulses and frequency sweeps in the filtered SDR# IQ stream. Start with the repetition rate and signal width, then compare the measurements with the database profiles.

### Start reception

1. Select the Airspy HF+ in SDR#, start reception and tune to the signal centre. Select Enable.

2. For the 8063 kHz example, select RAW and a 31,090 Hz filter. Keep the entire sweep inside the filter.

3. Allow at least one three-second measurement window. Open Spectrum for the plots and other tabs. Scan HF changes the tuning.

### Two IQ recordings compared

| Measurement | 8063 kHz | 9365 kHz |
|---|---|---|
| Waveform | FMCW up | Pulsed chirp up |
| PRF | 50.019 Hz | 40.001 Hz |
| PRI | 20.0 ms | 25.0 ms |
| Sweep width | 19.74 kHz | — |
| Pulse duration | — | 3.917 ms |
| BW at −6 dB | 15.96 kHz | 12.77 kHz |
| Profile similarity | PLUTO II   98% | 29B6 Contayner   98% |

> These are the first measurement windows in the v1.0.20 test report. Percentages describe profile similarity. A transmitter may be absent or use another mode at a different time.

### Status messages

Waiting for IQ means the analyzer has no usable samples yet. Check Play and Enable. Unclassified means samples are available but the waveform could not be classified. Check tuning and watch several windows.


## 2. Side panel and mini spectrum

![SDR# 8063 kHz](side-8063-v1.0.18.png)

### Reading the axes

The dashed 0 kHz line marks the VFO. The nearest grid lines are a quarter of the IQ rate away. At 48 kS/s they read −12 and +12 kHz. With the VFO at 8063 kHz, they correspond to 8051 and 8075 kHz.

The graph covers −24 to +24 kHz. The strongest FFT bin sets 0 dB and the floor is 60 dB lower. The scale follows the peak. Use Peak IQ to compare absolute digital levels.

### What shapes the trace?

The channel filter produces the steep edges near ±15.5 kHz in this example. The width of the filled area is therefore a poor estimate of the sweep span.

The spectrum averages power over up to four 2048-sample FFTs with a Hann window. Each display column retains the highest value.

_Side panel from v1.0.18_

| Field | Interpretation |
|---|---|
| IQ rate | Sample rate after channel filtering. It may be lower than the hardware setting. |
| SNR (peak bin) | Estimate in dB based on peak and median spectral power. |
| Peak IQ | Maximum complex amplitude in dBFS. Conversion to dBm requires calibration. |
| BW at −6 / −20 dB | Span including the outermost bins above the threshold. Fading and adjacent signals affect this value. |

## 3. Waveform and timing

![SDR# 9365 kHz](side-9365-v1.0.18.png)

### Continuous sweep or pulse?

With FMCW the frequency changes continuously. When the analyzer confirms a linear sweep, Sweep width replaces Pulse duration. The sign of Chirp rate indicates the direction.

For a pulsed chirp, frequency changes during the active part of the period. Use the pulse duration to estimate the frequency span.

### Worked example at 9365 kHz

At 40 Hz one period lasts 1000 / 40 = 25 ms. A duty cycle of 15.67% gives 25 × 0.1567 ≈ 3.92 ms. At 3.512 kHz/ms the pulse spans about 13.8 kHz.

> A dash indicates an unavailable or inapplicable measurement. It does not mean zero.

_Side panel from v1.0.18_

| Parameter | Calculation and unit |
|---|---|
| PRF / sweep | Pulses or sweeps per second, 1–1500 Hz. PRI in ms = 1000 / PRF in Hz. |
| Duty cycle | Active fraction of a period in percent. Pulse duration = PRI × duty cycle / 100. |
| Chirp rate | Frequency change in kHz/ms. Positive means rising, negative means falling. |
| Sweep width | For a continuous linear sweep, span in kHz equals the absolute chirp rate in kHz/ms multiplied by PRI in ms. |

## 4. Spectrum and Range-Doppler

### Spectrum

Three plots show different aspects of the same IQ signal. Start with the envelope to find pulses. Then check the frequency plot for sweep direction.

| Plot | Horizontal | Vertical |
|---|---|---|
| Envelope | Time in ms | Peak amplitude per time interval on a linear scale. |
| Instantaneous frequency | Time in ms | Frequency in kHz from phase differences. The trace is hidden at very low amplitudes. |
| Spectrum / VFO offset | Offset from VFO in kHz | Power from −140 to 0 dBFS. The mini spectrum uses a relative scale. |

### Range-Doppler

The analyzer aligns successive periods and measures frequency variation across them. This requires a valid PRF and at least three complete periods.

| Parameter | Value |
|---|---|
| X | Time in ms within one PRI, relative to the local start of the block. |
| Y | Doppler in Hz from −PRF/2 to just below +PRF/2. |
| FFT | 3–256 periods, Hann window, zero-padded 16–256 point FFT. |
| Colour | Power relative to the strongest cell. Range of 30, 45, 60, 75 or 90 dB. |
| Resolution | PRF divided by period count. At 40 Hz and 120 periods this is about 0.33 Hz. |

> The horizontal axis cannot be read as distance in kilometres. The local measurement start is not synchronised to transmission time.


## 5. Radar Database

Night and Day tune to the selected profile’s example frequencies. The table shows plugin defaults. The frequency range determines where a profile is eligible.

| Profile | MHz | Night / Day MHz | BW kHz | PRF Hz |
|---|---|---|---|---|
| PLUTO II | 7–22 | 9.2 / 16.5 | 14 | 50 / 25 |
| 29B6 Contayner | 6–25 | 8.5 / 15.2 | 14 | 40 / 50 |
| Podsolnukh / Russian Fog | 4–22 | 7.4 / 14.8 | 15 | 25 / 50 |
| Chinese OTH-SW | 4–20 | 6.8 / 13.9 | 12 | 43 / 86 |
| Chinese Skywave OTH-B | 6–28 | 9.8 / 18.4 | 15 | 10 / 20 / 50 / 66.6 |
| Ghadir OTH Radar | 5–26 | 8.1 / 16.2 | 60 | 307 / 870 |
| JORN | 5–30 | 8.9 / 17.8 | 15 | 10-60 |
| ROTHR | 5–28 | 8.4 / 16.9 | 14 | 20-50 |
| NOSTRADAMUS | 6–28 | 9.5 / 17.2 | 15 | 10-50 |
| SuperDARN | 8–20 | 10.4 / 14.5 | 4 | Multi |
| CODAR / SeaSonde | 4–26 | 4.5 / 13.5 | 30 | 1-4 |

### How scoring works

The analyzer checks frequency range and waveform. PRF tolerance is the greater of 0.5 Hz and 3% of the reading. Width may differ by up to 35%. A PRF range incurs a 12-point penalty.

Up to three profiles scoring at least 65 points appear. Ambiguous means the two highest scores differ by at most five points. At 15 kHz and 50 Hz Podsolnukh and Chinese Skywave can tie.

### Additional modes for confirmed continuous sweeps

Default profiles also support PLUTO II at 20 kHz and 25 or 50 Hz, and at 40 or 80 kHz and 12.5 Hz. Chinese Skywave also supports 10 kHz at 50 or 66.66 Hz. Tuning width stays unchanged.

> Additional modes were checked with simulated measurements. Identification of Podsolnukh and Chinese Skywave remains uncertain without confirmed reference recordings.


## 6. Scanner • Full HF scan

In SDR#, open Navigation > Band Plan. Clear Auto update radio settings. Otherwise, crossing a band boundary may switch RAW to USB and stop the scan with Receiver stopped or changed.

### Live test settings

| Control | Setting | Notes |
|---|---|---|
| Start / End (Hz) | 3 000 000 – 22 000 000 | Both endpoints are included. The supported range is 3–30 MHz. |
| Step (Hz) | 25 000 | Range 1000–50,000 Hz. The final step may be shorter. |
| Minimum SNR (dB) | 10 | Peak-bin threshold, adjustable from 0 to 60 dB. |
| Adaptive dwell | On | First check at 300 ms. Sufficient width and SNR trigger a full 3000 ms measurement. |
| Fixed dwell (ms) | Off | Clear Adaptive dwell to set a fixed measurement time of 300–3000 ms. |
| Pause on hit | Off | Logs hits and moves on once any IQ recording has finished. |

### Starting and resuming

Set the filters on page 7 and click Scan HF. The scanner requests RAW and a 100 kHz filter. The counter starts at 1/761. At 22 MHz the status reads Scan complete. Stop Scan leaves the receiver at the current frequency.

Select Pause on hit to resume manually with Resume. Also select Auto resume for a delay of 1–3600 s. Tuning stays fixed while IQ recording is in progress.

> For No fresh IQ measurement, check the IQ stream and DSP settings. For Receiver stopped or changed, check Play, VFO, RAW and filter bandwidth before restarting.


## 7. Scanner • Detection filters

### Choose which signals qualify

| Filter | Default | Behaviour |
|---|---|---|
| FMCW | On | Continuous rising or falling frequency sweeps. |
| Pulsed chirp | On | A frequency sweep during the active pulse. |
| Pulse / ASK | Off | Also excludes genuine pulses without a chirp. Enable to investigate them. |
| Min / Max BW | 6–100 kHz | Limits for BW6 and, for chirps, sweep span. Adjustable from 1 to 100 kHz. |
| Min / Max PRF | 2–1000 Hz | Both limits can be set from 1 to 1000 Hz. |
| Known radars only | 75% | The leading profile must meet the chosen score (65–100%). An ambiguous match can still pass. |
| Discovery | Alternative | Also accepts unknown profiles. All other filters remain active. |

### How the scanner verifies repetition

Each half of the measurement window must contain at least 1.95 periods. Both halves must match the full window’s waveform. PRF may differ by up to 3% and chirp rate by up to 25%.

For chirps, BW6 must be 50–130% of the sweep span. The span must be below 90% of the IQ sample rate. This check helps reject narrow carriers.

> A fixed 300 ms window needs at least 13 Hz to fit 3.9 periods. Use 3000 ms for 2 Hz. A 1 Hz signal cannot pass this check within the longest available window.


## 8. History / IQ & Settings

### Reading the results

The scanner displays up to 500 recent hits. The counter applies to the current scan. The list may include earlier hits from the same session. Use UTC timestamps to distinguish scans.

| Columns | Meaning |
|---|---|
| UTC / Frequency | UTC date and time and the tuned VFO frequency in MHz. |
| Waveform / PRF | Estimated waveform and repetition rate in Hz. |
| BW6 / Chirp / SNR | Width at −6 dB in kHz, chirp rate in kHz/ms and peak-bin SNR in dB. |
| Profile / Score | Leading profile and similarity. Unknown means no profile matched. Ambiguous indicates nearly equal scores. |

### History / IQ

| Option | Function |
|---|---|
| Log detections | Logs scanner hits automatically. Use Log now for one measurement and Search to filter. |
| Export CSV | Filtered rows in UTF-8 with comma separators and a decimal point. |
| Record IQ / Stop IQ | Manual WAV capture. Duration 1–120 s, default 10 s. Auto IQ can include up to 250 ms before detection. |
| Overwrite oldest IQ | Off by default. Limit 1–10,000 GB per folder, default 10 GB. Enabling this can permanently delete older IQ files. |

### Settings

Use Save now to save the session and Save profile to store a named configuration. Stop scanning, testing and recording before loading a profile. All configurations share the radar database.

Sound on detection plays an 880 Hz tone for 180 ms on a scanner hit. Default volume is 30% with 30 s between alerts. Test sound plays one tone.

> The default Logs and IQ folders are under %LOCALAPPDATA%\\OTHRadarAnalyzer. Changing the destination leaves existing files in place.


## 9. Generator and test results

### Generator

Use the internal generator to test the analyzer without a receiver. Choose a preset and check the PRF and waveform. Reference VFO sets the frequency used for profile comparison.

| Parameter | Range |
|---|---|
| Waveform | Rising or falling FMCW, pulse, pulsed chirp, phase reversal or noise. |
| PRF / reversals | 1–1500 Hz. In phase reversal mode this counts reversals per second. |
| Sweep width | 0.01–80 kHz |
| Pulse length | 0.011–999 ms. Pulse and gap each require at least one sample. |
| Noise RMS | −120 to −20 dBFS, complex RMS noise. |
| Reference VFO | 3–30 MHz |
| Save WAV | 3–120 s, default 10 s. Stereo float32 IQ at 96 kS/s. |

### Stable release 1.0.20 • 30 December 2026

All 210 software checks passed. The filter accepted eight out of eight overlapping windows for each IQ recording. It also rejected 14 previous ASK entries using logged measurements. The ASK test did not replay raw IQ data.

### Live scan with the Airspy HF+

The 3–22 MHz scan completed 761 tuning positions at 25 kHz intervals. At 19:42:32 UTC one rising pulsed chirp appeared at 6.700 MHz with 40.00 Hz PRF, 12.56 kHz BW6, a chirp rate of 3.4332 kHz/ms and 14.2 dB SNR.

> 29B6 Contayner scored 97%. The transmitter’s identity was not independently confirmed. With ASK disabled, no ASK entries were expected.

### Project files

- [Test report](../backups/Stable/v1.0.20/Test-v1.0.20.txt)
- [Installation package](../backups/Stable/v1.0.20/OTHRadarAnalyzer-v1.0.20-Install.zip)
