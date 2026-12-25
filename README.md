# Loop on Ground (LoG) – 160 m Receiving Antenna

Andrzej Mazur, SP5GW · December 2026

A compact, ground-mounted receiving antenna designed primarily for the 160 m band and intended for weak-signal DX reception. The installation is evaluated against a co-located 160 m Double Bazooka (DBZ) using automated FT8 measurements.

## 1. Design principles

The LoG is a non-resonant loop placed directly on, or very close to, the ground. It is not designed for efficient transmission. Its value lies in receiving useful signals with improved signal-to-noise ratio (SNR), rather than maximizing absolute signal strength. Ground proximity attenuates horizontally polarized reception and can produce a broad elevation response with directional behavior at low arrival angles [1].

| Parameter | Value |
|---|---|
| Primary band | 160 m (1.840 MHz FT8) |
| Secondary band | 80 m (intended) |
| Geometry | Square loop, 9 × 9 m |
| Wire length / enclosed area | 36 m / 81 m² |
| Feed point | North-east corner |
| Feed system | Isolated 6:2 transformer, BNC output |
| Intended reception axis | SSE–NNW (160° / 340°) |

<p align="center">
  <img src="./img/LoG_9x9m_transparent.png" width="720" alt="9 by 9 metre LoG layout, compass orientation, feed point and intended reception axis">
</p>

*Figure 1. Installed loop geometry and intended reception directions (schematic top view; north at the bottom). The lobes are illustrative, not simulated or measured.*

### Matching transformer

<p align="center">
  <img src="./img/LoG_transformer_6w_2w_transparent.png" width="720" alt="Transformer schematic with BNC on the left and antenna terminals on the right.">
</p>

*Figure 2. Transformer schematic with BNC on the left and antenna terminals on the right.*

| Component | Specification |
|---|---|
| Ferrite | Amidon BU73-202 |
| Antenna winding | 6 turns, 434 µH |
| BNC winding | 2 turns, 54 µH |
| Nominal turns ratio | 3:1 |
| Nominal impedance ratio | 9:1 (antenna to BNC) |

The nominal impedance conversion follows $Z_{antenna}/Z_{BNC}=(6/2)^2=9$. An ideal transformer therefore matches a 450 Ω antenna impedance to 50 Ω. The windings are separate, with no DC connection between the antenna and coaxial sides.

At 1.840 MHz, the free-space wavelength is approximately 163 m; the loop perimeter is about 22% of a wavelength. This is a larger loop than KK5JY's original 15 ft-per-side prototype, chosen for experimentation on 160 m. The reference models suggest a perimeter near 15% of a wavelength for favorable low-angle response. Actual gain, impedance and directivity depend on loop dimensions, soil and feedline isolation.

**Pattern qualification:** KK5JY reports that a corner-fed loop's low-angle maxima are approximately perpendicular to the center-to-feedpoint diagonal [1]. The intended SSE–NNW lobes in Figure 1 must therefore be verified experimentally or corrected using a ground-aware antenna model; the drawing is not a prediction of the actual pattern.

## 2. Mechanical construction

- Lay the 36 m insulated wire (LGY 1x1,5 H07V-K - wire type not critical) directly on the ground, forming four 9 m sides. Secure the wire with ground staples or pegs to prevent displacement and damage.
- Bring both ends of the loop to the north-east feed point. Keep the antenna electrically isolated from the coaxial shield.
- Install a small weather-resistant enclosure with two antenna terminals, the matching transformer and a 50 Ω BNC connector. Provide strain relief and protect all external connections against moisture.
- Route the coax away from the loop and use appropriate common-mode suppression to minimize reception through the feedline. Maintain independent TX protection: the LoG is a receive-only antenna.

## 3. Antenna measurements

The LC meter measured transformer inductances are 434 µH and 54 µH. The measurement frequency is not specified. Their measured ratio is approximately 8.04:1, compared with the ideal squared turns ratio of 9:1. This difference is not a direct measurement of the RF impedance conversion; frequency, coupling and parasitic effects must also be considered.

<p align="center">
  <img src="./img/LoG_transformer_6w_2w_test.jpg" width="520" alt="Transformer measurements using a NanoVNA in Smith chart mode.">
</p>

*Figure 3. Transformer measurements using a NanoVNA in Smith chart mode.*

