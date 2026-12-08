# DishBrain Hardware and Neural Interfaces

**Reconstructing the hardware architecture and bidirectional neural interface of the original DishBrain Pong experiment**

Prepared for the CL2048 project. This is Research Task 02. It reconstructs the hardware that the original DishBrain experiment (Kagan et al., 2022) used to talk to living neuronal cultures, from the microelectrode array chip up to the software that closed the loop. It does **not** describe the commercial Cortical Labs CL1, except in one clearly separated contrast section (Section 8), because the task is explicitly about the original DishBrain hardware and the two platforms are not the same.

---

## 0. How to read this document

**Audience.** Experienced software engineers with no formal neuroscience or electrical-engineering training. Biological and hardware concepts are introduced as needed, and software analogies are used with explicit statements of where they break.

**Subject.** The original DishBrain experiment: cortical cultures grown on a MaxWell Biosystems **MaxOne** high-density microelectrode array (HD-MEA), driven by custom software called **DishServer**, embedded in a simulated Pong world. The peer-reviewed description is Kagan et al. (2022), *Neuron* [1]. The hardware platform underneath is described in Müller et al. (2015), *Lab on a Chip* [2], which is the paper DishBrain's own resource table cites for the MaxOne/MaxLab platform.

**Source tags.** Because the task requires separating hardware specifications from experimental settings, engineering inferences, and unknown details, every parameter carries a source tag:

| Tag | Source | What it establishes |
|---|---|---|
| **[D]** | Kagan et al. (2022), *Neuron* (the DishBrain paper) | The actual DishBrain experimental configuration: what was used, at what values, during the experiment. This is the ground truth for "what DishBrain did." |
| **[M]** | Müller et al. (2015), *Lab on a Chip* (MaxWell CMOS MEA platform paper) | The MaxWell chip architecture and capabilities as published for the platform generation of that era. Cited in DishBrain's resource table. |
| **[V]** | MaxWell Biosystems vendor documentation (2025): product page, brochure, user guide, technology page | Current MaxOne / MaxOne+ hardware capabilities. Useful for capability limits, but **may differ from the 2022-era hardware DishBrain used**. |
| **[P]** | Press / third-party coverage (IEEE Spectrum, Nature news) | Context and corroboration only; not primary. |
| **[C]** | Cortical Labs CL1 documentation and news | The **CL1 platform only**, used exclusively for the contrast in Section 8. Never conflated with DishBrain. |
| **[I]** | Engineering inference | Synthesis by this author; a reasonable reading, not a directly published fact. Flagged wherever used. |
| **[U]** | Unknown | Not published in the available sources. Listed explicitly in Section 10. |

**Three distinctions are maintained throughout:**

1. **Hardware capability vs. experimental setting.** What the chip *can* do (e.g., 32 stimulation buffers, [M]) is not the same as what DishBrain *did* (e.g., 8 stimulation electrodes, [D]). Both are reported, separately.
2. **Published vs. inferred vs. unknown.** Where a value is not published, it is marked [U] rather than guessed.
3. **DishBrain vs. CL1.** The original DishBrain hardware and the commercial CL1 are different systems. Section 8 contrasts them; nothing else assumes they are identical.

**A note on chip generations.** The MaxWell chip has evolved between the 2015 platform paper [M] and the 2025 vendor documentation [V] (electrode geometry and the readout-channel count differ slightly). The DishBrain paper [D] states the values it used but not always the chip's full geometry. Where these sources disagree, all reported values are given with their source, and the disagreement is flagged rather than silently resolved.

---

## 1. Hardware architecture

### 1.1 The platform in one paragraph

DishBrain ran on a **MaxOne single-well HD-MEA system** from MaxWell Biosystems (Zurich, Switzerland) [1][2]. A dish-shaped chip holder sits inside a standard cell-culture incubator; on top of it, a CMOS microelectrode-array chip presents 26,400 tiny platinum electrodes to the underside of the culture well. A recording unit clamps the chip, a hub supplies power and bridges Ethernet, and a recording PC runs the acquisition and closed-loop software. The culture grows directly on the electrode field, so the same electrodes both **record** the neurons' extracellular electrical activity and **deliver** electrical stimulation back into it. DishServer, custom software written by the DishBrain team, replaces and extends the vendor's MaxLab Live server to run the Pong simulation and the closed loop in real time [1].

```
DishBrain hardware stack, top to bottom  [D][M][V]

INCUBATOR  (36 C, 5% CO2, 5% O2, ~80% humidity)  [D]
 |
 +-- CULTURE WELL
 |     Neuronal culture (~800,000 cells)  [D]
 |     grows on / interfaces with the electrode field
 |
 +-- MaxOne HD-MEA CHIP (CMOS)  [D][M]
 |     - 26,400 Pt electrodes, 17.5 um pitch  [D][M]
 |     - sensing area 3.85 x 2.10 mm (~8 mm^2)  [M]
 |     - CMOS switch matrix: 86,000 switches, 59,000 SRAM cells  [M]
 |     - RECORD path: 1,024 readout channels, 20 kHz, 10-bit ADC  [D][M]
 |     - STIM path: 32 stimulation buffers, 3 DACs (8 used)  [M][D]
 |
 +-- MaxOne HUB  [V]
 |     power supply + Ethernet bridge
 |     (Hub <-> Recording Unit via System Port; Hub <-> PC via PC LAN)
 |
 +-- RECORDING PC  [D]
       DishServer: low-level C (<50 us packet processing) + high-level Python
       runs the Pong world and closes the loop

Data flow (closed loop):
  record:    culture -> electrodes -> chip RECORD path -> hub -> PC (DishServer)
  stimulate: PC -> stim commands -> hub -> chip STIM path -> electrodes -> culture
```

*Figure 1. DishBrain hardware stack. The culture sits on the HD-MEA chip inside an incubator; the chip's switch matrix routes electrodes to 1,024 readout channels and 32 stimulation buffers; the PC runs DishServer, which closes the loop. (Schematic; not to scale.)*

### 1.2 High-density MEA architecture: the CMOS switch matrix

The defining architectural feature of the MaxWell chip is that **the electrodes do not have dedicated amplifiers underneath them.** Instead, a programmable **switch matrix** routes a chosen subset of electrodes to a smaller number of shared readout and stimulation units at the periphery of the array [2]. Routing is not unbounded: it is subject to the available readout/stimulation channels, the switch-matrix resources (switches, SRAM cells, routing tracks), and spatial-configuration constraints.

Key architectural facts from the platform paper [M]:

- Beneath each platinum electrode sit **two SRAM cells and switches** that can (i) connect the electrode to one of 12 metal tracks and (ii) join two tracks together.
- The array contains a matrix of **86,000 switches controlled by 59,000 SRAM cells** [M].
- Routing wires average **420 um** in length; each wire connects through switches to at least four other wires, so routing options grow combinatorially. One electrode has at least 256 distinct routing options through a 1680 um (4-wire) path [M].
- The array can be **reconfigured within milliseconds**. A custom software algorithm (integer linear programming, formulated as a max-flow min-cost problem) computes routing paths and sets the state of all 86,000 switches, then downloads the configuration over the chip's serial interface [M].
- Up to **23 x 23 (529) contiguous electrodes** (a 402 x 402 um block, about 0.16 mm^2) at arbitrary positions can be connected to readout channels simultaneously, and multiple such blocks can be selected at once [M].

**Why this matters.** This architecture decouples the electrode pitch from the area needed for amplifier circuitry, and decouples the number of readout/stimulation channels from the number of electrodes. That is what allows 26,400 densely packed electrodes to share 1,024 low-noise readout channels and 32 stimulation buffers [2].

**Software analogy.** The switch matrix is like a large crossbar switch fabric or a programmable patch panel: many endpoints (electrodes) can be dynamically connected to a smaller number of trunks (readout/stim channels) by re-writing a routing table (the SRAM/switch state).

**Where the analogy breaks.** The "routing table" is analog-adjacent hardware state reconfigured at millisecond timescales, the endpoints are physical electrodes in contact with living tissue, and the same fabric carries both inbound (recorded) and outbound (stimulation) signals with strict charge-safety constraints. There is no packet-switched protocol in the software sense at this layer.

### 1.3 Electrode geometry, material, and density

| Parameter | Value | Source |
|---|---|---|
| Electrode material | Platinum, with Pt-black coating to lower impedance | [D], [M], [V] |
| Number of electrodes | 26,400 (DishBrain paper describes "~26,000 ... over an 8 mm^2") | [D], [M] |
| Electrode density | 3,265 electrodes/mm^2 | [M], [V] |
| Center-to-center pitch | 17.5 um | [D], [M], [V] |
| Active sensing area | 3.85 x 2.10 mm^2 (about 8.09 mm^2) | [M], [V] |
| Electrode dimensions | **Varies by chip generation, see note** | [M], [V] |

**Note on electrode dimensions (flagged discrepancy).** The published electrode size is not consistent across sources, because the chip changed between generations:

- Müller et al. 2015 [M] describe **9.3 x 5.45 um^2** platinum electrodes.
- The 2025 vendor documentation [V] lists MaxOne electrodes at **8.75 x 12.00 um** (electrode area 105 um^2), and MaxOne+ electrodes at 11.50 x 11.50 um.
- The DishBrain paper [D] does not state electrode dimensions.

The exact electrode geometry of the specific 2022-era chip DishBrain used is therefore **[U]**. What is safe to say: the electrodes were micrometre-scale platinum sites on a 17.5 um pitch, small enough that a single neuron's extracellular field is picked up by several neighboring electrodes [M].

### 1.4 Available versus simultaneously usable electrodes

This is the single most important architectural ratio in DishBrain, and it is easy to misread. The chip has far more electrodes than channels:

```
26,400 electrodes  --(switch matrix)-->  1,024 recorded channels  -->  8 stimulation electrodes used
   [D][M]                                    [D][M]                        [D]
```

| Stage | Count | Source |
|---|---|---|
| Electrodes on the chip | 26,400 | [D], [M] |
| Electrodes routable to readout | subsets, via switch matrix, subject to channel count, switch-matrix resources and spatial-configuration constraints | [M], [V] |
| Simultaneously recorded channels | **1,024** (DishBrain); current vendor spec lists **1,020** | [D], [M] vs [V] |
| Stimulation buffers on chip | **32** (theoretically available) | [M], [V] |
| Stimulation electrodes actually used in DishBrain | **8** (individually controlled, for sensory input) | [D] |

Two points deserve emphasis:

- **Recording:** DishBrain recorded from **1,024 of the 26,400 electrodes at once** [D]. The current vendor documentation lists **1,020** parallel recording channels [V]; the small discrepancy (1,024 vs 1,020) is flagged in Section 10 and is likely a generation or rounding difference [I].
- **Stimulation:** although the chip provides **32 stimulation buffers** [M][V], DishBrain could only route **8 individually controlled stimulation electrodes** for its sensory input. The paper explains that routing 32 electrodes through independent stimulation units was not practical, "especially if these electrodes were spatially proximate," so the sensory input was limited to 8 electrodes chosen to satisfy the desired spatial configuration [D].

**Software analogy.** Think of 26,400 file descriptors but only 1,024 can be held open at once, and only 8 writable handles were actually used for output. The resource ceiling, not the total count, bounds what the experiment can do.

### 1.5 Recording channels

| Parameter | Value | Source |
|---|---|---|
| Simultaneous recording channels | 1,024 (DishBrain); 1,020 (current vendor) | [D], [M] vs [V] |
| Sampling rate | 20 kHz per channel (20,000 samples/s) | [D], [M], [V] |
| ADC resolution | 10-bit, on-chip | [M], [V] |
| Programmable gain | up to 78 dB (3 amplification stages) | [M], [V] |
| Input-referred noise (AP band 300 Hz-10 kHz) | 2.4 uV rms | [M] |
| Typical chip noise | 3.3 uV rms (MaxOne), 2.2 uV rms (MaxOne+) | [V] |
| First-stage input capacitance | 1.4 pF (AC coupling, blocks offset/drift) | [M] |
| Data integrity | CRC checksum on each data packet | [M] |

The readout chain per channel: electrode -> AC-coupled first stage (1.4 pF) -> digitally-assisted offset compensation -> anti-aliasing low-pass filtering -> programmable gain (up to 78 dB) -> 10-bit ADC at 20 kHz -> digital multiplexing off-chip with CRC protection [M]. Digitizing on-chip and sending digital codes off-chip makes the link resistant to interference from nearby equipment and incubators [M].

### 1.6 Stimulation channels

| Parameter | Value | Source |
|---|---|---|
| Stimulation buffers | 32, placed at left and right sides of the sensing area | [M], [V] |
| Assignability | any buffer can be connected to any electrode; electrodes can be ganged into patches | [M], [V] |
| Waveform control | arbitrary voltage- or current-controlled waveforms | [M] |
| DACs | 3 DACs can provide independent waveforms; alternatively DAC voltages held fixed and switched per-buffer for 32 independent waveforms with arbitrary phase timing but fixed amplitude | [M] |
| Maximum load | drives up to 11 nF; rise time < 50 us measured for a 2.5 V step test condition (~200-500 Pt-bright or 5-20 Pt-black electrodes); the 2.5 V step is a rise-time test specification, not an established maximum stimulation voltage | [M] |
| Current mode | up to 50 uA, 2 nA resolution | [M] |
| Max voltage stimulation | +/- 1.0 V (current vendor spec) | [V] |
| Used in DishBrain | 8 electrodes for sensory input; predictable feedback delivered across all 8 simultaneously | [D] |

**Simultaneous record-and-stimulate.** A key platform capability is that stimulation and recording happen at the same time: the 32 stimulation buffers can be assigned to electrodes "while simultaneously recording activity from both nearby and distant neurons" [V]. This is what makes a closed loop physically possible, and it is reconstructed in Section 5.

### 1.7 Supporting electronic and environmental components

| Component | Detail | Source |
|---|---|---|
| MaxOne Recording Unit | 150 x 95 x 25 mm, 0.36 kg; holds the chip; incubator-friendly | [V] |
| MaxOne Hub | 185 x 280 x 90 mm, 0.84 kg; supplies power to the recording unit over Ethernet; bridges to the PC | [V] |
| Power | Hub output 12 V / 3 A (36 W); device input 12 V / 3 A | [V] |
| Network | Ethernet: Hub <-> Recording Unit (System Port) and Hub <-> PC (PC LAN); manual IP 12.0.0.1, netmask 255.255.255.0 | [V] |
| Auxiliary I/O | Aux I/O (HDMI mini), D0 Ext (digital sync, LEMO), RefEl (reference electrode, LEMO), GND (banana) | [V] |
| On-chip temperature sensor | Pt thermistor measures chip-surface temperature during experiments | [M] |
| Environment | Incubator at 36 C, 5% CO2, 5% O2, ~80% humidity (DishBrain); platform paper used 36.5 C, 5% CO2 | [D], [M] |
| Chip packaging | Chip bonded to custom PCB, bond-wires/PCB tracks encapsulated in biocompatible epoxy; stable for months of culturing | [M] |

**Safety note.** The vendor user guide warns not to supply inputs beyond the maximum voltage (3.3 V) to potential damage to the device [V]. This is a hardware operating limit distinct from the stimulation amplitude limits.

---

## 2. The biological-hardware interface

This section explains how living neurons actually connect to, are recorded by, and are stimulated through the electrode field.

### 2.1 How the culture interfaces with the electrodes

**[D]** The culture is grown directly on the chip. Preparation follows the standard dissociated-culture workflow:

1. The MEA (and chambered glass slides) are coated with **polyethyleneimine (PEI)** in borate buffer for primary cells, or **poly-D-lysine (PDL)** for iPSC-derived cells, then coated with **10 ug/ml mouse laminin** (primary) or **10 ug/ml human 521 laminin** (iPSC) to promote adhesion.
2. Cells are plated (about 800,000 primary mouse cells, or about 10^6 hiPSC-derived cells, per MEA) and allowed about one hour to adhere before the well is flooded with medium.
3. The culture matures in the incubator and grows across the electrode field.

Scanning electron microscopy of cultures maintained for more than 3 months showed **densely interconnected dendritic networks spanning the MEA area**, with neurons forming large connected clusters rather than following the electrode topography [D]. So the biological interface is a living monolayer physically sitting on, and neurite-connected across, the electrode array.

**Software analogy.** The electrodes are like a set of contact pads under a self-assembling circuit board: the "circuitry" (neurites and synapses) grows itself onto the pads and wires things together over days.

**Where the analogy breaks.** The wiring is biological, stochastic, activity-dependent, and changes over time; it is not manufactured. The same pads that read signals also inject current into living tissue, with charge-safety constraints no PCB has.

### 2.2 Extracellular electrical recording

**[M][D]** Recording is **extracellular**: electrodes outside the cell measure the voltage fluctuations produced by ionic currents of nearby neurons, not the membrane potential itself.

- A single neuron's extracellular field can be measured **up to tens of micrometers** from the soma; because electrodes are densely spaced (17.5 um pitch), **multiple electrodes usually record the field of one neuron** [M].
- **Somatic action potentials** produce signals of **hundreds of microvolts**; **axonal signals** are much smaller, on the order of a **few microvolts**, often near the noise floor [M].
- With noise around 2.4 uV rms [M], somatic spikes are comfortably above the noise floor, while axonal signals require spatial/temporal averaging to detect [M].

DishBrain did **not** perform spike sorting to identify individual neurons during gameplay. It read **aggregate population activity** over predefined electrode regions (Section 6). This is a deliberate design choice, discussed in Section 2.7.