<p align="center">
  <img src="./img/LoG_30m_RG58_coax_SWR2.jpg" width="520" alt="SWR measurement of the antenna system, including 30 m of RG-58 coaxial cable.">
</p>

*Figure 4. SWR measurement of the antenna system, including 30 m of RG-58 coaxial cable.*


## 4. FT8 comparison methodology

The [RF FT8 Antenna Comparison](https://github.com/SP5GW/RF_FT8_Antenna_Comparison) software [2] uses one receiver (Yaesu FT-710), WSJT-X and the USB-controlled [RF 1x4 Antenna Selector](https://github.com/SP5GW/RF_1x4_Antenna_Selector) [3].

- Both antennas — the Loop on Ground (LoG) under evaluation and the Double Bazooka (DBZ) serving as the reference antenna — use the same receiver, frequency, preamplifier (AMP1, +10 dB), attenuator (OFF), filters and decoder settings. All measurement sessions are receive-only.

- The antennas are alternated every 30 seconds, at UTC seconds :29 and :59, allowing each antenna to receive both even and odd 15-second FT8 slots. The data collection application records the timestamps of completed antenna switches, while WSJT-X independently records decoded signals.

- Each decoded signal is assigned to the antenna that remained active throughout the entire FT8 signal interval (0.50–13.14 seconds from the slot start), accounting for the reported time offset (DT) and excluding ambiguous, interrupted and local transmission slots.

- Decoded signals from the same unambiguously identified transmitting station, received exactly 30 seconds apart on different antennas, are paired within the same measurement session and at the same operating frequency, with an audio-frequency difference of no more than 10 Hz. Primary pairs use UTC slots :00/:30 and :15/:45, while reverse-order pairs are analyzed separately. Each observation is used at most once per analysis.

<p align="center">
  <img src="./img/FT8_measurement_timeline.png" width="920" alt="Synchronization of antenna switching with FT8 reception slots and guard periods.">
</p>

*Figure 5. Synchronization of antenna switching with FT8 reception slots and guard periods.*

The signed paired SNR difference and the symmetric weak-signal criterion are the key metrics used to evaluate antenna performance:

$$
\Delta SNR = SNR_{LoG} - SNR_{DBZ}
$$

$$
SNR_{reference} = \frac{SNR_{LoG}+SNR_{DBZ}}{2},
\qquad \text{weak pair if } SNR_{reference}\leq -15\,\mathrm{dB}
$$

A positive dSNR favors the LoG antenna. A comprehensive evaluation of both antennas’ reception performance should also consider the number of distinct successful decodes per valid FT8 slot and the number of unique stations decoded by each antenna.

## 5. Antenna performance comparison – LoG vs. DBZ

Measurement session: 25 December 2026, 00:15–05:00 UTC (4 h 45 min), at 1.840 MHz. Both antennas were installed at the same location. The DBZ antenna was configured as an inverted V, with its apex approximately 7.5 m above ground and both arms sloping down to approximately 2 m above ground.

### Paired SNR results

<p align="center">
  <img src="./img/Paired_SNR_histogram_all.png" width="720" alt="Paired SNR comparison.">
</p>

*Figure 6. Paired SNR comparison.*

<p align="center">
  <img src="./img/Paired_SNR_histogram_weak.png" width="720" alt="Paired SNR comparison - weak signals.">
</p>

*Figure 7. Paired SNR comparison - weak signals.*

<p align="center">
  <img src="./img/Station_detection_uniqueness.png" width="720" alt="Station detection uniqueness.">
</p>

*Figure 8. Station detection uniqueness.*

### Conclusions

A total of 156 stations were decoded on both antennas. Reverse-order weak-pair median difference was +5.0 dB; the median of the weak per-station median paired differences was +5.5 dB. Both support the primary result.

**Conclusion:** The LoG won this measured session. Its median SNR advantage for weak matched signals was 4.5 dB, supported by more successful decodes and distinct stations. This is a reception SNR advantage, not a measurement of absolute antenna gain.

## 6. References

1. Matt Roberts, KK5JY – [The Loop on Ground Antenna](https://kk5jy.net/LoG/) – original LoG design.
2. SP5GW – [RF FT8 Antenna Comparison](https://github.com/SP5GW/RF_FT8_Antenna_Comparison) – software used to compare antennas.
3. SP5GW – [RF 1x4 Antenna Selector](https://github.com/SP5GW/RF_1x4_Antenna_Selector) – USB-controlled antenna selector.