### 2.3 Electrical stimulation of neurons

**[M][D]** Stimulation works by injecting charge through an electrode to depolarize (or hyperpolarize) nearby neural tissue until action potentials fire. The platform paper demonstrates this concretely: stimulating an axonal segment with **biphasic, first-positive-then-negative voltage pulses of 200 us per phase and +/- 400 mV amplitude** reliably elicited time-locked action potentials, which then propagated along the axon at about **0.74 m/s** (consistent with unmyelinated axons) [M].

DishBrain's stimulation amplitudes were much lower in the experimental protocol (75 mV sensory, 150 mV unpredictable feedback; Section 4), but the mechanism is the same: a voltage pulse through the electrode drives current through the tissue between the electrode and the return, changing membrane potentials of neurons in the vicinity.

### 2.4 Spatial selectivity

**[M][V]** The vendor positions the small electrodes (11.5 x 11.5 um on MaxOne+, 8.75 x 12.00 um on MaxOne) and high density as enabling "highly selective activation near the target neuron" and stimulation at "subcellular resolution" [V]. The platform paper shows stimulation can be spatially confined enough to track an action potential as it travels down a single axon's branches [M].

**[D]** However, in DishBrain the stimulation was **not** used to target single neurons. The 8 sensory electrodes activate **populations** of nearby neurons, and the paper is explicit that it was "not possible to distinguish, in real time, between stimulation of neuronal somatic or dendritic domains" and that both were likely stimulated [D]. So spatial selectivity at the single-cell level is a hardware capability [M][V], but DishBrain operated at the population level [D].

### 2.5 Signal propagation

**[M]** Because electrodes are dense and low-noise, propagating activity is observable: the platform paper tracks an action potential over more than 1.5 mm of axon, measuring conduction velocities of 0.4-0.9 m/s along different branches [M]. This is the hardware basis for reading "signals traveling across the array."

**[D]** At the network level, DishBrain measured **functional connectivity** between the sensory and motor electrode regions using cross-correlations of firing in 100 ms bins, and found these correlations strengthened during gameplay [D]. So propagation was observed both at the sub-cellular (axon) level [M] and the region-to-region (network) level [D].

### 2.6 Electrode impedance

**[M]** Electrode impedance was characterized on the platform chip:

- Bright platinum electrodes: capacitance **45.0 +/- 10 pF** (at 1 kHz, approximately capacitive).
- Pt-black electrodes: capacitance **2.0 +/- 0.26 nF** at 1 kHz; after more than 5 months of culturing, shifted to **0.65 +/- 0.27 nF**.
- Impedance **did not measurably change over tens of thousands of stimulations**, and electrodes survived long-term culturing without degraded response.

**Why impedance matters.** Lower impedance (achieved by Pt-black or PEDOT coatings, which increase effective surface area) reduces thermal noise and allows safer, lower-voltage charge delivery. The DishBrain chip used Pt-black platinum [D][M]. Exact impedance values for the specific 2022 DishBrain chip are **[U]**; the values above are from the platform paper [M].

### 2.7 Limits on observing and influencing individual neurons

**[D][M]** Several hard limits shape what the interface can do:

- **Observing individual neurons is possible but not done in DishBrain.** The hardware can resolve single neurons (multiple electrodes per cell, spike-sorting demonstrated in the platform paper [M]), but DishBrain chose aggregate population readout [D]. Spike sorting in dense, synchronously bursting cultures is difficult because fields overlap [M].
- **Influencing individual neurons is not achieved.** Stimulation activates populations near the electrode, not a targeted cell [D]. There is no "write to neuron X."
- **No intracellular access.** Everything is extracellular; postsynaptic potentials are not directly measurable from extracellular recordings, so plasticity must be inferred from network-level changes [M]. DishBrain did exactly this, inferring plasticity from functional connectivity and entropy changes rather than measuring it molecularly [D].
- **Sensory and motor channels are coarse.** The entire "sensory world" was 8 stimulation electrodes and the "motor output" was 2 regions [D]. This is orders of magnitude below biological sensing bandwidth.

**The upshot.** DishBrain is a **population-level** interface: it reads the average activity of electrode regions and writes stimulation to electrode regions. The single-cell capabilities of the hardware [M] exist but were not the operating mode of the experiment [D].

---

## 3. Neural activity recording

This section reconstructs how the culture's electrical activity is captured, filtered, detected, and turned into numbers the software can use.

### 3.1 Recording mechanism

**[D][M]** The physical mechanism was described in Section 2.2: electrodes measure extracellular field potentials generated by nearby neurons. The acquisition pipeline that follows is:

```mermaid
flowchart LR
    N["Neuron fires<br/>extracellular field (uV)"] --> E["Pt-black electrode<br/>(1 of 1,024 routed)"]
    E --> AMP["Amplifier<br/>gain up to 78 dB"]
    AMP --> ADC["10-bit ADC<br/>20 kHz per channel"]
    ADC --> PKT["Digital packet<br/>CRC protected"]
    PKT --> DS["DishServer<br/>IIR filter + spike detection"]
    DS --> COUNT["Spike counts<br/>10 ms bins"]
    COUNT --> CTRL["Paddle control<br/>(motor regions)"]
```

*Figure 2. Recording data flow. Extracellular fields are amplified, digitized at 20 kHz, streamed to DishServer, filtered and thresholded into spike detections, then counted in 10 ms bins to drive the game.*

Each of the 1,024 recorded channels runs this chain in parallel. Digitization happens on-chip, and digital codes are multiplexed off-chip with CRC protection, which makes the link resistant to interference [M].

### 3.2 Sampling rate

**[D][M][V]** The sampling rate is **20 kHz per channel** (20,000 samples per second), i.e. one sample every **50 microseconds**. DishBrain's stimulation sequencer is updated once per sample, also at 20 kHz [D]. Spike counts are accumulated over **10 ms windows (200 samples)**, and the Pong game is updated on the same 10 ms cadence [D].

### 3.3 Signal filtering

Two filtering pipelines appear in the sources, and it is important not to conflate them:

| Pipeline | Purpose | Filtering | Source |
|---|---|---|---|
| DishServer online spike detection | Real-time spike counting during gameplay | 2nd-order high-pass Bessel (100 Hz cutoff) -> absolute value -> 1st-order low-pass Bessel (1 Hz cutoff) -> threshold proportional to the smoothed absolute value | [D] |
| MaxLab Live daily assay ("checkerboard") | Maturation monitoring before gameplay | 300 Hz high-pass filter, gain 512x | [D] |
| Platform-paper offline spike sorting | Single-neuron identification (NOT used online by DishBrain) | 300-2500 Hz band-pass | [M] |

DishBrain's online detector is an **envelope-based threshold detector**: it high-passes the signal to isolate the fast spike component, takes the absolute value, smooths it with a low-pass filter to produce a slowly varying envelope, and flags a spike when the raw signal exceeds a threshold proportional to that envelope [D]. It is not a waveform-template matcher; it simply counts threshold crossings per channel.

### 3.4 Spike detection and thresholds

**[D]** Detection thresholds reported across the sources:

| Context | Threshold rule | Source |
|---|---|---|
| DishServer online detection | Threshold proportional to the smoothed absolute-value envelope | [D] |
| MaxLab Live daily assay | Signal 6 standard deviations above background noise | [D] |
| Platform-paper offline sorting | Negative peak crossing 4.5x the noise standard deviation | [M] |
| DishBrain "exclusive activity" analysis | Above-noise events defined as amplitude < -5 uV | [D] |

The DishServer threshold is adaptive (it tracks the smoothed envelope) rather than a fixed voltage, which helps it cope with drifting background activity over a long session [D][I].

### 3.5 Temporal resolution

**[D]** The temporal resolution has three nested scales:

- **Sample level:** 50 us (20 kHz). This is the finest timing granularity and the cadence at which the stimulation sequencer runs.
- **Spike-count bin:** 10 ms. Spike detections are summed over 10 ms windows, and this is also the game-update rate.
- **Analysis bin:** 100 ms. Functional connectivity (cross-correlations) and entropy analyses use 100 ms bins [D].

So the hardware can resolve events at 50 us, but the closed-loop control signal (paddle position) is updated every 10 ms, and the strongest analytical observations are made at 100 ms granularity.

### 3.6 Data acquisition

**[D][M]**

- **Spikes** are optionally recorded to **binary files** [D].
- **Raw voltage samples** are optionally recorded "as-is" for later analysis [D].
- **Data volume:** the published figure is about **1.4 GB per minute** of raw data when reading 1,024 channels at 20 kHz [M]. This is a *reported* data volume, not a derived specification, and it is why DishBrain records spikes by default and treats raw samples as optional [D][I].
- **Nominal throughput (hypothetical calculation, not the documented DishBrain format).** Raw data volume depends on channel count, sampling frequency, sample representation, packing, metadata and storage format. As an example with explicit assumptions - 1,024 recording channels, 20 kHz sampling, 16-bit samples, uncompressed, no metadata, decimal GB:

  1,024 x 20,000 x 2 bytes = 40,960,000 bytes/s = 40.96 MB/s = 2.4576 GB/min = ~2.289 GiB/min (GB = 10^9 bytes; GiB = 2^30 bytes).

  This describes a hypothetical uncompressed 16-bit stream and is **not** necessarily the actual DishBrain data format. The reported ~1.4 GB/min differs from this nominal figure; candidate sources of difference include the 10-bit ADC resolution and how samples were packed, compression, metadata overhead, and the actual recording configuration. None of these mechanisms is documented as having been used, and the actual sample representation and storage encoding remain **[U]**: they must not be inferred from the reported data volume alone.
- **Integrity:** each data packet carries a CRC checksum to detect corruption [M].
- **Deposited data:** raw data and analysis code are publicly archived (GitLab and OSF) [D].

### 3.7 Recording and interaction latency

**[D]** The published latency figures:

| Stage | Latency | Source |
|---|---|---|
| Packet processing (low-level C code) | typically < 50 us | [D] |
| Spike-to-stimulus (end-to-end closed loop) | approximately 5 ms | [D] |

The paper is explicit that the ~5 ms spike-to-stimulus delay is "the substantive delay due to **inflexible hardware buffering built into MaxOne hardware**" [D]. In other words, the bottleneck is not the software but the fixed buffering inside the acquisition hardware. This is a key constraint on how fast the loop can close (Section 5).

Caution: the ~5 ms figure is the latency the researchers report for their measured spike-to-stimulus path. It is not a bound for every possible game-mediated feedback path, and the paper publishes no worst-case latency guarantee (Section 5.6).

**[U]** DishBrain does not publish a per-spike waveform extraction (e.g., a fixed window of samples saved around each detected spike). The CL1 platform documents such a feature, but that is a different system [C] and must not be attributed to DishBrain.

### 3.8 Noise handling

**[D]** Noise and artifact handling in DishBrain:

- **Stimulation-artifact blinding** (the main mechanism): the final protocol blinds the readout of motor activity when a stimulation command is sent, for a configurable number of samples. The paper also describes a channel-level mechanism (all 1,024 channels ignored after certain events); the relationship between the two descriptions is unresolved (Section 5.2).
- **Initialization noise:** the first 10 seconds of each session are excluded from analysis because "the system generated substantial noise while initialising" [D].
- **Adaptive thresholds:** the 6-sigma (assay) and envelope-proportional (online) thresholds track background noise rather than using a fixed voltage [D].
- **CRC protection** of streamed packets guards against corruption [M].

---

## 4. Electrical stimulation

This section reconstructs how stimulation is generated and what the published parameters were. A recurring theme is the separation of **experimental settings** (what DishBrain used, [D]) from **hardware capability** (what the chip supports, [M][V]).

### 4.1 Stimulation waveform characteristics

**[D]** DishBrain's stimulation waveform is described as "a **short square bi-phasic pulse** that is a positive voltage, then a negative voltage." A digital-to-analog converter (DAC) on the MEA reads and applies this pulse sequence to the chosen electrode.

There is a sign-convention subtlety worth recording: the paper notes that "DishBrain uses a **negative DAC value first** because this corresponds to a **positive voltage** in the MaxWell API" [D]. So the physical pulse delivered to the tissue is positive-then-negative, but the API-level DAC command is sign-inverted relative to that.

**[M]** At the platform level, the 32 stimulation buffers can produce "arbitrary voltage or current-controlled stimulation waveforms." Three DACs can be programmed for independent waveforms; alternatively, DAC voltages can be held fixed and switched into each buffer, giving 32 stimulation units independent waveforms with arbitrary phase timing but fixed amplitude [M].

### 4.2 Amplitude and polarity

**Experimental settings [D]:**

| Stimulus type | Amplitude | Polarity |
|---|---|---|
| Sensory (ball position) | 75 mV | Biphasic, positive then negative |
| Predictable feedback (after a hit) | 75 mV | Biphasic, positive then negative |
| Unpredictable feedback (after a miss) | 150 mV | Biphasic, positive then negative |

**Hardware capability and platform examples:**

| Parameter | Value | Source |
|---|---|---|
| Platform demonstration amplitude | +/- 400 mV (axonal stimulation) | [M] |
| Max voltage stimulation (current vendor spec) | +/- 1.0 V | [V] |
| Buffer rise-time spec | < 50 us for a 2.5 V step (a rise-time test condition, not an established maximum stimulation voltage) | [M] |

**Flagged discrepancy.** The DishBrain pilot studies report that "cells survived testing administration of stimulation **up to 3000 mV** for up to one hour" [D]. This exceeds the current vendor maximum of +/- 1.0 V [V]. (The platform paper's 2.5 V step is a rise-time *test specification*, not an established maximum stimulation voltage [M], so it does not directly bound this claim.) Possible explanations include a DAC-command value being reported rather than the delivered output voltage, a different hardware range in the 2022 era, or a units error. The published sources do not resolve this, so it is listed as an open technical question in Section 10. It is **not** silently reconciled here, and the reported value must not be read as a verified safe stimulation level.

### 4.3 Pulse width

**[U]** The DishBrain paper does **not** state the pulse width of its "short square bi-phasic pulse." This is a genuine gap in the published record.

For context only (not DishBrain values):

- The platform paper's stimulation demonstration used **200 us per phase** [M].
- The CL1 platform (a different system) specifies pulse widths in multiples of 20 us [C].

### 4.4 Stimulation frequency

**[D]** Frequencies used in the experimental protocol:

| Stimulus | Frequency |
|---|---|
| Sensory (rate-coded ball distance) | 4 Hz (ball far from paddle) rising linearly to 40 Hz (ball at paddle wall) |
| Unpredictable feedback | 5 Hz |
| Predictable feedback | 100 Hz |

### 4.5 Pulse trains

**[D]** The published pulse-train structures:

- **Predictable feedback:** 100 Hz delivered for **100 ms**, across all 8 stimulation electrodes **simultaneously**, at the instant of a successful hit. This briefly interrupts the regular sensory stimulation.
- **Unpredictable feedback:** 5 Hz delivered for **4 seconds** at random sites and random timescales across the 8 input electrodes, followed by a configurable **4-second rest period** before the next rally.
- **Sensory stimulation:** continuous place-and-rate coding throughout the rally (Section 4.8).

### 4.6 Charge balancing

**[D] and general principle.** DishBrain's pulses are **biphasic** (a positive phase followed by a negative phase). A biphasic waveform is **not automatically charge-balanced**. Charge balance depends on the charge integrated over the complete stimulation waveform:

```
Q_net = ∫ I(t) dt (integrated over the full waveform)
```

which is approximately zero for an ideally charge-balanced waveform. DishBrain's stimulation was voltage-controlled through the on-chip DAC, so the charge actually injected in each phase depends on the electrode impedance, the pulse duration, and the electrochemical properties of the electrode-tissue interface. Equal positive and negative voltage amplitudes therefore do not guarantee equal and opposite charge: **voltage symmetry alone does not establish charge balance.**

The available sources describe the waveform shape (biphasic, positive then negative) but report **no pulse widths, measured currents, or injected-charge values** for the DishBrain protocol [U]. It therefore cannot be established from the published record whether DishBrain's stimulation was experimentally verified charge-balanced; what is established is only that it used a biphasic waveform of the kind normally *intended* to be charge-balanced. Intended charge balancing and experimentally verified charge balance are different claims. Charge balance matters because net charge injection at the electrode-tissue interface causes electrochemical damage to electrodes and tissue [Cogan, 2008]; the biphasic waveform is the standard way to satisfy this requirement in principle.

### 4.7 Electrode selection

**[D]** DishBrain used **8 individually controlled stimulation electrodes** for sensory input. The paper explains that although 32 stimulation buffers are theoretically available [M], routing 32 electrodes through independent stimulation units was not practical, particularly for spatially proximate electrodes, so the input was limited to 8 electrodes satisfying the desired spatial configuration.

- **Predictable feedback** activates all 8 electrodes simultaneously.
- **Unpredictable feedback** activates random sites among the 8 at random timescales.
- **Sensory coding** activates a subset of the 8 according to ball position (place code) and rate (frequency).

**[M][V]** The hardware capability is more flexible: any of the 32 buffers can be assigned to an electrode, and electrodes can be ganged into patches. This routing is subject to the available channels, switch-matrix resources and spatial-configuration constraints - as DishBrain itself found, routing spatially proximate electrodes through independent stimulation units was not practical [D]. DishBrain did not exploit the full flexibility.

### 4.8 Spatial and temporal stimulation patterns

**[D]** DishBrain encoded information into stimulation using two combined schemes:

- **Place coding:** *which* of the 8 electrodes is stimulated encodes the ball's position relative to the paddle, giving a "coarse, yet topographically consistent" spatial map.
- **Rate coding:** *how fast* the electrodes are stimulated (4-40 Hz) encodes the ball-to-paddle distance.

The paper notes this combined place-plus-rate encoding is conceptually similar to the rodent barrel cortex. So the "sensory world" presented to the culture is a low-dimensional, electrically encoded representation of a 2D game state.

### 4.9 Hardware and biological operating limits

**Hardware limits:**

| Limit | Value | Source |
|---|---|---|
| Stimulation buffers available | 32 | [M], [V] |
| Max voltage stimulation (current vendor) | +/- 1.0 V | [V] |
| Max device input voltage (protection) | 3.3 V | [V] |
| Stimulation electrodes used by DishBrain | 8 | [D] |

**Biological limits observed in the original DishBrain preparation [D]:**

- In the original DishBrain setup, cells did **not tolerate testing sessions longer than about 1.5 hours**. This is a limitation of that particular experimental preparation and operating setup; it must not be generalized into a fundamental limit of neuronal cultures or of biological computing platforms. Culture lifespan (days to months, Section 2.1) is distinct from continuous experimental operating duration.
- The paper attributes the session limit to increased temperature in the culture wells during activity, leading to increased evaporation and changes in osmolarity. These are the authors' **proposed explanations** for the observed limit, not independently established causes.
- The pilot studies report that cells **survived stimulation up to 3000 mV for up to one hour** (the flagged value from Section 4.2) without significant lasting changes to spontaneous activity, though this created excess noise in recordings during the stimulation period. This figure remains **unresolved** (Section 10): it is the numerical value reported by the publication. It is not a documented hardware output capability (the current vendor maximum is +/- 1.0 V [V]), it is not a parameter used in the gameplay protocol (75-150 mV, Section 4.2), and it must not be presented as a verified safe stimulation level or a recommended operating parameter.
- The operational limits of the commercial CL1 platform are **not** inferred from DishBrain; CL1-specific operational constraints are deferred to Research Task 07.

Within the original DishBrain setup, these observations mean intensive stimulation must be scheduled in short bouts with recovery time, which constrains any closed-loop training protocol.

### 4.10 Experimental settings versus hardware capability (summary table)

| Parameter | DishBrain experimental setting [D] | Hardware capability [M]/[V] |
|---|---|---|
| Waveform | Short square biphasic, positive then negative | Arbitrary voltage or current waveforms |
| Amplitude | 75 mV (sensory/predictable), 150 mV (unpredictable) | Up to +/- 1.0 V (vendor); +/- 400 mV demonstrated |
| Pulse width | Not published [U] | 200 us/phase demonstrated (platform) |
| Frequency | 4-40 Hz (sensory), 5 Hz (unpredictable), 100 Hz (predictable) | Programmable; sequencer runs at 20 kHz |
| Electrodes stimulated | 8 | Any of 26,400 via 32 buffers |
| Charge balance | Biphasic waveform; charge balance not verified in the published sources (Section 4.6) [D][U] | Voltage or current mode, programmable |

---

## 5. Simultaneous stimulation and recording

The defining difficulty of a closed-loop biological interface is that the stimulation artifact is orders of magnitude larger than the neural signal, and the two share the same electrodes and the same time window. This section reconstructs how DishBrain handled that.

### 5.1 The stimulation artifact problem

**[D][I]** A stimulation pulse (75-150 mV) is thousands of times larger than the extracellular neural signals being recorded (microvolts). When a pulse is delivered, it couples directly into the recording electrodes and produces a large transient artifact. If left unhandled, this artifact would be misdetected as neural spiking, which would corrupt both the control signal (paddle movement) and any measurement of the culture's response. Any simultaneous record-and-stimulate system must therefore suppress or blank the artifact.

### 5.2 Artifact rejection and blanking in DishBrain

**[D]** DishBrain used **blinding** (selectively ignoring the readout around stimulation events). Two schemes are described:

1. **Consensus blinding (early, abandoned).** All signals were blinded when more than 15 simultaneous large (>75 mV) spikes were detected. On investigation, this was found to fail, particularly at higher and variable frequencies of sensory stimulation.
2. **Command-count blinding (final, robust).** The readout of **all motor activity** was blinded **whenever a command was sent to generate any form of stimulation**. This was found to be significantly more robust than consensus blinding and allowed the team to increase the density and variability of sensory stimulation.

The paper also describes the general blinding mechanism: "to prevent DAC stimulation from being interpreted as neuron activity, **all 1024 channels are ignored for a configurable number of samples**, after either detecting anomalous activity directly, or after **receiving acknowledgement from the MEA that a DAC command has been executed**" [D].

**Ambiguity between the two descriptions (unresolved).** The paper contains both descriptions above, and the available sources do not establish their exact relationship. The channel-level description (all 1,024 channels ignored for a configurable number of samples, triggered by anomalous activity or by MEA acknowledgement of a DAC command) and the final-protocol description (motor activity readout blinded when a stimulation command is sent) may describe the same mechanism at different levels of detail, or two mechanisms operating together. What the published record does **not** establish:

- Whether raw acquisition and spike detection on the sensory channels continued uninterrupted during the blinding window, or were also suppressed.
- At which pipeline stages blinding applies: raw signal acquisition, spike detection, and the motor decoder's consumption of detected spikes are distinct stages.
- The difference between **command transmission**, **command acknowledgement** (the MEA reporting that a DAC command has been executed), and **actual stimulation delivery**: the blinding trigger is tied to command send and/or acknowledgement, not to verified pulse delivery.
- The duration of the blinding window ("configurable"; the value used is not published).

No mechanism is proposed here to reconcile the descriptions; the ambiguity is recorded as an unresolved implementation detail (Section 10).

### 5.3 Recording interruptions

**[D][I]** Blinding creates deliberate dead time in the recording:

- During and shortly after each stimulation command, motor-region readout is ignored, so the paddle is **not** driven by artifact. This protects the control signal.
- The predictable-feedback stimulus "replaced other sensory information for the 100 ms period," so during a successful hit the regular sensory stimulation is briefly interrupted.
- Command-count blinding, as described, blinds the **motor activity readout** when stimulation commands are sent. What happens to the **sensory channels** during the same window is not established: the paper's other description says all 1,024 channels are ignored for a configurable number of samples after certain events (Section 5.2). Whether sensory-channel recording, spike detection, or the consumption of detected spikes continued during the blinding window is therefore **[U]**. The earlier inference that sensory recording continued uninterrupted is withdrawn as insufficiently supported.

### 5.4 Synchronization

**[D]** Several synchronization mechanisms keep the loop coherent:

- The **stimulation sequencer is updated 20,000 times per second**, once every time a sample is received from the MEA. So stimulation planning is locked to the sampling clock.
- DishServer can receive an **acknowledgement from the MEA that a DAC command has been executed**, and uses it (with anomalous-activity detection) to time the blinding window.
- Blinding around stimulation commands is intended to prevent the DAC output from being double-counted as neural activity; whether it suppresses spike detection on all 1,024 channels or only the motor readout is not established (Section 5.2).

### 5.5 Timing constraints

**[D]** The published timing numbers, with each quantity defined separately:

| Quantity | Value | Definition | Source |
|---|---|---|---|
| Sampling interval | 50 us per sample (20 kHz) | Cadence of ADC samples; also the cadence at which the stimulation sequencer is updated | [D] |
| Spike-integration window (spike-count bin) | 10 ms | Window over which spike detections are summed before being passed to the game | [D] |
| Game-update interval | 10 ms | Cadence at which the Pong world/paddle is updated (same 10 ms cadence as the spike-count bin) | [D] |
| Packet-processing latency | < 50 us | Low-level C processing time per received data packet (microseconds, not milliseconds) | [D] |
| Spike-to-stimulus latency | ~5 ms, attributed to MaxOne hardware buffering | Reported for the measured closed-loop path; not a bound for every possible feedback path | [D] |

### 5.6 End-to-end latency

**[D]** The only end-to-end figure the paper reports is the **spike-to-stimulus latency of approximately 5 ms**, attributed to "inflexible hardware buffering built into MaxOne hardware" [D]. The low-level packet processing is fast (< 50 us), so on the reported path the bottleneck is the fixed buffering inside the acquisition hardware, not the DishServer software. Two cautions apply:

- The ~5 ms is the latency reported by the researchers for their measured spike-to-stimulus path. It must not automatically be interpreted as the latency of every possible game-mediated feedback path (paths that route through game events have their own timing, and the 100 ms predictable-feedback and 4 s unpredictable-feedback stimulus durations are protocol durations, not latencies).
- The paper publishes no worst-case latency bound, no jitter guarantee, and no per-stage latency budget beyond the figures in Section 5.5.

**[I] The complete game-mediated feedback latency cannot be reliably reconstructed from the available evidence.** The 10 ms game-update interval and the ~5 ms spike-to-stimulus figure cannot simply be added together: the relationship between the measured path and the potentially overlapping processing stages of the loop has not been established. Even under a simplified additive model, the waiting time until the next game tick would vary between approximately 0 and 10 ms, depending on where within the 10 ms integration window a spike is detected. The individually reported timing quantities (Section 5.5) are therefore preserved as reported, and no composite end-to-end figure is given. The actual latency of a given feedback path may depend on:

- the position of a detected spike within the 10 ms integration window (a spike detected early in the window waits longer for the next game update),
- asynchronous execution of the software components,
- hardware buffering beyond the reported fixed component,
- stimulation scheduling and sequencer state,
- communication and processing delays not itemized in the published figures.

### 5.7 The closed loop, drawn

```mermaid
sequenceDiagram
    participant N as Neuronal culture
    participant MEA as MaxOne MEA hardware
    participant DS as DishServer software
    participant G as Pong simulation

    MEA->>DS: Voltage samples (CRC-protected packets, 20 kHz)
    DS->>DS: IIR filter and spike detection
    DS->>G: Motor-region spike counts (10 ms bins)
    G->>G: Update paddle position
    alt Successful hit
        G->>DS: Predictable-feedback event
        DS->>MEA: Stim command 75 mV, 100 Hz, 100 ms, all 8 electrodes
        DS->>DS: Blind motor readout (command-count blinding)
    else Missed ball
        G->>DS: Unpredictable-feedback event
        DS->>MEA: Stim command 150 mV, 5 Hz, 4 s, random sites
        DS->>DS: Blind motor readout (command-count blinding)
    end
    MEA->>N: Biphasic stimulation pulse
    MEA-->>DS: DAC execution acknowledgment
```

*Figure 3. The DishBrain closed loop. Samples stream from the MEA to DishServer, spike counts drive the paddle, game events trigger stimulation commands, and the motor readout is blinded around each command (shown per the paper's final-protocol description; the relationship to the channel-level blinding description is unresolved, Section 5.2). (Timing per Section 5.5.)*

### 5.8 Limitations of real-time closed-loop interaction

**[D][I]**

- **Hardware buffering latency (~5 ms, reported for the measured spike-to-stimulus path)** is the dominant reported latency component; the software is not the bottleneck on that path. It is not a guarantee for every feedback path (Section 5.6).
- **Blinding dead time:** the motor readout is unavailable during and after each stimulation command, so the culture's response to a stimulus cannot be read from the motor regions during that window.
- **No clean simultaneous stim-and-record on one electrode:** stimulation artifacts force spatial separation of sensory (stimulation) and motor (readout) regions, and blinding around commands.
- **Coarse action space:** stimulation activates populations, not single neurons, so the "actions" available to the culture are low-dimensional.
- **Biological duty cycle:** in the original DishBrain preparation, cells tolerated only ~1.5-hour testing sessions, with heating/evaporation/osmolarity changes proposed as explanations (Section 4.9); continuous closed-loop operation must be interleaved with recovery. This is preparation-specific and is not a general platform limit.

---

## 6. Experimental electrode configuration

This section reconstructs how the 1,024 recorded electrodes were arranged into sensory and motor regions, and how those regions connected to the software.

### 6.1 The layout

**[D]** Of the chip's 26,400 electrodes, **1,024 were routed to readout channels** and divided into two functional groups:

```mermaid
flowchart TB
    R["1,024 routed electrodes"] --> S["626 sensory electrodes"]
    R --> M["398 motor electrodes<br/>(4 predefined regions)"]
    S --> S8["8 stimulation electrodes<br/>(individually controlled)"]
    S --> SR["Remaining sensory electrodes<br/>(recorded only)"]
    M --> M1["2 regions feed motor region 1<br/>(paddle up)"]
    M --> M2["2 regions feed motor region 2<br/>(paddle down)"]
```

*Figure 4. DishBrain electrode configuration (conceptual). 626 electrodes formed the sensory area (embedding the 8 stimulation electrodes); the remaining 398 formed four motor regions mapped to two paddle actions. Exact electrode coordinates are in Kagan et al. Figure 4D and were not recoverable as text [U]; the IEEE Spectrum figure caption places sensory input at the bottom and paddle output above [P].*

| Region | Electrode count | Role | Source |
|---|---|---|---|
| Sensory area | 626 | Receives stimulation (embeds the 8 stim electrodes); recorded | [D] |
| Motor regions | 398 (4 sub-regions) | Read out to move the paddle | [D] |
| Stimulation electrodes | 8 (within sensory area) | Deliver sensory and feedback pulses | [D] |

### 6.2 How the regions were selected and validated

**[D]** The configuration was not arbitrary; it was chosen and checked to avoid bias:

- **Motor-region configurations were compared across pilot studies** to verify that the motor-region setup did not introduce bias (i.e., paddle movement that merely tracked the ball position because of the input stimulation).
- A **counterbalanced split-motor configuration** was adopted: experimental cultures showed a higher hit-miss ratio (average rally length) on these configurations.
- **Media-only-filled MEAs** (no cells) used as controls showed **minimal bias**, confirming the layout itself did not manufacture performance.
- In pilot study 2, an **EXP3 multi-armed-bandit algorithm** adaptively selected among motor layouts. Configurations that would allow **lateral inhibition** were selected significantly more often than others, and **configuration 3** was chosen for all subsequent cultures.

### 6.3 How the regions connected to the software

**[D]** The mapping from electrodes to game actions:

- **Motor readout:** activity was measured over the two motor regions; **the region with higher activity moved the paddle** in the corresponding direction (motor region 1 = "up," motor region 2 = "down").
- **Gain normalization:** because cultures often have asymmetric spontaneous activity (which would otherwise drive the paddle constantly to one side), the paper describes a **gain function** that targets **20 Hz**: activity above 20 Hz was weighted by a correction factor greater than one, and activity below 20 Hz by a correction factor less than one, so that relative changes in each region influenced the paddle even when the regions had different baseline activity [D]. This description is reproduced as written by the authors. **Ambiguity:** if the correction factor is interpreted as a direct multiplier on the corresponding region's activity, the described weighting would *amplify* activity above 20 Hz and *attenuate* activity below it, which is the opposite of what a baseline-asymmetry correction would suggest. The precise normalization algorithm is therefore **[U]**: the published wording does not establish whether the factor multiplies activity directly, divides it, applies to a derived quantity (e.g., a ratio or a deviation from a baseline), or operates in some other way. The factors are not reversed here and no formula is proposed.
  - **Unresolved sub-questions.** (a) Whether the 20 Hz target refers to aggregate regional activity, average per-electrode activity, a running baseline, or another quantity is not established by the source. (b) Whether the gain is computed once (e.g., at calibration) and held fixed, or updated during gameplay, is not documented. (c) The paper states that no other filtering or machine-learning weights were applied, so "all learning was required to occur within the biological neural cultures" [D]. This establishes the absence of trainable machine-learning weights; it does **not** establish the absence of changing calibration parameters, adaptive thresholds, or other software-side state. A fixed algorithm can still carry fixed or adapting internal state.
- **Sensory input:** ball position was encoded onto the 8 stimulation electrodes via place coding (which electrode) and rate coding (4-40 Hz), driven by the stimulation sequencer.
- **Fixed layout implication:** because the sensory/motor layout is fixed and arbitrary relative to the cell distribution, the cultures "will need to adopt distinct firing patterns through self-organization" to control the paddle.

### 6.4 Configuration differences between experimental conditions

**[D]** The electrode configuration (which electrodes are sensory vs motor) was held constant, but the **stimulation/feedback protocol** differed across conditions:

| Condition | Sensory input | Feedback after a hit | Feedback after a miss | Loop type |
|---|---|---|---|---|
| Stimulus | Yes (place + rate) | Predictable: 75 mV, 100 Hz, 100 ms, all 8 electrodes | Unpredictable: 150 mV, 5 Hz, 4 s, random sites | Closed, outcome-contingent |
| Silent | Yes | None (withheld) | All stimulation withheld for the matching period, then restart | Closed, outcome-contingent (feedback by withholding) |
| No-feedback | Yes | None | None; ball continues bouncing (no restart) | No explicit outcome-contingent feedback; sensorimotor coupling may still exist |
| Rest | None | None | None (culture controls paddle but receives no sensory info) | Baseline |

The key experimental contrast must be stated precisely, consistent with the accepted Document 01:

- **Stimulus** and **Silent** both implement outcome-contingent closed-loop feedback that is indirectly dependent on neural activity through the game environment (neural activity -> motor decoding -> paddle movement -> game outcome -> feedback -> culture); the publication classifies both as closed-loop feedback systems. The difference between them is **feedback modality**, not whether feedback is contingent on neural activity: Stimulus communicates outcomes through additional electrical stimulation patterns, while Silent communicates unsuccessful outcomes by temporarily withholding stimulation and subsequently restarting the rally. Silent is therefore **not** a non-contingent condition.
- **No-feedback** lacks explicit outcome-contingent feedback, although sensorimotor coupling may still exist: the culture's own activity still moves the paddle and shapes the ball trajectory, even though no outcome-triggered feedback is delivered.
- Among the investigated feedback conditions, only **Stimulus** demonstrated statistically significant within-session improvement in average rally length. **Silent** nevertheless outperformed **No-feedback** at the later timepoint.
- These results support the effectiveness of the investigated Stimulus protocol, not the general necessity or sufficiency of contingency.

The electrode arrangement itself was the same across conditions; what differed was the feedback modality and whether outcome-contingent feedback was delivered.

### 6.5 What is not published about the configuration

**[U]** The exact spatial coordinates of the sensory and motor regions (the precise electrode layout, Kagan et al. Figure 4D) are contained in the paper's figures and supplementary materials, which were not recoverable as text in this research pass. The counts (626 sensory, 398 motor across 4 regions, 8 stimulation electrodes) and the functional mapping are published; the precise geometry is not reconstructable from the available text sources. Figure 4 above is therefore a **conceptual** diagram, not a to-scale replica.

---

## 7. Software-facing interface

This section explains how software talked to the recording and stimulation hardware, what interfaces are documented, and which details are not published.

### 7.1 How software communicated with the hardware

**[D]** The DishBrain software stack had two layers:

- **DishServer**, a custom low-latency, real-time MEA control system with online spike detection and recording. It "replaces and extends" the vendor's **MXWServer** (the MaxLab Live server). DishServer receives voltage readings from the MaxOne hardware, processes them, simulates the virtual environment (Pong), encodes the results as MaxOne electrode commands, and sends those commands back to the hardware, closing the loop [D].
- The team worked "closely with MaxWell Biosystems" to enable capabilities not available in the native vendor software. The existing vendor API was used **only for loading configurations**. Low-level code was written in **C** for minimal processing latency (packet processing typically < 50 us), and high-level code (configuration, game settings) was written in **Python** [D].

**[V]** The vendor side exposes an **API** described as providing "full control over stimulation and recording for the development of advanced feedback systems for neurocomputing applications," with "real-time access to raw data streams (C++)" and a "platform for customized processing and integration with external environments (Python)." The companion **MaxLab Live** software provides a Server and Scope component plus guided assays (ActivityScan, Network, AxonTracking, Stimulation) [V].

So the software-facing interface is: a vendor API/server for configuration and raw data access, plus DishServer's custom C/Python layer for the real-time closed loop.

### 7.2 Available data structures and interfaces (where documented)

**Documented for the platform [V][M]:**

- Real-time raw data streams (C++ API) and a Python integration layer.
- Custom stimulation selection and custom processing (e.g., filters).
- Data saving; external environment integration.
- Digital IO extension board (DigiPins) to synchronize external events with recordings via Python scripts (a vendor capability; not documented as used by DishBrain).

**Documented for DishBrain [D]:**

- Voltage samples streamed from the MEA to DishServer (CRC-protected packets).
- Spike detections (threshold crossings per channel), counted in 10 ms bins.
- Stimulation commands (DAC waveform sequences) sent to selected electrodes.
- Spikes recorded to binary files; raw samples optionally recorded.
- Public archives of raw data and analysis code (GitLab, OSF).

**Not documented [U]:** the internal data structures of DishServer, the exact schema of its binary spike files, and the command format it used to address electrodes and DAC waveforms.

### 7.3 Communication protocols (where documented)

| Link | Protocol / transport | Source |
|---|---|---|
| Hub <-> Recording Unit | Ethernet (System Port); power over the same cable | [V] |
| Hub <-> PC | Ethernet (PC LAN); manual IP 12.0.0.1, netmask 255.255.255.0 | [V] |
| Chip configuration download | Chip serial interface (switch-matrix configuration) | [M] |
| Sample streaming | Digital packets with CRC checksum | [M] |
| DishServer <-> MaxOne hardware | Packet-based, low-level C; **exact wire protocol not published** | [D], [U] |

### 7.4 Timing guarantees and constraints

**[D][M]** Published timing facts:

- Sampling and stimulation-sequencer rate: 20 kHz (50 us).
- Game tick / spike-count bin: 10 ms.
- Packet processing: < 50 us (microseconds).
- Spike-to-stimulus latency: ~5 ms as reported for the measured path (hardware buffering); not a guarantee for every feedback path (Section 5.6).
- Switch-matrix reconfiguration: within milliseconds.

**[U]** DishBrain does not publish formal jitter guarantees or a worst-case latency bound. (For contrast, the CL1 platform documents a 25 kHz control loop with explicit jitter detection and recovery [C]; that is a different system and must not be attributed to DishBrain.)

### 7.5 Details unavailable in published sources

**[U]** The following are not published and are listed so a reproducer knows what must be reverse-engineered or obtained from the vendors:

- The exact wire protocol between DishServer and the MaxOne hardware.
- The stimulation DAC resolution / bit depth (the ADC is 10-bit [M]; the DAC is not specified).
- The buffering architecture that produces the ~5 ms spike-to-stimulus delay.
- The amplifier gain used during gameplay (the 512x gain and 300 Hz high-pass were for the MaxLab checkerboard assay, not necessarily gameplay [D]).
- The stimulation pulse width (Section 4.3).
- The exact sensory/motor electrode coordinates (Section 6.5).
- The number of samples blinded after each stimulation command ("configurable," value not published).
- Whether raw samples were recorded continuously during gameplay or only spike events.

---

## 8. DishBrain versus CL1 (contrast only)

**Important.** The original DishBrain hardware and the commercial Cortical Labs CL1 are **different platforms**. This section exists only to prevent conflation, as the task requires. Everything in Sections 1-7 describes the original DishBrain (MaxOne + DishServer). The CL1 column below is sourced to Cortical Labs documentation and news [C] and is **not** part of the DishBrain reconstruction.

| Aspect | Original DishBrain (2022) | Cortical Labs CL1 (commercial, 2025) |
|---|---|---|
| Primary source | Kagan et al. 2022 [D] | CL1 docs / Nature news [C] |
| Array platform | MaxOne HD-MEA (MaxWell Biosystems) | "Customised hardware platform" (Cortical Labs); MEA chip vendor not published [U] |
| Stimulation mode | **Voltage-based** (mV via on-chip DAC) | **Current-based** (microamperes) |
| Stimulation waveform | Short square biphasic, positive then negative | Mono-/bi-/triphasic (`StimDesign`), pulse widths in multiples of 20 us |
| Stimulation limits | Up to +/- 1.0 V (current vendor spec); 8 electrodes used | Max 200 Hz per channel; max stim rate 50 kHz |
| Recording | 1,024 channels at 20 kHz | Channel count / sampling not published in sources read [U] |
| Neuron count | ~800,000 (mouse) or ~10^6 (hiPSC) per MEA | More than 200,000 neurons |
| Closed-loop software | DishServer (C + Python), replacing MXWServer | CL API (Python), `Neurons.loop()` up to 25 kHz with jitter detection |
| Life support | External incubator (36 C, 5% CO2/O2) | Integrated life support; neurons alive up to 6 months |
| Availability | Research setup (Monash / Cortical Labs) | Commercial, about US$38,000 |

**The key engineering takeaway for a CL2048 reproducer.** If the goal is to reproduce DishBrain-style closed-loop interactions on a CL1, the interfaces are **not** drop-in equivalent. DishBrain drove the culture with **voltage** pulses through a MaxWell MaxOne and a custom DishServer; the CL1 drives cultures with **current** pulses through its own hardware and a Python CL API with different timing guarantees (25 kHz loop, 200 Hz per-channel cap, 20 us pulse-width granularity). Stimulation protocols, blinding strategies, and latency budgets would all need to be re-derived for the CL1. The CL1's MEA chip specifications are not published in the sources reviewed [U], which is itself a gap a reproducer must close (for example, via Cortical Labs' documentation or the CL API paper).

---

## 9. Hardware limitations (consolidated)

Pulling the constraints together, the physical and temporal limits that govern closed-loop biological computing on this platform:

1. **Channel-to-electrode ratio.** 26,400 electrodes, but only 1,024 recorded simultaneously and only 8 stimulation electrodes used [D][M].
2. **Coarse sensory-motor bandwidth.** The entire "sensorium" was 8 stimulation electrodes and the "effectors" were 2 motor regions [D].
3. **Population-level, not single-cell, control.** Stimulation activates populations; recording reads aggregate region activity; no "write to neuron X" [D].
4. **~5 ms hardware buffering latency**, as reported for the measured spike-to-stimulus path, is the dominant latency component; software is not the bottleneck on that path (Section 5.6) [D].
5. **Blinding dead time.** Motor readout is unavailable around each stimulation command [D].
6. **Stimulation artifacts** force spatial separation of sensory (stim) and motor (readout) regions and blinding [D].
7. **Stimulation amplitude ceiling** of about +/- 1.0 V (current vendor spec), with an unresolved higher pilot value (Section 10) [V][D].
8. **Biological duty cycle.** In the original DishBrain preparation, cells tolerated only about 1.5-hour testing sessions; heating/evaporation/osmolarity changes are the proposed explanations, not established causes (Section 4.9). Preparation-specific, not a general platform limit [D].
9. **2D planar geometry.** A monolayer on a planar array; no depth resolution.
10. **Extracellular only.** No intracellular access; postsynaptic potentials not directly measurable, so plasticity must be inferred [M][D].
11. **Data volume.** The published figure is about 1.4 GB per minute of raw data at full channel count [M]; a hypothetical uncompressed 16-bit stream under the stated assumptions would be higher (Section 3.6), motivating spike-only recording [M][D].
12. **Culture variability.** Biological variability and drift mean the interface mapping is not stable over time [D][I].

---

## 10. Unresolved technical questions

These are the gaps and inconsistencies a reproducer must resolve, drawn from the published record:

1. **The "3000 mV" stimulation value.** The DishBrain pilot reports cells surviving stimulation "up to 3000 mV," which exceeds the current vendor maximum of +/- 1.0 V (the platform paper's 2.5 V step is a rise-time test specification, not an established maximum stimulation voltage). Is this a DAC-command value, a different 2022-era hardware range, or a units error? Unresolved; not a verified safe operating parameter.
2. **Stimulation pulse width.** Not published for DishBrain. Only the platform demonstration (200 us/phase) is available.
3. **Electrode geometry across chip generations.** 9.3 x 5.45 um^2 (2015 paper) vs 8.75 x 12.00 um (2025 vendor); the exact 2022 DishBrain chip geometry is unknown.
4. **Recording channel count.** 1,024 (DishBrain paper, 2015 paper) vs 1,020 (current vendor spec).
5. **DishServer wire protocol.** The exact protocol between DishServer and the MaxOne hardware is not published.
6. **DAC resolution.** The ADC is 10-bit; the stimulation DAC resolution is not specified.
7. **Buffering architecture.** The cause of the ~5 ms spike-to-stimulus delay ("inflexible hardware buffering") is not detailed.
8. **Gameplay gain setting.** The gain used during gameplay is not published (only the 512x assay gain).
9. **Exact electrode coordinates.** The sensory/motor layout geometry (Kagan et al. Figure 4D, supplementary Figures S2/S3) was not recoverable as text in this pass.
10. **Blinding window length.** The number of samples blinded after each command is "configurable" but the value used is not published.
11. **Raw-data recording during gameplay.** Whether raw samples were continuously recorded or only spikes is not explicit.
12. **CL1 MEA chip specifications.** Not published in the sources reviewed; relevant if reproducing on CL1.
13. **Blinding mechanism ambiguity.** The paper describes (a) all 1,024 recording channels being ignored for a configurable number of samples after certain stimulation-related events, and (b) the final protocol blinding motor activity readout when stimulation commands are sent. The relationship between these descriptions is not established: whether raw sensory-channel acquisition and spike detection continued during the blinding window, and at which pipeline stages blinding applies, is unresolved (Sections 5.2-5.3).
14. **Charge-balance verification.** DishBrain used biphasic pulses, but no pulse widths, currents, or injected-charge measurements are published, so experimental charge balance of the delivered stimulation is unverified (Section 4.6).
15. **End-to-end latency bounds.** Only the ~5 ms spike-to-stimulus figure is published for the measured path; no worst-case bound, jitter guarantee, or per-path latency budget exists, and the complete game-mediated feedback latency cannot be reliably reconstructed from the available evidence (Section 5.6).
16. **Motor-activity gain normalization.** The described correction factors (above 20 Hz: >1; below 20 Hz: <1) are ambiguous under a direct-multiplier reading; the precise algorithm, the quantity the 20 Hz target refers to, and whether the gain is updated during gameplay are unresolved (Section 6.3).
17. **Raw-data format.** The actual sample representation, packing, compression, and storage encoding behind the reported ~1.4 GB/min figure are not documented (Section 3.6).

---

## Historical context (prior closed-loop MEA work)

DishBrain did not invent closed-loop MEA interfacing; it advanced it. The DishBrain paper cites earlier work that established the building blocks this document describes: closed-loop control of bursting in cortical cultures [Wagenaar et al., 2005], spatio-temporal stimulation shaping an embodied cortical network in a goal-directed task [Bakkum, Chao & Potter, 2008], and shaping embodied neural networks toward adaptive goal-directed behavior [Chao, Bakkum & Potter, 2008]. The general MEA technology background (CMOS arrays, switch matrices, noise, spike sorting) is reviewed by Obien et al. [2015] and the platform architecture by Müller et al. [2015]. These are context, not the DishBrain configuration itself.

---

## References

1. Kagan, B.J., Kitchen, A.C., Tran, N.T., Habibollahi, F., Khajehnejad, M.A., Parker, B.J., Bhat, A., Rollo, B., Razi, A. & Friston, K.J. (2022). In vitro neurons learn and exhibit sentience when embodied in a simulated game-world. *Neuron* 110(23):3952-3969.e8. doi:10.1016/j.neuron.2022.09.001. **[D]**
2. Müller, J., Ballini, M., Livi, P., Chen, Y., Radivojevic, M., Shadmani, A., Viswam, V., Jones, I.L., Fiscella, M., Diggelmann, R., Stettler, A., Frey, U., Bakkum, D.J. & Hierlemann, A. (2015). High-resolution CMOS MEA platform to study neurons at subcellular, cellular, and network levels. *Lab on a Chip* 15(13):2767-2780. doi:10.1039/c5lc00133a. **[M]**
3. MaxWell Biosystems. MaxOne single-well HD-MEA product page. https://www.mxwbio.com/products/maxone (accessed 2026). **[V]**
4. MaxWell Biosystems. MaxOne brochure, version 2.2 (2025-10-10). **[V]**
5. MaxWell Biosystems. MaxOne user guide, version 2.1 (May 2025). **[V]**
6. MaxWell Biosystems. HD-MEA technology page (switch-matrix architecture). https://www.mxwbio.com/technology (accessed 2026). **[V]**
7. Obien, M.E.J., Deligkaris, K., Bullmann, T., Bakkum, D.J. & Frey, U. (2015). Revealing neuronal function through microelectrode array recordings. *Front. Neurosci.* 8:423. doi:10.3389/fnins.2014.00423. (general MEA background)
8. Cogan, S.F. (2008). Neural stimulation and recording electrodes. *Annu. Rev. Biomed. Eng.* 10:275-309. doi:10.1146/annurev.bioeng.10.061807.160518. (charge balance and stimulation safety)
9. Cortical Labs. CL1 developer documentation. https://docs.corticallabs.com/ (accessed 2026). **[C]**
10. Cortical Labs. CL1 product page. https://corticallabs.com/cl1 (accessed 2026). **[C]**
11. Basu, M. (2026). Brain cells for hire: scientists are using computers that run on human neurons. *Nature* (news). https://www.nature.com/articles/d41586-026-03514-0. **[C]**
12. Ross, P.E. (2022). Pong-in-a-Dish. *IEEE Spectrum*. https://spectrum.ieee.org/pong-in-a-dish. **[P]**
13. Hogan, D., Doherty, A., Khoo, B.K., Zhou, J., Salib, R., Stewart, J., Lawson, K., Loeffler, A. & Kagan, B.J. (2026). CL API: Real-Time Closed-Loop Interactions with Biological Neural Networks. doi:10.48550/arXiv.2602.11632. **[C]**
14. Wagenaar, D.A., Madhavan, R., Pine, J. & Potter, S.M. (2005). Controlling bursting in cortical cultures with closed-loop multi-electrode stimulation. *J. Neurosci.* 25(3):680-688. (prior closed-loop MEA work)
15. Bakkum, D.J., Chao, Z.C. & Potter, S.M. (2008). Spatio-temporal electrical stimuli shape behavior of an embodied cortical network in a goal-directed learning task. *J. Neural Eng.* 5(3):310-323. (prior closed-loop MEA work)
16. Chao, Z.C., Bakkum, D.J. & Potter, S.M. (2008). Shaping embodied neural networks for adaptive goal-directed behavior. *PLoS Comput. Biol.* 4(3):e1000042. (prior closed-loop MEA work)

---

*End of Research Task 02. This document reconstructs the original DishBrain hardware and neural interface. It does not design or implement a 2048 interface, and it does not treat the DishBrain hardware as identical to the CL1.*