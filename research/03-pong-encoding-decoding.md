# DishBrain Pong: Environment, Sensory Encoding and Motor Decoding

**Reconstructing the complete computational interface between the simulated Pong environment and the biological neuronal network in the original DishBrain experiment**

Prepared for the CL2048 project. This is Research Task 03. Task 01 covered the biological computational substrate and Task 02 the hardware and neural interface; this document reconstructs the **software-side computational interface**: the simulated Pong environment, how game state is transformed into electrical stimulation the culture can perceive (**sensory encoding**), how the culture's electrical activity is transformed into paddle movement (**motor decoding**), and how the complete closed loop executes in real time. The reconstruction is intended to be precise enough to support an attempted software reimplementation of the original DishBrain Pong experiment. It does **not** design the corresponding 2048 encoder or decoder.

---

## 0. How to read this document

**Audience.** Experienced software engineers with no formal neuroscience training. Biological and signal-processing concepts are introduced as needed, and software analogies are used with explicit statements of where they break.

**Subject.** The original DishBrain Pong experiment (Kagan et al., 2022). The culture was grown on a MaxWell **MaxOne** high-density microelectrode array (HD-MEA) and embedded in a simulated Pong world by custom closed-loop software called **DishServer**. This document specifies the Pong environment, the sensory encoder (world to stimulation), the motor decoder (activity to paddle), and the closed-loop timing.

**Relationship to hardware.** The hardware (MaxOne chip, 26,400 electrodes, 1,024 recording channels, 32 stimulation buffers, 20 kHz sampling) is described in Task 02. This document assumes those facts and focuses on the computational interface. Hardware facts are restated only where the interface depends on them.

**Source tags.** Because the task requires separating reported implementation details from engineering reconstructions and unknowns, every significant claim carries a source tag:

| Tag | Source | What it establishes |
|---|---|---|
| **[D]** | Kagan et al. (2022), *Neuron* 110(23):3952-3969.e8 — the DishBrain paper (main text + STAR Methods). | The peer-reviewed description of the DishBrain experimental configuration. Authoritative for what DishBrain did. |
| **[P]** | Kagan et al., bioRxiv 2021.12.02.471005 (v2) — the preprint of the same work. | Used where the preprint's figure captions preserve implementation detail (notably the DishServer four-component architecture, the preprint's Figure 4) that the Neuron main text moves into a supplementary figure. |
| **[F]** | Khajehnejad, Habibollahi, Paul, Razi & Kagan (2024), arXiv:2405.16946. | A follow-up by overlapping authors (Cortical Labs / Monash). A corroborating, plain-language restatement of the encoding and decoding. **Its own reimplementation choices are clearly distinguished from DishBrain's actual implementation.** |
| **[I]** | Engineering inference by this author. | A reasonable reading synthesized from published facts; not a directly published statement. Flagged wherever used. |
| **[U]** | Unknown. | Not published in the available sources. Consolidated in Section 6. |

**Three distinctions are maintained throughout:**

1. **Published vs. reconstructed vs. unknown.** Where a value or algorithm is not published, it is marked [U] rather than guessed. Where this author reconstructs a plausible implementation from published constraints, it is marked [I] and labeled as a reconstruction.
2. **DishBrain's implementation vs. a reimplementation's choices.** The [F] follow-up and other secondary sources describe DishBrain and sometimes present their own reimplementation (for example, to build reinforcement-learning baselines). Choices made by a reimplementation are **not** attributed to DishBrain unless the primary sources support them.
3. **Original Pong vs. 2048.** This document reconstructs the original Pong interface only. It does not design the 2048 encoder or decoder.

**A note on the available evidence.** The DishServer source code is proprietary to Cortical Labs and has not been published; a search for a public repository found none for DishServer itself. The reconstruction therefore rests on the peer-reviewed paper, its preprint, and the same-group follow-up.

Two kinds of evidence gap are distinguished throughout this document. **Genuinely undocumented** information is not known to exist in any public source (e.g., DishServer's internal scheduling policy or its API). **Not recovered** information is known or likely to exist in sources that this text-only research pass could not read: the paper's figures and supplementary figures (Kagan et al. Figure 4D, the electrode-layout schematic; supplementary Figures S2-S5, including the alternative motor configurations) are images whose exact geometry could not be extracted as text, and the official supplementary text (Supplementary Text 1, referenced by the preprint) could not be located as accessible text. Those figures and materials are candidates for future visual inspection; their content must not be assumed absent. Where a detail was not recovered, it is flagged as such rather than treated as unpublished. The 2024 preprint follow-up [F] has since appeared in peer-reviewed form [F2]; a targeted comparison (see the [F2] reference entry) found no new DishBrain implementation details that resolve the unknowns below, and its RL reimplementation choices remain distinguished from DishBrain throughout.

---

## 1. The Pong environment

The "world" the culture was embodied in was a software simulation of the arcade game Pong, running as a component inside DishServer. This section specifies that environment from the published description and separates what was explicitly reported from what remains unknown.

### 1.1 Game rules and mechanics

The environment is a single-player Pong simulation [D]:

- A **ball** moves around a rectangular play area at a **fixed speed** [D].
- The ball **bounces** off the edges of the play area and off the **paddle** [D].
- The **paddle** is controlled by the neuronal culture (via the motor decoder, Section 3). It moves **up** or **down** [D].
- The play area has an edge **behind the paddle** (the "back wall"). If the ball reaches that edge — i.e., the paddle fails to intercept it — one **rally** ends [D].
- A **rally** is one traversal of the ball, from serve until it is missed. The number of successful paddle intercepts ("hits") in a rally is the primary performance metric, reported as **average rally length** [D].
- There is no conventional win/lose score presented to the culture. A session runs for a fixed duration and performance is measured by rally statistics [D][F].

**Derived metrics** (analysis-side, not presented to the culture) [D]:

| Metric | Definition |
|---|---|
| Average rally length | Mean number of successful hits per rally (the headline performance measure). |
| Ace | The paddle fails to intercept the ball on the **initial serve** — a miss with zero hits in that rally. |
| Long rally | More than 3 consecutive hits (a rally of length greater than 3). |

**Session structure.** Gameplay sessions ran for approximately **20 minutes** [F], consistent with the paper's analysis windows of timepoint 1 (T1, 0-5 min) and timepoint 2 (T2, 6-20 min) [D]. Within a session, rallies proceed back-to-back; a miss ends a rally and triggers feedback (Section 2.7) before the next rally is served. The average biological culture completed about **69 rallies per 20-minute session** (69.04 +/- 7.95) [F].

### 1.2 Playing field, ball and paddle representation

The play field is a bounded two-dimensional rectangle [D][F]. The objects are:

- **Ball:** a point-like object moving at fixed speed [D]. Its state is its position (x, y) and velocity [P].
- **Paddle:** a bar that translates along one edge of the field, moving up or down [D].
- **Back wall:** the edge of the field behind the paddle; the ball reaching it ends the rally [D].

**Exact geometry is unknown.** The published text does not state the field dimensions (in pixels or any unit), the ball size, the paddle length, or the paddle's travel range. The paper's figures show the world and electrode layout only as images (the electrode-layout schematic is Kagan et al. Figure 4D), whose precise coordinates are not recoverable from text. The reinforcement-learning follow-up [F] used a 40 x 40 pixel game environment for its **baselines**, but that is the follow-up's reimplementation, **not** a published statement of DishBrain's field size, and is not attributed to DishBrain here. Field dimensions, ball/paddle sizes, and paddle range are therefore **[U]** (Section 6).

**Coordinate convention.** The sources describe two axes with specific roles [D][F]:

- One axis (called the **y-axis**) is the axis along which the **paddle moves** (up/down), and along which the **ball's position is place-coded** into the 8 sensory electrodes (Section 2).
- The other axis (called the **x-axis**) is the ball's **distance from the paddle wall**, which is **rate-coded** (Section 2).

This naming is a convention adopted from the sources; the physical orientation in the lab is not specified.

### 1.3 Ball movement and collision behavior

**[D]** The ball moves at a fixed speed and "bounces" off the edges of the play area and off the paddle, until it hits the edge behind the paddle.

What is **not** published:

- The **reflection law** at the paddle. In conventional Pong the outgoing ball angle depends on where on the paddle it strikes. DishBrain's sources do not state whether the ball's outgoing angle depends on the paddle strike position, whether the angle is fixed, or how it is chosen. **[U]**
- Whether the ball's **speed** ever changes (the sources say "fixed speed," implying constant magnitude, with direction changing only at bounces) [D][I].
- The ball's **serve position** at the start of a rally. After a miss, "the ball stimulation would recommence on a random vector" [D], so the serve **direction** is random; the serve **position** is not stated. **[U]**

**Software analogy.** The ball is a kinematic entity with state (position, velocity) updated each tick, with collision tests against the field edges and the paddle. This is standard game-loop physics.

**Where the analogy breaks.** The "player" reacting to the ball is not a controller with access to the ball's state; it is a living culture receiving a coarse electrical approximation of the ball's position (Section 2) and emitting activity that is thresholded into paddle motion (Section 3). The game physics is exact; the perception and action channels are lossy and noisy.

### 1.4 Paddle movement

**[D]** The paddle moves **up** or **down** in response to the culture's motor activity. Activity in **motor region 1** moves the paddle "up"; activity in **motor region 2** moves the paddle "down"; the region with higher (gain-normalized) activity determines the direction (Section 3).

**[U]** The published sources do not state the paddle's **velocity** or **step size** (pixels per update, or units per second), whether the paddle moves at constant speed while a direction is active, or whether paddle speed is proportional to the activity difference between the two motor regions. The follow-up [F] measured "average paddle movement (in pixels)" for its groups, confirming the paddle moves in discrete pixel steps, but the per-update step is not published. Paddle velocity/step size is **[U]** (Section 6).

### 1.5 Environment state and available actions

**Environment state** (held by the Pong environment component [P]):

| State variable | Description | Source |
|---|---|---|
| Ball position (x, y) | Continuous position in the play field. | [P] |
| Ball velocity | Direction (and fixed speed) of ball movement. | [P] |
| Paddle position | Current position of the paddle along its axis. | [P][I] |
| Rally / hit counters | Number of hits in the current rally; session metrics (aces, long rallies). | [D][I] |
| Game phase | Whether a rally is in progress, or feedback (predictable/unpredictable/silent) is being delivered. | [D][P] |

**Available actions** (what the culture can effectively do): the culture's only "action" is to move the paddle **up** or **down**, by driving the relative activity of the two motor regions. There is no action for paddle speed, no "serve" action, and no discrete button set. The action space is effectively **binary direction** (up/down) per control interval, with the paddle's actual motion determined by the (unpublished) step/velocity rule. **[D]** for the binary direction; **[U]** for the exact motion rule.

### 1.6 Game update frequency

**[D]** The game is updated on a **10 ms** cadence. Spikes are counted over **10 ms windows (200 samples at 20 kHz)**, and "at each of these 10ms intervals the pong game is also updated." So:

- **Control interval (game tick): 10 ms** (100 Hz). [D]
- Underlying sampling: **20 kHz** (one sample every 50 us). [D]
- Spike-count bin: **10 ms = 200 samples**. [D]

This means the environment reads a fresh spike count and updates the ball/paddle 100 times per second.

### 1.7 Initial conditions and reset behavior

**Initial conditions.** Each rally begins with the ball served on a **random vector** (random direction) [D]. The first serve of a session and subsequent serves follow the same random-direction rule after each miss. The exact serve position is **[U]**.

**Reset behavior after a miss (standard Stimulus condition)** [D]:

1. The rally ends when the ball hits the back wall (a "miss").
2. An **unpredictable stimulus** is delivered: 150 mV, 5 Hz, at random sites and random timescales across the 8 sensory electrodes, for **4 seconds** [D].
3. A configurable **rest period of 4 seconds** follows, during which stimulation is paused [D].
4. The **next rally** is served, with the ball on a new random vector [D].

**Reset behavior after a hit.** The game continues predictably; a brief **predictable stimulus** (Section 2.7) interrupts sensory stimulation for 100 ms at the moment of the hit, after which play resumes [D].

**Condition-specific reset.** The follow-up feedback study (Section 2.7) used three conditions with different reset behavior: **Stimulus** (as above), **Silent** (feedback replaced by a matching period with all stimulation withheld, then the game restarts with the ball in a random direction), and **No-feedback** (no restart after a miss; the ball continues bouncing off the back wall and the session is effectively a single rally) [D].

### 1.8 Successful and unsuccessful outcomes

- **Hit (successful interception):** the paddle intercepts the ball; the rally continues; a predictable stimulus is delivered (Section 2.7) [D].
- **Miss (unsuccessful interception):** the ball reaches the back wall; the rally ends; unpredictable feedback is delivered (Stimulus condition) [D].
- **Ace:** a miss on the initial serve (zero hits) [D].
- **Rally length:** the number of hits in a rally; the primary performance metric [D].

**Learning signal.** Crucially, there is **no scalar reward** presented to the culture. "Success" and "failure" are conveyed only through the **type of stimulation** that follows an action (predictable vs. unpredictable), not through a numerical score. This is a deliberate design choice tied to the active-inference framing (Section 5.7). [D]

### 1.9 Differences from conventional Pong

| Aspect | Conventional Pong | DishBrain Pong |
|---|---|---|
| Paddle control | Human player or AI controller with full state access. | Living neuronal culture, via a lossy electrical sensorimotor interface. |
| Perception | Visual display of the full field. | 8 stimulation electrodes conveying a coarse, quantized ball position (place + rate), no image. |
| Feedback | Score update, sound. | Predictable stimulation on a hit; unpredictable stimulation on a miss. No scalar reward. |
| Objective | First to N points wins. | No win condition; endless rallies; performance measured as rally length. |
| Ball speed | Fixed. | Fixed [D]. |
| Ball reflection | Angle typically depends on paddle strike point. | Not published [U]. |
| State available to agent | Full game state. | Only what the encoder transmits (Section 5). |

### 1.10 Reported versus unknown (environment)

| Item | Status | Source |
|---|---|---|
| Game is a Pong simulation; ball/paddle/back-wall rules | Reported | [D] |
| Fixed ball speed; bouncing off edges and paddle | Reported | [D] |
| Rally ends at back wall; rally length is the metric | Reported | [D] |
| 10 ms game update; 20 kHz sampling; 10 ms spike bins | Reported | [D] |
| Random-vector serve after a miss | Reported | [D] |
| Miss feedback: 150 mV, 5 Hz, 4 s + 4 s rest | Reported | [D] |
| Hit feedback: 75 mV, 100 Hz, 100 ms, all 8 electrodes | Reported | [D] |
| Session ~20 minutes; ~69 rallies/session | Reported | [F] |
| Field dimensions, ball/paddle size, paddle range | **Unknown** | [U] |
| Paddle velocity / step size | **Unknown** | [U] |
| Ball reflection law at the paddle | **Unknown** | [U] |
| Serve position | **Unknown** | [U] |

---

## 2. The sensory encoder: from game state to electrical stimulation

The sensory encoder transforms the Pong environment's state into electrical stimulation patterns delivered to the culture. This is the "perception" channel of the closed loop.

### 2.1 The sensory area and the 8 electrodes

**[D]** Stimulation is delivered across **8 predefined electrodes** in a **sensory area**. Of the 1,024 electrodes routed for recording, **626** form the sensory area — the region "where stimulation electrodes were embedded." The remaining **398** (derived: 1,024 − 626) form the motor regions (Section 3). The 8 stimulation electrodes are embedded within the sensory area; whether they are also among the 626 recorded electrodes is not specified. **[U]**

The 8 electrodes are "arranged in a manner that would allow a coarse, yet topographically consistent, place coding, consistent with in vivo systems" [D]. The paper cites in vivo topographic mapping work (Baranes et al. 2012; Patel et al. 2014; Shlens et al. 2006) as the conceptual basis.

**[U]** The exact spatial layout of the 8 electrodes (their coordinates on the MEA, their spacing, and which electrode index corresponds to which ball position) is shown in the paper's figures (electrode layout, Kagan et al. Figure 4D) as images and is not recoverable from text.

### 2.2 Place coding: ball position along the paddle axis

**[D]** The ball's position along the paddle-movement axis (the y-axis) is encoded by **which** of the 8 electrodes is stimulated. The STAR Methods state: "during each rally the location of the ball relative to the paddle is encoded as stimulation to one of eight stimulation sites."

**[F]** The follow-up describes the place coding as using "an egocentric representation for the culture," with the electrodes "arranged topographically."

**Two readings of the encoding (documented explicitly).** The phrase "the location of the ball **relative to the paddle**" admits two interpretations, and the published sources do not definitively resolve between them:

- **Reading A — relative (egocentric) offset.** The encoded value is the ball's position *relative to the paddle* (y_ball − y_paddle). As the paddle moves, the encoded value changes, giving the culture closed-loop error feedback. This reading is consistent with "relative to the paddle" [D] and "egocentric representation" [F].
- **Reading B — absolute ball position.** The encoded value is the ball's absolute position along the y-axis, mapped into 8 bins. The paddle's own position is not directly encoded. This reading matches the follow-up's RL reimplementation ("Ball Position Input"), which "divided the y-axis of the gameplay environment into 8 equal segments each mimicking one of the sensory electrodes" [F].

Reading A is the more literal reading of the DishBrain text; Reading B is the simpler reimplementation choice. **[I/U]** — flagged, not resolved.

**[U]** The exact mapping function from ball y-position to the 8 electrodes (uniform bins, topographic spacing, index assignment) is not published. The follow-up's "8 equal segments" is a mimicking reimplementation, not an authoritative statement of DishBrain's mapping.

### 2.3 Rate coding: ball proximity to the paddle

**[D]** The stimulation **rate** encodes the ball's proximity to the paddle wall (the x-axis):

> "place coding was combined with a rate coding that delivered stimuli at 4 Hz when the ball was closest to the opposing wall and increased in a linear fashion to a max of 40 Hz as the ball reached the paddle wall."

- Ball at the **far wall** (farthest from the paddle): **4 Hz**.
- Ball at the **paddle wall** (closest): **40 Hz**.
- The relationship is **linear** [D].

**[F]** confirms: "rate coding (4Hz - 40Hz) electrical pulses to communicate the position on the x-axis."

**Formula (reconstruction [I]).** Let d be the ball's distance from the paddle wall, with d = 0 at the paddle wall and d = D_max at the far wall. The stated linear relationship gives:

```
rate(d) = 4 Hz + (40 Hz − 4 Hz) · (D_max − d) / D_max
        = 40 Hz − 36 Hz · (d / D_max)
```

so the rate falls linearly from 40 Hz (ball at the paddle wall) to 4 Hz (ball at the far wall). The exact parameterization is this author's reconstruction of the stated linear rule; the published text gives the endpoints and linearity, not the formula, and the exact distance calculation used by the original implementation (which coordinate difference, measured against which wall) is unknown [U]. **[I/U]**

**Distance is not time-to-impact.** The rate is reported as a function of the ball's *distance* (proximity) to the paddle wall [D], and the culture must not be assumed to receive time-to-impact. For a ball approaching a vertical paddle wall, the time to impact is `t_impact = d_x / |v_x|`, where d_x is the horizontal distance to the wall and v_x is the horizontal velocity component. A constant total speed magnitude does not imply a constant horizontal component: after an angled bounce, the same distance corresponds to a different time-to-impact depending on the velocity direction. A ball moving *away* from the paddle wall has no meaningful immediate time-to-impact under this expression at all. Distance and time-to-impact are proportional whenever the relevant nonzero horizontal velocity component remains constant during an approaching trajectory (|v_x| fixed); whether DishBrain's trajectories satisfy this is not established [U]. The original encoder communicates proximity, not explicitly time-to-impact. **[I]**

**[U]** Whether the rate is delivered as a continuously varying frequency or quantized (e.g., to integer Hz) is not published. The follow-up treated the rate as an integer in [4, 40] for its RL baseline, but that is a reimplementation choice.

### 2.4 The combined encoding and its information content

The sensory input combines two channels [D]:

- **Place code:** which of the 8 electrodes fires (ball's y-position along the paddle axis).
- **Rate code:** the stimulation frequency in [4, 40] Hz (ball's x-proximity to the paddle wall).

**[D]** This combined rate+place coding "has compelling biological similarities conceptually to the rodent barrel cortex, suggesting this encoding is physiologically coherent."

**Configuration space vs. transmitted information.** The number of distinct encoder *configurations* is small: 8 possible electrode choices and, **if** the rate is quantized to integer Hz, 37 frequency settings in [4, 40], giving log2(8) + log2(37) ≈ 8.21 bits of configuration-space cardinality. This calculation is preserved only with its assumptions and limitations explicit:

- **Integer frequency quantization is an assumption.** Whether the rate is delivered as integer Hz, or as a continuously varying or otherwise quantized value, is not published [U]. The 37-level figure holds only under the integer assumption.
- **Configuration-space cardinality is not Shannon entropy.** log2 of the number of configurations is a measure of the label space's size; it is not a measurement of how much information the stimulation physically carries, and it says nothing about how the culture encodes or decodes it.
- **Representational capacity is not communication bandwidth.** A frequency setting cannot be treated as an independently communicated discrete symbol at every game update, and the configuration's update cadence is not published [U]. Three things must be distinguished: **configuration updates** (how often the encoder changes its frequency setting — cadence unpublished), **physical pulse delivery** (a 4 Hz setting implies 250 ms between pulses, a 40 Hz setting 25 ms — a delivery property, not a property of the configuration's update cadence), and **information recoverable** from the resulting neural activity. The pulse intervals alone establish neither the update cadence nor any bits-per-tick figure.
- **Physical delivery is not recoverable information, which is not utilized information.** The electrical pattern delivered to the culture, the information physically recoverable from the resulting neural activity, and the information the network actually *uses* to control the paddle are three different quantities; none is established by the configuration count, and none is published.

The honest summary is qualitative: the sensory channel is extremely sparse — 8 possible stimulation locations and a coarse 4-40 Hz rate — in stark contrast to the 40 × 40 = 1,600-pixel image the follow-up's RL baselines received [F]. No effective bits-per-tick or biological information-throughput figure is claimed, because none is supported by the evidence. This sparsity is central to the information-representation discussion (Section 5.4).

### 2.5 Stimulation waveform and amplitude

**[D]** "The stimulations take the form of a short square bi-phasic pulse that is a positive voltage, then a negative voltage. A Digital to Analog Converter (or DAC) on the MEA will read and apply this pulse sequence to the given electrode." The reported waveform is therefore a **biphasic square pulse** (positive phase, then negative phase). A biphasic waveform does **not** automatically establish charge balance: charge balance depends on the integrated current over the complete waveform, and under voltage-controlled stimulation the injected charge depends on electrode impedance, pulse duration, and the electrochemical properties of the electrode-tissue interface (Task 02, Section 4.6). The pulse widths, injected charge, and experimentally verified charge balance of the DishBrain stimulus remain unresolved [U]; the waveform is reproduced as reported, without a charge-balance claim.

**[D]** Amplitudes by stimulus type:

| Stimulus | Amplitude | Source |
|---|---|---|
| Sensory stimulus | **75 mV** | [D] |
| Unpredictable feedback (miss) | **150 mV** | [D] |
| Predictable feedback (hit) | **75 mV** | [D] |

**[D]** Rationale for the levels: 75 mV was chosen "to prevent forcing hyperpolarised cells from firing," "based on existing evidence of neurological function." The 150 mV unpredictable feedback was "theoretically ... sufficient to force action potentials in cells subjected to the stimulation regardless of the state the cell was in, thereby being even more disruptive to the culture."

**[D]** DAC sign convention: "DishBrain uses a negative DAC value first because this corresponds to a positive voltage in the MaxWell API." A negative DAC value therefore produces the positive voltage phase.

**[U]** The **pulse width** (duration of each phase), charge per phase, and exact pulse shape beyond "short square bi-phasic" are not published for the DishBrain sensory stimulus. (The platform paper described in Task 02 used 200 µs/phase at ±400 mV for axon stimulation, but that is not DishBrain's sensory stimulus and is not attributed here.)

### 2.6 The stimulation sequencer

**[D]** Stimulation is managed by an internal **stimulation sequencer** module:

> "The stimulation sequencer is updated 20,000 times a second, once every time a sample is received from the MEA, and once the previous lot of MEA commands should have finished, it constructs another sequence of MEA commands based on the place-code and rate-code information that it has been configured to transmit."

**[P]** The DishServer architecture caption adds: "The stimulation sequencer stores and updates indices and countdowns relating to the stimulations it must produce and converts these into commands each time the corresponding countdown reaches zero, which are finally passed back to the LAN Interface, to send to the MEA system, closing the loop."

So the sequencer:
- Runs at **20 kHz** (updated once per MEA sample) [D].
- Stores **indices and countdowns** for the stimulations to produce [P].
- When a countdown reaches zero, emits the corresponding MEA command and re-arms based on the configured place-code and rate-code [D][P].

**[U] Unresolved scheduling semantics.** The published description does not establish what happens to pending countdowns when the selected electrode or the rate changes (cancellation, re-arming, phase continuity), how in-progress stimulation is suspended and resumed when feedback patterns take over and return, or how the random sites and timescales of the unpredictable feedback are generated (no particular randomization algorithm is assumed here). These semantics are represented as abstract operations in Section 4.7 rather than reconstructed.

**Software analogy.** The sequencer is a hardware-timed pulse scheduler: it keeps countdowns per stimulation event, fires a command when a countdown expires, and re-arms from the current rate. It is a real-time pulse generator clocked by the 20 kHz sample stream.

**Where the analogy breaks.** The scheduler's output drives living tissue through DACs, with charge-safety constraints and ~5 ms of hardware buffering (Section 4.4). And the "rate" it tracks is set by the encoder from the ball's position, which is itself updated by decoded neural activity — a closed sensorimotor loop, not an open-loop timer.

### 2.7 Feedback stimuli

Beyond the sensory stimulus, the encoder delivers **feedback** tied to game outcomes. Five input types exist in total [D]: **Sensory Stimulus** (ball position), and four feedback protocols — **Unpredictable**, **Predictable**, **Silent**, **No-feedback**.

**Unpredictable stimulus (miss feedback)** [D]:
- **150 mV, 5 Hz**, at **random sites** on **random timescales** across the 8 sensory electrodes.
- Delivered for **4 seconds**, followed by a configurable **4-second rest period** (stimulation paused), then the next rally.
- The higher voltage is intended to be disruptive — "sufficient to force action potentials ... regardless of the state the cell was in."

**Predictable stimulus (hit feedback)** [D]:
- **75 mV, 100 Hz, over 100 ms**, delivered **across all 8 stimulation electrodes simultaneously**.
- Occurs "at the instant of when the simulated ball impacted the paddle and replaced other sensory information for the 100ms period."
- The paper interprets it as potentially "stabilizing synaptic weights."

**Silent feedback** [D]: replaces the unpredictable stimulus with **no stimulation** for the same duration; the predictable stimulus is also removed. It is still a form of feedback because it is "a change in the culture environment that is tied to culture activity in a closed-loop manner."

**No-feedback** [D]: a condition without explicit outcome-contingent feedback (sensorimotor coupling may still exist, since the culture's activity still moves the paddle). Standard sensory stimulus is delivered; no outcome-triggered feedback of any kind. On a "miss," the ball continues bouncing off the back wall (still recorded as a miss); the session is effectively a single rally.

**Why feedback matters.** Among the investigated feedback conditions, only the **Stimulus** condition (predictable on hit, unpredictable on miss) demonstrated statistically significant within-session improvement in average rally length; **Silent** nevertheless outperformed **No-feedback** at the later timepoint. Both Stimulus and Silent implement outcome-contingent closed-loop feedback; their difference is feedback modality, not whether feedback depends on neural activity. These results support the effectiveness of the investigated Stimulus protocol, not the general necessity or sufficiency of contingency [D] (consistent with Task 02, Section 6.4). The absence of a statistically significant improvement in the No-feedback (or Silent) condition is not proof of the absence of learning.

### 2.8 Rationale for the chosen representation

The encoding was designed **without assuming the neurons possess conventional visual perception**:

- The neurons do not "see" the ball. They receive **electrical stimulation patterns** correlated with ball position. The paper frames this as sharing a "language" of electrical activity between the culture and the silicon system [D].
- The encoding is **sparse and coarse**: 8 electrodes, quantized position, a rate in [4, 40] Hz — "magnitudes coarser" than in vivo sensing [D].
- **Combined rate+place coding** was chosen for biological plausibility (resembling rodent barrel cortex), not optimality [D].
- **Place coding is topographic**: the spatial arrangement of electrodes mirrors ball position, "consistent with in vivo systems" [D].
- **Voltage levels** were chosen from "existing evidence of neurological function" (75 mV to avoid forcing hyperpolarised cells to fire) [D].
- The representation is **egocentric/topographic** so that the spatial relationships between stimuli are meaningful to the culture, rather than assigning arbitrary electrodes [D][F].

**Software analogy.** The encoder is a sensor driver translating high-level state (ball position) into a low-level signal (electrode stimulation) — an "input device" for the biological system.

**Where the analogy breaks.** A conventional sensor driver delivers an exact, high-bandwidth signal to a deterministic receiver. Here the "sensor" has 8 channels and coarse quantization, and the "receiver" is a living network whose interpretation of the signal is **not controlled by the programmer**. The encoder can shape the input; it cannot control how the culture interprets it.

### 2.9 Alternative encoding approaches investigated

**[D]** The protocol was refined over **three pilot studies**, each increasing sensory information density:

- **Pilot 1:** 4 Hz stimulation with **place coding only** — stimulation location corresponded to the ball's y-axis position. (Fixed 4 Hz rate; no rate coding.)
- **Pilot 2:** investigated different motor configurations and introduced **activity-based weighting** of motor regions (to account for cell density/activity differences); also used the EXP3 algorithm for adaptive motor-layout selection (Section 3.8).
- **Pilot 3 (final):** adopted the Figure 4D layout (Kagan et al.) and switched to the **combined rate (4-40 Hz) + place coding** method.

**[D]** Performance (average rally length) rose across pilots, with the largest jump between Pilot 2 and Pilot 3, attributed to introducing rate coding: "increasing the amount of sensory information improved performance."

**Discrepancy flagged.** The bioRxiv preprint [P] describes the first experiment as "a 4Hz stimulation that was purely rate coded," whereas the Neuron paper [D] says Pilot 1 "operated with a 4Hz stimulation that only involved place coding." These conflict. The Neuron version is treated as authoritative here (peer-reviewed, and internally consistent with the progression to combined rate+place coding in Pilot 3). The conflict is noted rather than silently resolved.

### 2.10 Reported versus unknown (sensory encoding)

| Item | Status | Source |
|---|---|---|
| 8 stimulation electrodes in a sensory area | Reported | [D] |
| Place coding: ball y-position → one of 8 electrodes | Reported | [D][F] |
| Rate coding: 4 Hz (far) → 40 Hz (near), linear | Reported | [D][F] |
| Rate = x-axis (proximity), place = y-axis | Reported | [F] |
| Biphasic square pulse waveform | Reported | [D] |
| Amplitudes: 75 mV sensory; 150 mV unpredictable; 75 mV predictable | Reported | [D] |
| Stimulation sequencer at 20 kHz with countdowns | Reported | [D][P] |
| Feedback types and parameters | Reported | [D] |
| Three pilot studies, rising information density | Reported | [D] |
| Exact y → electrode mapping function | **Unknown** | [U] |
| Ball-relative-to-paddle vs. absolute encoding | **Ambiguous (two readings)** | [I/U] |
| Sensory pulse width / charge per phase | **Unknown** | [U] |
| Rate quantization (continuous vs integer Hz) | **Unknown** | [U] |
| Exact spatial layout of the 8 electrodes | **Unknown (figure image)** | [U] |

---

## 3. The motor decoder: from neural activity to paddle movement

The motor decoder transforms the culture's electrical activity into paddle movement. This is the "action" channel of the closed loop. It is deliberately minimal: the paper is explicit that **all learning was required to occur within the biological culture**, so the software decoder applies no learned weights.

### 3.1 Recording and spike detection

**[D]** Neural activity is recorded extracellularly from the 1,024 routed electrodes. DishServer performs **online spike detection** with a computationally cheap pipeline:

1. Incoming samples pass a **2nd-order high-pass Bessel filter, 100 Hz cut-off** (isolates the fast spike component).
2. The signal is passed through an **absolute-value** stage.
3. The absolute value is smoothed by a **1st-order low-pass Bessel filter, 1 Hz cut-off** (produces a slowly varying envelope).
4. The **spike threshold is proportional to this smoothed absolute value** (an envelope-based, self-scaling threshold).

**[D]** This is an **envelope-based threshold detector**, not a waveform-template matcher; DishBrain did **not** spike-sort to single neurons during gameplay (Task 02, Section 2.7).

**[U]** What constitutes a detected spike *event* beyond the reported filtering and proportional threshold is not fully specified: the signal used for the threshold comparison (raw vs. filtered sample), the spike polarity assumed, the event-detection semantics (per-sample crossing vs. distinct event with refractory/duplicate suppression), and the persistent filter state across samples are not documented in the available text. The reconstruction (Section 4.7) therefore treats the detector as an abstract component rather than substituting a conventional spike-detection algorithm and attributing it to DishBrain.

**Threshold nuance flagged.** The follow-up [F] describes detection as "a relative activity spike of 6 sigma greater than background noise ... used to define an action potential." The Neuron STAR Methods [D] give the DishServer rule as "proportional to this smoothed absolute value" (envelope-based), while the separate MaxLab Live daily assay used a "six sigma greater than background noise" threshold. The exact relationship between the envelope-proportional threshold and a 6-sigma criterion is not fully specified. The Neuron description is treated as the DishServer rule; the 6-sigma figure is noted as appearing in the follow-up and the MaxLab assay. The peer-reviewed version of the follow-up [F2] places the 6-sigma sentence immediately after the envelope-threshold description ("A relative activity spike of 6 sigma ... was then used to define an action potential"), which is consistent with a two-stage event definition (envelope-proportional threshold, then a relative-activity criterion), but the exact relationship, the signal compared, and the polarity remain unspecified. **[D][F][F2]**

**[P]** The DishServer **Spike Detection** component "stores feedback values and spike counts, and passes **recalibration commands** back to the LAN Interface," indicating the threshold/envelope is dynamically recalibrated during operation.

### 3.2 Motor regions and electrode selection

**[D]** Of the 1,024 recorded electrodes:

- **626** form the **sensory area** (Section 2.1).
- The remaining **398** (derived: 1,024 − 626) are divided into **four motor regions**, "defined either as motor region 1 or motor region 2."

**[D]** Functionally: **motor region 1 → paddle "up"**, **motor region 2 → paddle "down."** "Only activity in motor regions contributed towards paddle movement."

**[F]** The regions are **counterbalanced**: "Detected action potentials from counterbalanced motor regions were then summed together, where higher activity in a given pair of regions would cause the virtual paddle to move in one direction, while activity in the other regions would result in the inverse movement."

So the structure is: **four physical motor regions**, grouped into **two functional directions** (up/down), arranged in a **counterbalanced split** configuration. Activity within a functional group is **summed**.

**[D]** The configuration was chosen to "minimize the chance of apparently successful performance through bias alone — as it precludes a direct relationship between input stimulation and output activity recording." That is, the motor regions are placed so sensory stimulation does not directly drive motor output, avoiding a stimulation-to-movement shortcut that could masquerade as learning.

**[U]** The exact spatial geometry of the four motor regions (positions, shapes, and which physical regions belong to region 1 vs. region 2) is shown in the paper's figures (electrode layout, Kagan et al. Figure 4D; alternative motor configurations, supplementary Figure S3) as images and is not recoverable from text. The final layout is called "**Configuration 3**," a counterbalanced split-motor configuration [D].

### 3.3 Spike aggregation and temporal integration windows

**[D]** Spikes are **counted over 10 ms windows (200 samples)**:

> "Spikes ... are counted over a period of 10 milliseconds (200 samples), at which point the game environment is given the number of spikes detected in each of the configured electrodes in predefined motor regions."

For each 10 ms window, the game environment receives **the number of spikes detected in each configured electrode in the predefined motor regions**. "These spike counts are interpreted as motor activity depending on which motor region the spikes occurred in, thereby moving the 'paddle' up or down."

**[I]** Reconstruction: the documented handoff is the per-electrode detected-event count; how these counts are reduced to region-level values for normalization and decision (summed, averaged, or otherwise) is not established [U] and is treated as an abstract operation (Sections 3.4-3.5, 4.7). An aggregate regional count is therefore a **derived quantity**, not the documented handoff.

**Units and aggregation semantics (important).** The per-window count is an **aggregate detected-event count over all electrodes of a region**, not a per-electrode or per-neuron quantity. Dividing by the window gives an **aggregate detected-event rate** (events/s) for the region. Two cautions:

- An aggregate regional rate is not the **mean per-electrode rate**: if 200 electrodes each detect an average of 5 events/s, the aggregate is 1,000 events/s while the mean per-electrode rate is 5 events/s. The two quantities must not be used interchangeably.
- The same biological spike may be detected by **multiple nearby electrodes**, so electrode-event rates are not necessarily individual-neuron firing rates.

The published text reports "the number of spikes detected in each of the configured electrodes" [D]; whether the gain step operates on aggregate regional rates, per-electrode rates, or another quantity is not established [U] (see Section 3.4).

### 3.4 Activity normalization: the gain function (20 Hz target)

**[D]** A raw comparison of the two regions "was found to be extremely sensitive to culture characteristics, where asymmetrical spontaneous spiking activity in cultures would cause the paddle to move swiftly in only one direction." To compensate, a **gain** function was added:

> "This gain function measured activity in both regions and added a multiplier to a target of 20 Hz. Activity >20 Hz was weighted by a correction factor >1, while activity <20 Hz was weighted by a correction factor <1. This would allow changes in activity in each given region to influence the paddle position, even if they displayed different latent spontaneous activity."

**Purpose.** The gain normalizes each motor region's activity relative to a **20 Hz target**, so that the up/down comparison reflects game-related changes rather than fixed baseline (latent spontaneous) differences between the two regions. Whether the 20 Hz target refers to aggregate regional activity, average per-electrode activity, a running baseline, or another quantity is not established [U], and whether the gain is computed once or updated during gameplay is likewise unresolved (Task 02, Section 6.3).

**[U]** The **exact functional form** of the correction factor (linear, ratio-based, piecewise, etc.) is **not published**. The sources state only the qualitative rule: above 20 Hz → factor > 1; below 20 Hz → factor < 1; target 20 Hz. The authors' description is reproduced here as written and the factors are **not** reversed; interpreting the correction factor as a direct multiplier on the corresponding region's activity is ambiguous (it would appear to amplify rather than compensate baseline asymmetry), and no formula is proposed here. In particular, an aggregate regional event rate should not be compared directly against the 20 Hz target without establishing that the original implementation did so. Any specific formula is this author's inference and is **not** attributed to DishBrain; in the reconstruction (Section 4.7) the normalization is an abstract operation.

### 3.5 Paddle direction calculation

**[D]** "Activity was measured over these two regions, where the region with higher activity would move the paddle in a corresponding direction."

**[I]** Reconstruction of the decision rule:

```
direction = UP    if normalized_value(region1) > normalized_value(region2)
direction = DOWN  if normalized_value(region2) > normalized_value(region1)
```

where `normalized_value(region)` is the output of the abstract motor-normalization component (Section 4.7 contract): it receives the per-electrode event counts, the motor-region configuration, the integration-window duration, and the region-specific calibration state; its internal aggregation, functional form, output quantity and units, and calibration-update semantics are unresolved [U], and the comparison semantics between the two normalized region values are likewise part of that contract. It is **not** established that aggregate regional event rates were the normalization input or that they were compared directly against the 20 Hz target. Region 1 wins → paddle up; region 2 wins → paddle down. (Abstract reconstruction [I], not DishServer source.)

**[U]** The exact comparison is not published: whether there is a **threshold**, **hysteresis**, or **tie-breaking** rule is unknown.

### 3.6 Paddle velocity calculation

**[U]** Not published. The sources state the paddle moves up/down according to the winning region, but not the **velocity** or **step size** (pixels/units per 10 ms update), nor whether paddle speed is proportional to the activity difference. See Section 1.4. The follow-up [F] confirms the paddle moves in discrete pixel steps but does not give the per-update step for DishBrain.

### 3.7 Handling of ambiguous or absent neural activity

**[U]** The sources do not specify:

- What happens when the two regions have **equal** activity (a tie).
- What happens when there is **no detectable activity** (a silent culture): does the paddle stop, or persist in its last direction?
- Whether a **dead zone** or **hysteresis** prevents rapid oscillation around the decision boundary.

**[D]** The paper does note the failure mode the gain addresses: without it, "asymmetrical spontaneous spiking activity ... would cause the paddle to move swiftly in only one direction." So an unbalanced culture would drive the paddle into one corner. The gain is the published mitigation; the tie/silence handling remains **[U]**.

### 3.8 Decoder calibration and adaptation

**Gain (calibration).** The 20 Hz gain is a **calibration** mechanism compensating for baseline asymmetry, applied uniformly rather than as an online learner with trainable weights [D]. Whether the gain is computed once or updated during gameplay (e.g., tracking drift) is unresolved (Task 02, Section 6.3) [U]. A fixed *algorithm* does not thereby establish fixed *internal state*: adaptive thresholds, calibration parameters, and other stateful signal-processing operations (Section 3.9) cannot be excluded by the published description.

**EXP3 (adaptation, pilot only).** During **Pilot 2 only**, an **EXP3 algorithm** (Exponential-weight algorithm for Exploration and Exploitation) adaptively selected **motor electrode layouts**:

- EXP3 is an online multi-armed-bandit optimizer. It maintains a weight per action (motor layout) and minimizes **regret** by preferencing configurations associated with a higher probability of the ball being returned. It is "robust to changes in the underlying distribution of returns; this is important because neurons are also concurrently learning." [D]
- **Loss (Equation 1)** [D]: the loss at the end of rally i is computed from `score_i`, the number of bounces in that rally, as printed: `L_i = min(score_i, 10)/10 − 1`. (The fraction arrangement is garbled in the available text; the intent is to map the rally's bounce count to a bounded loss, with longer rallies more favorable. The exact algebraic form should be verified against the published PDF.) **[D]**
- A layout is fixed for the duration of a rally; at the rally's end EXP3 selects the next layout. [D]

**[D]** Finding: experimental cultures preferred configurations enabling **lateral inhibition** (Configuration 3 was selected most often), while media-only controls preferred the simpler, bias-prone Configuration 0. **Configuration 3 was therefore locked in for all cultures going forward.**

**[D]** After Pilot 2, **EXP3 was removed** and the motor layout fixed. So the main-study decoder contained no EXP3-style task-performance adaptation. Adaptive signal processing and calibration are distinct issues and are not excluded by this (Section 3.9).

### 3.9 Did software-side adaptation contribute to improved performance?

The task asks this explicitly. The answer has two parts, and the distinction between a fixed algorithm and fixed internal state is essential.

**Main study: no trainable weights; fixed algorithm; internal state not fully established.** From Pilot 3 onward the motor layout was fixed (Configuration 3), and:

> "No other filtering or machine learning style weights were applied to decode motor region activity, meaning there was no need for regularization or risk of over fitting as **all learning was required to occur within the biological neural cultures**." [D]

The decoder contained **no trainable machine-learning weights**, and the experiment was deliberately designed so that adaptation could occur only within the biological network. The observed performance improvement (rising rally length, fewer aces, more long rallies over time) therefore supports the interpretation that the improvement arose from learning within the biological culture, under the investigated experimental conditions.

**However, the implementation description does not establish that every software component maintained constant internal state.** The published text rules out trainable weights and additional filtering/ML decoding; it does not rule out stateful, non-trainable signal processing:

- adaptive spike-detection thresholds (the Spike Detection component passes **recalibration commands** back to the LAN Interface during operation [P], Section 3.1);
- calibration parameters that may be updated rather than frozen;
- the gain normalization, whose update cadence is unresolved (Section 3.4);
- potential recalibration after changes in culture activity;
- other undocumented stateful signal-processing operations.

A fixed decoding algorithm is compatible with changing internal state. The correct statement is therefore: the main-study decoder had no online *learning* in the machine-learning sense, but constant internal state across the session is not established. This uncertainty limits the strength of the attribution claim; it is **not** evidence that the original experiment was invalid — the design, controls (counterbalanced layout, blinding, in-silico and control-group comparisons), and reported results remain as published.

**Pilot stage: yes, but only for layout selection.** During Pilot 2, EXP3 **did** adaptively choose motor layouts and did improve performance during that pilot by finding configurations with higher hit rates. But EXP3 was a **pilot-stage tool** for selecting the layout, not part of the main-study decoder; it did not continuously optimize gameplay in the main experiment. Once Configuration 3 was selected, EXP3 was removed. [D]

**Fixed mechanisms are not adaptation — but they are not necessarily stateless either.** The gain function and the blinding mechanisms (Section 4.5) are calibrations applied uniformly rather than learners; whether their internal parameters remain constant during a session is unresolved (Sections 3.4 and 3.9 above).

**Bottom line.** In the main DishBrain study, the improvement in game performance is attributed by the authors to biological learning, and the design supports that attribution under the investigated conditions. The only documented task-performance optimization (EXP3) was confined to a pilot-stage layout selection; adaptive signal processing and calibration are distinct issues and remain open (above). What the published description does **not** establish is that all software-side internal state (adaptive thresholds, calibration, gain updates) remained constant; every possible software-side contribution to the observed adaptation has therefore not been excluded, though none is documented either. **[D][I]**

### 3.10 Reported versus unknown (motor decoding)

| Item | Status | Source |
|---|---|---|
| 1,024 recorded = 626 sensory + 398 motor (4 regions) | Reported (398 derived) | [D][I] |
| Motor region 1 = up, region 2 = down | Reported | [D] |
| Counterbalanced split-motor layout (Configuration 3) | Reported | [D][F] |
| Spike counts in 10 ms windows, per region | Reported | [D] |
| Spike detection: IIR filters + envelope-proportional threshold | Reported | [D] |
| 6-sigma threshold also described (follow-up / MaxLab assay) | Reported (nuance) | [D][F] |
| Gain function targeting 20 Hz | Reported | [D] |
| No other filtering / ML weights; learning must be biological | Reported | [D] |
| EXP3 adaptive layout selection (Pilot 2 only, then removed) | Reported | [D] |
| Main-study decoder: no trainable weights; fixed algorithm; constant internal state not established | Reported / partially unresolved | [D][I] |
| Exact motor region geometry | **Unknown (figure image)** | [U] |
| Exact gain formula | **Unknown** | [U] |
| Paddle velocity / step size | **Unknown** | [U] |
| Tie / silence handling, hysteresis | **Unknown** | [U] |
| EXP3 loss exact algebraic form | **Partially specified (garbled)** | [D] |

---

## 4. The closed loop: one complete game-update cycle

This section reconstructs one complete cycle of the closed loop and documents execution ordering, timing, synchronization, and latency. The points at which feedback is generated are identified explicitly (Section 4.6).

### 4.1 The DishServer architecture: four asynchronous components

**[P]** DishServer is "a high-performance program consisting of **four components designed to run asynchronously**." Running a virtual environment in a closed loop "imposes strict performance requirements, and digital signal processing is the main bottleneck of this system." The four components:

| Component | Responsibility | Source |
|---|---|---|
| **LAN Interface** | Stores network state for talking to the Hub; produces arrays of voltage values for processing; sends stim commands back to the MEA. Written in C for low latency. | [P][D] |
| **Spike Detection** | Stores feedback values and spike counts; runs the IIR filter chain and threshold; passes **recalibration commands** back to the LAN Interface. | [P] |
| **Pong environment** | Updates the paddle state from spike counts; updates the ball state from velocity and collision conditions; reconfigures the stimulation sequencer from the ball's relative position and game state. | [P] |
| **Stimulation sequencer** | Stores and updates indices and countdowns for the stimulations to produce; converts them to MEA commands each time a countdown reaches zero; passes commands to the LAN Interface. | [P] |

**[D]** Low-level code (packet handling) is written in **C**; high-level code (configuration, game settings) is written in **Python**.

**Data flow diagram.** The closed loop, as a cycle through the four components:

```mermaid
flowchart LR
    MEA["MEA hardware<br/>20 kHz sampling<br/>1,024 recorded / 8 stim"] --> LAN["LAN Interface (C)<br/>voltage arrays"]
    LAN --> SD["Spike Detection<br/>IIR filters + envelope threshold"]
    SD -->|"spike counts (10 ms bins)"| PONG["Pong environment<br/>paddle + ball + outcome"]
    PONG -->|"place + rate code"| SEQ["Stimulation sequencer<br/>20 kHz countdowns"]
    SEQ -->|"stim commands"| LAN
    LAN -->|"biphasic DAC pulses"| MEA
    SD -.->|"recalibration commands"| LAN
```

*Figure 1. DishServer data flow. Voltage samples flow from the MEA through spike detection to the Pong environment; the environment reconfigures the stimulation sequencer, which sends commands back through the LAN Interface to the MEA, closing the loop. The Spike Detection component also feeds recalibration commands back to the LAN Interface. (Adapted from the DishServer architecture description [P].)*

### 4.2 One game-update cycle, step by step

The loop is continuous and sample-driven, but its logic can be read as the following sequence within one **10 ms control interval**:

1. **Sample acquisition.** The MEA streams voltage samples at **20 kHz** (one every **50 µs**). The LAN Interface receives them as arrays of voltage values. [D]
2. **Spike detection.** Each sample runs through the IIR chain (2nd-order high-pass Bessel 100 Hz → absolute value → 1st-order low-pass Bessel 1 Hz → envelope-proportional threshold) [D]. The exact event semantics (what counts as a distinct spike event, on which signal the threshold is compared, polarity, duplicate suppression) are not fully published [U]; the reconstruction treats this as an abstract detector component (Section 4.7). [D][I]
3. **Spike counting / blinding.** Detected spike events accumulate into the current **10 ms bin (200 samples)**. Blinding (Section 4.5) suppresses part of the readout around stimulation-related events so stimulation artifacts are not counted; which channels/stages are blinded and for how long is not fully established [U] (Task 02, Sections 5.2-5.3). [D]
4. **Motor decode.** At the 10 ms boundary, spike counts for motor region 1 and region 2 are gain-normalized (20 Hz target) and compared; the winning region sets the paddle direction. [D]
5. **Paddle update.** The Pong environment moves the paddle in the decoded direction. [P]
6. **Ball update.** The Pong environment advances the ball (position, velocity) and applies collision tests against the walls and paddle. [P]
7. **Outcome evaluation.** The environment checks whether the ball was intercepted (hit) or reached the back wall (miss). [D]
8. **Encoder reconfiguration.** Based on the ball's relative position and the game state, the environment reconfigures the stimulation sequencer with the place-code and rate-code. [D][P]
9. **Feedback trigger.** On a hit, a predictable stimulus is triggered; on a miss, unpredictable feedback (plus rest) is triggered. (Section 4.6.) [D]
10. **Stimulation generation.** The sequencer counts down at 20 kHz and emits MEA commands (biphasic pulses to the selected electrodes at the configured rate) as countdowns reach zero. [D][P]
11. **Stimulation delivery.** The LAN Interface sends the commands to the MEA/Hub; DACs apply the pulse sequence to the electrodes. [D][P]

### 4.3 Execution ordering and synchronization

The loop runs on **two interleaved cadences**, not a single global step:

| Cadence | Rate | What runs on it | Source |
|---|---|---|---|
| **Sample / stim cadence** | **20 kHz** (every 50 µs) | Spike detection per sample; spike-count accumulation; stimulation sequencer update ("updated 20,000 times a second, once every time a sample is received from the MEA"). | [D] |
| **Game / control cadence** | **10 ms** (100 Hz) | Spike counts handed to the game; paddle update; ball update; outcome evaluation; encoder reconfiguration; feedback trigger. | [D] |

**Synchronization.** The four DishServer components run **asynchronously** [P] and communicate through shared state (voltage arrays, spike counts, sequencer configuration) rather than a single clocked step. The stimulation sequencer is **sample-synchronized** (one update per received MEA sample) [D], while the Pong environment updates on the **10 ms** boundary [D]. The 10 ms spike-count bin is the handoff point between the 20 kHz sample path and the 10 ms game path.

**Ordering constraint.** Within a 10 ms interval, the decode-and-update sequence (steps 4-9) must complete before the next interval's spike counts are consumed; the sequencer (steps 10-11) runs continuously underneath at 20 kHz. The paper does not publish a formal scheduling policy; the asynchronous-component description [P] is the closest statement. **[I]**

### 4.4 Timing and latency

| Quantity | Value | Source |
|---|---|---|
| Sampling rate | 20 kHz (50 µs/sample) | [D] |
| Spike-count / game window | 10 ms (200 samples) | [D] |
| Stimulation sequencer update | 20 kHz (once per sample) | [D] |
| Spike-to-stimulus latency | **~5 ms** | [D][F] |
| Packet-processing latency (C code) | typically **< 50 µs** | [D] |

**The ~5 ms spike-to-stimulus latency** is the headline figure: "This allowed a spike-to-stim latency of approximately 5ms, with the substantive delay due to **inflexible hardware buffering built into MaxOne hardware**." [D] The follow-up [F] corroborates "a spike-to-stim latency of approximately 5ms." This is the latency the researchers report for the measured spike-to-stimulus path: on that path the software is fast and the dominant delay is the MaxOne hardware's stimulation buffering. It is not automatically a bound for every possible game-mediated feedback path (Task 02, Section 5.6).

**Packet-processing latency (resolved).** The original peer-reviewed publication reports packet-processing latency typically **below 50 microseconds** (< 50 µs) [D]. An earlier reading of this document flagged a printed "50 ms" unit discrepancy; independent review resolved it in favor of microseconds, and the discrepancy is removed here. Consistent with Task 02 (Section 5.6), the timing quantities are kept distinct — sampling interval (50 µs), spike-integration window / game-update interval (10 ms), packet-processing latency (< 50 µs), spike-to-stimulus latency (~5 ms, reported for the measured path) — and **no composite end-to-end feedback latency is derived from them**; the complete game-mediated feedback latency remains unresolved.

**Timing diagram.**

```
20 kHz sample stream (one sample every 50 us):
  |--50us--|--50us--|--50us--|--50us--| ... 200 samples = one 10 ms window

One 10 ms control window (game tick):
  0 us                                                          10,000 us
  |----------------- spike detection @ 20 kHz -----------------|
  ^ game tick T0                                          ^ game tick T1
  (read counts, decode paddle, move ball, evaluate, reconfigure)

Spike-to-stimulus latency (~5 ms, dominated by MaxOne hardware buffering):
  t = 0 ms        spike detected in culture
  |
  |<------------ ~5 ms hardware buffering + software ---------->
  v
  t ~ 5 ms        stimulation command reaches the electrode (DAC pulse)
```

*Figure 2. Timing. The sample/stim path runs at 20 kHz; the game logic updates every 10 ms; a spike influences stimulation roughly 5 ms later on the measured path, limited by MaxOne hardware buffering. The ~5 ms figure is the researchers' reported value for the measured spike-to-stimulus path; no composite end-to-end latency is derived here (Task 02, Section 5.6).*

### 4.5 Blinding: keeping stimulation out of the readout

Because the same electrodes both stimulate and record, the stimulation artifact would otherwise be detected as "spikes." DishServer implements **blinding** to suppress readout during and after stimulation. [D]

**[D]** "the spike detection is also capable of 'blinding', which is expected to occur after each stimulation; in order to prevent DAC stimulation from being interpreted as neuron activity, **all 1024 channels are ignored for a configurable number of samples**, after either detecting anomalous activity directly, or after receiving acknowledgement from the MEA that a DAC command has been executed."

**[D]** Two blinding methods were tried:

- **Consensus blinding** (Pilot 2): blind all signals when **>15 simultaneous large (>75 mV) spikes** are detected. Found to be unreliable, "particularly when using a higher and variable frequency of sensory stimulation."
- **Command-count blinding** (final): "blinded our readout of all motor activity **when a command was sent to generate any form of stimulation**." Found "significantly more robust" and used for the main study.

**[U] Unresolved ambiguity between the two reported blinding descriptions (Task 02, Sections 5.2-5.3).** The publication contains two descriptions: (1) all 1,024 recording channels are ignored for a configurable number of samples after certain stimulation-related events (after detecting anomalous activity directly, or after MEA acknowledgement that a DAC command was executed); (2) the final protocol blinds **motor activity readout** when a stimulation command is sent. The relationship between them is not established: whether raw sensory-channel acquisition and spike detection continued during the blinding window, and at which pipeline stages (raw acquisition vs. spike detection vs. motor-decoder consumption) blinding applies, are unresolved. The blinding-window length (the "configurable number of samples") is not published. Command **transmission**, command **acknowledgement**, and actual stimulation **delivery** are also distinct events; the published trigger description ties blinding to command send and/or acknowledgement, not to verified pulse delivery. The reconstruction (Section 4.7) therefore uses an abstract blinding controller and does not assume that sensory recording continues uninterrupted.

**Why it matters.** Without effective blinding, stimulation artifacts could masquerade as neural activity and inflate apparent performance in control groups. The paper notes the blinding method was a confound in earlier pilots. **[D]**

### 4.6 Where feedback is generated

The task requires identifying the points at which feedback is generated. Feedback is generated at **step 7 (outcome evaluation)** of the cycle, branching on the outcome:

```mermaid
sequenceDiagram
    participant MEA as MEA hardware
    participant LAN as LAN Interface
    participant SD as Spike Detection
    participant PONG as Pong environment (phase controller)
    participant SEQ as Stim sequencer
    MEA->>LAN: voltage samples (every 50 us)
    LAN->>SD: voltage arrays
    SD->>SD: filter chain + threshold (per sample, event semantics [U])
    Note over SD: accumulate spike events per 10 ms bin<br/>(blinding controller consulted, semantics [U])
    SD->>PONG: spike counts per motor region (every 10 ms)
    PONG->>PONG: normalize regions (abstract), pick paddle direction
    PONG->>PONG: update paddle, ball; evaluate outcome (PLAYING)
    alt HIT (Stimulus condition)
        PONG->>SEQ: PREDICTABLE_FEEDBACK: 75 mV, 100 Hz, 100 ms, all 8 electrodes<br/>(replaces normal sensory stimulation)
        PONG->>PONG: after 100 ms, resume PLAYING; sensory encoding resumes
    else MISS (Stimulus condition)
        PONG->>SEQ: UNPREDICTABLE_FEEDBACK: 150 mV, 5 Hz, random, 4 s
        PONG->>PONG: REST: stimulation paused, 4 s
        PONG->>PONG: RALLY_INITIALIZATION: serve on new random vector, resume PLAYING
    end
    loop every 50 us (20 kHz)
        SEQ->>SEQ: decrement countdowns of the scheduled pattern
        SEQ->>LAN: emit stim command at countdown 0
        LAN->>MEA: apply biphasic DAC pulse
    end
    Note over SD,LAN: blinding around stimulation-related events<br/>(trigger, channels, duration: [U])
```

*Figure 3. Closed-loop sequence for one control interval, Stimulus condition. Feedback is generated at outcome evaluation and is phase-bound: predictable feedback replaces normal sensory stimulation for 100 ms on a hit; a miss enters a 4 s unpredictable-feedback period, then a 4 s rest, then rally initialization. Silent and No-feedback conditions differ (Section 4.6 table); the sequencer runs at 20 kHz underneath.*

**Feedback generation points, summarized** [D]:

| Trigger | Feedback | Parameters |
|---|---|---|
| **Hit** (ball intercepted by paddle) | Predictable stimulus (Stimulus condition) | 75 mV, 100 Hz, 100 ms, all 8 electrodes simultaneously; replaces sensory information for 100 ms. Protocol duration, not processing latency. |
| **Miss** (ball reaches back wall) | Unpredictable stimulus (Stimulus condition) | 150 mV, 5 Hz, random sites/times across 8 electrodes, 4 s; then a 4 s rest period (stimulation paused); then rally initialization and a new rally. No new rally begins before the feedback and rest periods complete. |
| (Silent condition) | No stimulation for the matching duration | Outcome-contingent (feedback by withholding); predictable feedback also removed. |
| (No-feedback condition) | None | No explicit outcome-contingent feedback (sensorimotor coupling may still exist); ball continues after a miss. |

**Feedback-phase state machine (abstract reconstruction [I]).** The reported protocol phases are represented explicitly below. The state names are engineering abstractions and are **not** original DishServer implementation identifiers:

```mermaid
stateDiagram-v2
    [*] --> RALLY_INITIALIZATION
    RALLY_INITIALIZATION --> PLAYING: serve ball on random vector
    PLAYING --> PREDICTABLE_FEEDBACK: hit (Stimulus), sensory replaced, 100 ms
    PREDICTABLE_FEEDBACK --> PLAYING: 100 ms elapsed (entry timer), sensory policy restored
    PLAYING --> UNPREDICTABLE_FEEDBACK: miss (Stimulus), 4 s at 150 mV, 5 Hz
    UNPREDICTABLE_FEEDBACK --> REST: 4 s elapsed (independent entry timer)
    REST --> RALLY_INITIALIZATION: 4 s rest elapsed (no prior-phase time counted)
    PLAYING --> SILENT_WITHHOLDING: miss (Silent), matching period, stimulation withheld
    SILENT_WITHHOLDING --> RALLY_INITIALIZATION: withholding period elapsed (completion contract [U])
    PLAYING --> PLAYING: miss (No-feedback), no restart, ball keeps bouncing
    note right of REST
        Phase invariant: no stimulation is
        delivered during REST or withholding.
        Command cancellation/expiration
        mechanism [U]. Every transition records
        a fresh phase-entry timestamp.
    end note
    note right of SILENT_WITHHOLDING
        Engineering abstraction. The Stimulus
        rest sequence is not applied to Silent;
        any separate post-withholding behavior
        is unresolved [U].
    end note
```

**Phase-transition invariants (abstract reconstruction [I]).** Every transition passes through a single `enter_phase(new_phase, t)` operation (Section 4.7) that: sets the current phase; records the phase-entry timestamp `t` (so each phase's timer counts only time spent inside that phase — the 4 s rest never counts time from the preceding feedback phase); establishes the stimulation policy for the new phase (REST and withholding require **no stimulation**) and hands it to the stimulation scheduler (`apply_policy`), which establishes the active stimulation state — PLAYING activates normal sensory encoding from the relevant game state, feedback phases activate their documented patterns, REST and withholding establish the absence of stimulation, and returning to PLAYING restores sensory stimulation; and prevents obsolete stimulation patterns from continuing where they conflict with the new policy (the cancellation/expiration/scheduling/hardware-synchronization implementation itself is unresolved [U]). Every state has a defined completion path: event-driven (PLAYING), timer-driven (PREDICTABLE_FEEDBACK, UNPREDICTABLE_FEEDBACK, REST), or abstract contract (SILENT_WITHHOLDING).

**Unknowns inside the feedback phases [U].** The published description does not establish what happens during the 100 ms predictable-feedback window, the 4 s unpredictable-feedback window, or the 4 s rest: whether game physics keeps progressing, whether the paddle still moves, whether motor decoding continues to run (and is merely blinded) or is suspended, how the sensory configuration is frozen, and what exactly "replaced other sensory information" means at the sequencer level. Normal sensory encoding is reported to resume after the predictable-feedback window [D]; the resumption semantics (re-derive the configuration from the current ball state vs. resume pending scheduled events) are not published. These are recorded as unresolved contracts in Section 4.7, not invented here.

### 4.7 Language-agnostic pseudocode

**Evidence levels.** DishServer's source is proprietary [Section 0]. Every block in this section is therefore explicitly classified into one of three levels of implementation evidence:

| Level | Meaning | Attribution |
|---|---|---|
| **Documented behavior** | Directly supported by the original publication ([D]/[P] tags). | Reported. |
| **Abstract reconstruction** [I] | A conceptual interface or algorithmic structure consistent with the reported behavior, containing operations left unspecified (`[U]`). | Consistent with reports; not DishServer source. |
| **Illustrative implementation** [I-hyp] | An engineering proposal that fills implementation gaps. Clearly hypothetical. | **Not used in this document**; see the paragraph following the table. |

The abstract operation names used below (`spike_detector.process`, `activity_pipeline.ingest_samples` / `motor_activity_counts`, `apply_motor_normalization`, `encode_sensory_state`, `schedule_stimulation_pattern`, `enter_phase`, `apply_policy`, and the blinding-controller methods) are illustrative abstraction boundaries, **not** original DishServer APIs. This document uses only the documented-behavior and abstract-reconstruction levels: **no illustrative implementation is given**, because a hypothetical gap-filling code block would add precision the evidence does not have (for spike detection, a refractory interval alone does not guarantee that a prolonged above-threshold signal cannot produce multiple detected events, so no illustrative detector is proposed). Where an implementation detail is unknown, an abstract operation with a documented contract is used instead; the absence of executable pseudocode for such details is deliberate.

**Component contracts (abstract reconstruction [I]; documented parts tagged [D]/[P], unresolved parts tagged [U]).**

```
# ===== spike_detector =====
# Documented [D]: per-channel filter chain: 2nd-order high-pass Bessel (100 Hz)
#   -> absolute value -> 1st-order low-pass Bessel (1 Hz) -> threshold proportional
#   to the smoothed absolute value. The peer-reviewed follow-up [F2] adds a
#   "6 sigma greater than background noise" relative-activity criterion (Section 3.1).
# Unresolved [U]: signal used for the threshold comparison, spike polarity,
#   distinct-event semantics, refractory/duplicate suppression, persistent state.
contract:
    input:   timestamped neural voltage samples (volts, per channel, 20 kHz) [D]
    output:  detected spike events (per channel; an event is not a sample)
    state:   persistent filter state may exist across samples [U]
    timing:  invoked once per received sample (20 kHz) [D]

# ===== blinding_controller =====
# Documented [D]: blinding occurs around stimulation-related events: "all 1024
#   channels are ignored for a configurable number of samples" after detecting
#   anomalous activity directly or after MEA acknowledgement that a DAC command
#   was executed; the final protocol blinds motor readout when a stimulation
#   command is sent (Section 4.5).
# Integration: the activity pipeline (contract below) invokes
#   handle_stimulation_event when a stimulation command is transmitted, and
#   when an MEA acknowledgement is observed where observable; actual
#   stimulation delivery is not observable in this reconstruction [U].
# Unresolved [U]: which event activates blinding (transmission vs
#   acknowledgement vs delivery); which processing stage it affects (raw
#   acquisition vs spike detection vs motor-decoder consumption — the
#   reconstruction does NOT assume post-detection event filtering as the
#   original implementation); window length; cancellation/expiration mechanism.
contract:
    events:  handle_stimulation_event(kind)   # kinds: COMMAND_TRANSMITTED,
                                              #   COMMAND_ACK; DELIVERY unobservable [U]
    query:   is_blinded(channel_or_readout)   # scope and applied stage [U]
    timing:  advance_or_expire()              # activates a bounded window on an
                                              # event and expires it later; duration [U]

# ===== activity_pipeline (blinding-aware; abstract reconstruction [I]) =====
# Documented [D]: timestamped voltage samples arrive at 20 kHz; spike detection
#   runs the reported filter chain; per-electrode detected-event counts are
#   produced over each 10 ms integration window; blinding suppresses part of
#   the readout around stimulation-related events (Section 4.5).
# The pipeline ties blinding into the activity-processing data path: blinding
#   state affects the relevant acquisition, detection, or consumption stage,
#   so blinded activity is not delivered to the per-electrode counts while
#   blinding is active. WHICH stage (raw acquisition, spike detection, or
#   count consumption), the activating event, and the window length are
#   unresolved [U]; no specific stage is selected as the original
#   implementation, and no actual spike detector or blinding algorithm is
#   implemented here. The blinding state is governed by the blinding_controller
#   contract above.
contract:
    ingest:   ingest_samples(timestamped_voltages)     # 20 kHz, per channel [D]
    events:   handle_stimulation_event(kind)          # COMMAND_TRANSMITTED /
                                                      #   COMMAND_ACK; delivery unobservable [U]
    blinding: advance_or_expire()                     # bounded window; duration [U]
    counts:   motor_activity_counts(window_duration)  # per-electrode detected-event
                                                      # counts for the window [D handoff]

# ===== motor_normalization =====
# Documented [D]: gain toward a 20 Hz target; correction factor >1 above, <1 below
#   (reproduced as written by the authors; factors not reversed; Section 3.4).
# Unresolved [U]: internal aggregation, functional form, output quantity/units,
#   whether the 20 Hz target refers to aggregate regional or per-electrode
#   activity, and calibration-update semantics. Aggregate regional rates are
#   NOT claimed as the normalization input.
contract:
    input:   per-electrode detected-event counts for the window (events/electrode),
             motor-region configuration (electrode -> region mapping),
             integration-window duration (10 ms),
             region-specific calibration state, where applicable [U]
    output:  region values whose comparison is meaningful to the decoder;
             output units and aggregation semantics unresolved [U]
    state:   calibration state; computed-once vs updated-during-gameplay [U]

# ===== sensory_encoder =====
# Documented [D]: place code selects 1 of 8 electrodes from ball position along the
#   paddle axis; rate code in [4, 40] Hz from ball proximity; feedback patterns take
#   over from sensory stimulation per protocol (Section 4.6).
# Unresolved [U]: y->electrode mapping (absolute vs paddle-relative, Section 2.2),
#   rate quantization, scheduling behavior on configuration change.
contract:
    input:   game state snapshot, including ball position AND paddle position,
             and the active feedback phase
             # passing both positions makes both the absolute (Reading B) and
             # paddle-relative (Reading A) interpretations representable through
             # the same interface; this does not imply the original implementation
             # used all available state variables [U]
    output:  sensory configuration {electrode_index, rate_Hz}
             # electrode selection is part of the encoder output [D];
             # only the selected electrode(s) are stimulated in normal play
    timing:  reconfigured at the 10 ms game boundary [D][P]

# ===== stimulation_scheduler =====
# Documented [D][P]: updated once per received MEA sample (20 kHz); stores indices
#   and countdowns; emits MEA commands when a countdown reaches zero.
# Policy interface (abstract reconstruction [I]): apply_policy(policy, state) is
#   invoked by enter_phase and establishes the active stimulation state for the
#   new phase:
#     SENSORY       -> activates normal sensory encoding from the supplied game
#                      state (configuration refreshed each applicable PLAYING
#                      tick via refresh_sensory_config);
#     PREDICTABLE   -> activates the predictable feedback pattern (Stimulus hits);
#     UNPREDICTABLE -> activates the unpredictable feedback pattern (Stimulus misses);
#     NONE          -> establishes the absence of stimulation (REST,
#                      SILENT_WITHHOLDING, RALLY_INITIALIZATION); no commands emitted.
#   Where the new policy conflicts with an in-progress pattern, the obsolete
#   pattern must not continue. Returning to PLAYING restores sensory stimulation.
#   The cancellation/expiration/scheduling/hardware-synchronization implementation
#   is unresolved [U]; no original DishServer API or scheduling algorithm is claimed.
# Unresolved [U]: pending-event behavior when electrode/rate changes, phase
#   continuity, cancellation/rescheduling when patterns switch (including on
#   phase transitions and policy switches to NONE), randomization of
#   unpredictable feedback (no particular RNG assumed).
contract:
    input:   policy (SENSORY / PREDICTABLE / UNPREDICTABLE / NONE) and, for SENSORY,
             a game-state snapshot (ball and paddle positions);
             the SENSORY configuration itself is refreshed per applicable tick
    output:  DAC commands (biphasic pulses to selected electrodes); NONE emits none
    timing:  20 kHz tick [D]
```

**Abstract closed-loop control flow (abstract reconstruction [I]).** Phase names are engineering abstractions, not DishServer identifiers. Undocumented operations are shown abstractly with `[U]`.

```
# ===== Configuration (published values) =====
SAMPLE_RATE        = 20_000         # Hz (50 us/sample)                     [D]
GAME_WINDOW_MS     = 10             # spike-integration window (200 samples) [D]
RATE_MIN, RATE_MAX = 4, 40          # Hz (rate coding)                      [D]
V_SENSORY, V_PREDICTABLE = 75, 75   # mV                                    [D]
V_UNPREDICTABLE    = 150            # mV                                    [D]
PREDICTABLE_MS     = 100            # protocol duration, not latency        [D]
UNPREDICTABLE_MS   = 4000           #                                        [D]
REST_MS            = 4000           # reported, configurable                [D]

# ===== Phases (engineering abstraction; Section 4.6 state machine) =====
PHASE = {PLAYING, PREDICTABLE_FEEDBACK, UNPREDICTABLE_FEEDBACK,
         SILENT_WITHHOLDING, REST, RALLY_INITIALIZATION}
CONDITION = {STIMULUS, SILENT, NO_FEEDBACK}

# ===== Centralized phase transitions (abstract reconstruction [I]) =====
# Every phase change goes through enter_phase, which enforces the invariants:
#   (1) phase_start is set to the entry timestamp t, so each phase's timer
#       counts only time spent inside that phase (the REST duration never
#       counts time from the preceding feedback phase);
#   (2) STIM_POLICY is established for the new phase; REST and
#       SILENT_WITHHOLDING require policy NONE (invariant: no stimulation
#       is delivered during rest or withholding);
#   (3) the policy is handed to the scheduler (apply_policy), which establishes
#       the active stimulation state: PLAYING activates normal sensory encoding
#       from the relevant game state; PREDICTABLE_FEEDBACK activates the
#       predictable feedback pattern; UNPREDICTABLE_FEEDBACK activates the
#       unpredictable feedback pattern; REST and SILENT_WITHHOLDING establish
#       the absence of stimulation; returning to PLAYING restores sensory
#       stimulation;
#   (4) obsolete patterns do not continue where they conflict with the new
#       policy; the cancellation/expiration/scheduling/hardware-synchronization
#       implementation is unresolved [U].
function enter_phase(new_phase, t):
    PHASE       = new_phase
    phase_start = t                                  # independent entry timing
    STIM_POLICY = phase_policy(new_phase, CONDITION)
    # Hand the policy to the scheduler, which establishes the active
    # stimulation state for the new phase (contract above); obsolete patterns
    # must not continue. Cancellation/expiration/scheduling/hardware-sync [U].
    stimulation_scheduler.apply_policy(STIM_POLICY, game_state_snapshot(ball_pos, paddle_pos))

function phase_policy(phase, condition):
    if phase == PLAYING:               return SENSORY
    if phase == RALLY_INITIALIZATION:  return NONE
    if phase == PREDICTABLE_FEEDBACK:  return PREDICTABLE      # Stimulus only [D]
    if phase == UNPREDICTABLE_FEEDBACK:return UNPREDICTABLE    # Stimulus [D]
    if phase == SILENT_WITHHOLDING:    return NONE             # withholding [D]
    if phase == REST:                  return NONE             # invariant [D]

# ===== Sample path (20 kHz, once per received sample) =====
function on_sample(voltage[N_RECORDED], t):
    # Blinding-aware activity-processing pipeline (contract above). The
    # reconstruction does not implement the detector or the blinding algorithm;
    # the affected stage is unresolved [U].
    activity_pipeline.ingest_samples(voltage, t)      # 20 kHz [D]; detector semantics [U]
    activity_pipeline.advance_or_expire()             # bounded blinding window; duration [U]
    stimulation_scheduler.tick()                      # emits DAC commands per active policy; cancellation [U]
    # Stimulation-related events feed the pipeline's blinding state:
    #   on each transmitted command:
    #       activity_pipeline.handle_stimulation_event(COMMAND_TRANSMITTED)
    #   on each MEA acknowledgement, where observable:
    #       activity_pipeline.handle_stimulation_event(COMMAND_ACK)
    # Actual delivery is not observable in this reconstruction [U]; which event
    # activates blinding remains unresolved [U]. No blinding duration is invented.

# ===== Game tick (every 10 ms) =====
function on_game_tick(t):
    # --- motor decode (structure documented; normalization abstract) ---
    counts = activity_pipeline.motor_activity_counts(GAME_WINDOW_MS)  # per-electrode counts [D]
    norm = apply_motor_normalization(counts, MOTOR_REGION_CONFIG,
                                      GAME_WINDOW_MS, calibration_state)
    # Inputs: per-electrode counts, region configuration, window duration,
    # calibration state. Internal aggregation, output units, comparison
    # semantics, and calibration updates: unresolved [U].
    dir = compare_regions(norm.region1_value, norm.region2_value)  # semantics [U]
    # Tie handling [U].

    match PHASE:
      PLAYING:
        paddle_pos += paddle_step * dir               # paddle_step [U]
        ball_pos = advance_and_collide(ball_pos, paddle_pos)   # reflection law [U]
        outcome = evaluate_outcome(ball_pos, paddle_pos)
        if outcome == HIT:
            rally_hits += 1
            if CONDITION == STIMULUS:
                enter_phase(PREDICTABLE_FEEDBACK, t)  # replaces sensory, 100 ms [D]
            else:
                refresh_sensory_config()              # play continues with sensory [D]
        elif outcome == MISS:
            if CONDITION == STIMULUS:
                enter_phase(UNPREDICTABLE_FEEDBACK, t)   # 4 s [D]
            elif CONDITION == SILENT:
                enter_phase(SILENT_WITHHOLDING, t)       # matching period [D]
            else:
                refresh_sensory_config()              # No-feedback: play continues [D]
        else:
            refresh_sensory_config()
        # Sensory encoding is refreshed on EVERY applicable PLAYING update
        # (all conditions, including hits/misses that keep PLAYING), so the
        # encoder never operates on stale game state.

      PREDICTABLE_FEEDBACK:
        # Policy PREDICTABLE: sensory stimulation is replaced for 100 ms [D].
        # Physics/paddle/decoder behavior inside the window is not published [U].
        if t - phase_start >= PREDICTABLE_MS:
            enter_phase(PLAYING, t)                   # restores SENSORY policy [D]
            # Resumption semantics (re-derive vs resume pending events) [U]

      UNPREDICTABLE_FEEDBACK:
        # Policy UNPREDICTABLE (Stimulus): 4 s [D].
        if t - phase_start >= UNPREDICTABLE_MS:
            enter_phase(REST, t)                      # fresh entry timer

      SILENT_WITHHOLDING:
        # Policy NONE: stimulation withheld for the matching period [D].
        # Completion contract: period length reported; cancellation/expiration
        # and any post-withholding behavior unresolved [U].
        if withholding_period_elapsed(t - phase_start):   # contract [U]
            enter_phase(RALLY_INITIALIZATION, t)      # rally restart [D]

      REST:
        # Policy NONE (invariant): no stimulation delivered during rest [D].
        if t - phase_start >= REST_MS:                # 4 s, configurable [D]
            enter_phase(RALLY_INITIALIZATION, t)

      RALLY_INITIALIZATION:
        # Policy NONE until the serve completes.
        serve_new_rally()                             # ball on new random vector [D]; position [U]
        enter_phase(PLAYING, t)

function refresh_sensory_config():
    # Desired policy during PLAYING is SENSORY in all conditions; the phase and
    # condition together determine it, and enter_phase established the SENSORY
    # policy via the scheduler, so feedback phases never leave a stale sensory
    # policy active. This call refreshes the active SENSORY configuration each
    # applicable tick.
    state = game_state_snapshot(ball_pos, paddle_pos)  # includes paddle: readings A/B [U]
    cfg = encode_sensory_state(state)                  # {electrode, rate}; mapping [U]
    schedule_stimulation_pattern(SENSORY, cfg)         # refreshes active SENSORY policy; scheduling semantics [U]
```

Notes on the reconstruction:

- Every phase change goes through `enter_phase`, which records an independent phase-entry timestamp, establishes the stimulation policy, and hands it to the scheduler (`apply_policy`), which establishes the active stimulation state: PLAYING activates sensory encoding from the relevant game state, feedback phases activate their documented patterns, REST/withholding establish the absence of stimulation, and returning to PLAYING restores sensory stimulation. Obsolete patterns do not continue where they conflict with the new policy (cancellation mechanism [U]). Each phase's timer counts only time inside that phase: a Stimulus miss at t=0 completes unpredictable feedback at t=4000 ms, completes rest no earlier than t=8000 ms, and only then initializes the next rally.
- REST and SILENT_WITHHOLDING carry a policy invariant: no stimulation is delivered. The cancellation/expiration/scheduling/hardware-synchronization implementation is unresolved [U] and represented abstractly.
- The Stimulus feedback sequence is not applied to Silent or No-feedback; Silent uses its own withholding state, and No-feedback stays in PLAYING.
- Blinding is integrated into the activity-processing pipeline: stimulation-related events (command transmission; acknowledgement where observable) reach the pipeline, and its `motor_activity_counts` output reflects the blinding state — blinded activity is not delivered to the counts. The affected stage (acquisition/detection/consumption), activating event, and duration remain [U]; no stage is selected as the original.
- Motor normalization receives per-electrode counts, region configuration, window duration, and calibration state; its internal aggregation, output units, and update semantics are [U]. No aggregate-rate input or formula is assumed.
- Sensory encoding is refreshed on every applicable PLAYING update under all conditions (refreshing the active SENSORY policy), and the sensory policy is restored when feedback phases end; pending-command cancellation and rescheduling semantics remain [U].
- Feedback durations (100 ms / 4 s / 4 s) are protocol durations, not processing latencies; no composite end-to-end latency is derived from the reported timing quantities (Task 02, Section 5.6).

### 4.8 Reported versus unknown (closed loop)

| Item | Status | Source |
|---|---|---|
| Four asynchronous DishServer components | Reported | [P] |
| C low-level / Python high-level split | Reported | [D] |
| 20 kHz sample path; 10 ms game path | Reported | [D] |
| ~5 ms spike-to-stimulus latency (hardware buffering) | Reported | [D][F] |
| Command-count blinding (final); consensus blinding (pilot) | Reported | [D] |
| Feedback generated at outcome evaluation (hit/miss) | Reported | [D] |
| Packet-processing latency (C code), typically < 50 µs | Reported (unit discrepancy resolved in independent review) | [D] |
| Complete game-mediated feedback latency | Unresolved; no composite derived from reported quantities (Task 02, Section 5.6) | [I] |
| Formal scheduling policy / ordering guarantees | **Unknown** | [U] |
| Paddle step, ball reflection law (in loop) | **Unknown** | [U] |
| Tie handling in decoder | **Unknown** | [U] |

---

## 5. Information representation and limitations

This section analyzes the information flow across the biological-silicon boundary: what the culture actually receives, what only the software knows, what is lost in translation, how much the interface can represent, how sensitive it is to biological variability, what biases it introduces, and — critically — which parts of the task were solved by conventional software versus by the neuronal culture.

### 5.1 Information available to the neuronal network

The culture's entire "perceived world" is the sensory stimulation pattern. It receives [D]:

- **Ball position along the paddle axis:** which of 8 electrodes is stimulated (place code) — 8 possible configurations (3 bits of configuration-space cardinality, not a per-tick transmitted bit count; see Section 2.4).
- **Ball proximity to the paddle wall:** the stimulation rate in [4, 40] Hz (rate code).
- **Outcome feedback:** predictable stimulation after a hit, unpredictable stimulation after a miss (Stimulus condition).

That is the whole sensorium. There is no image, no score, no explicit goal state, and no scalar reward.

### 5.2 Information available exclusively to conventional software

The Pong environment component holds the complete world state, none of which is directly shown to the culture [P][D]:

- Exact continuous ball position (x, y) and velocity vector.
- Exact paddle position.
- Collision geometry and the reflection rules.
- Rally/hit counters, ace and long-rally tallies.
- The session timer and the feedback phase.

**The fundamental asymmetry.** The software knows the exact state of the world; the culture receives only a lossy, quantized electrical projection of it. Every downstream claim about "what the neurons perceive" must be read against this gap. The culture cannot, for example, know the ball's exact position or velocity — only the 8-way place code and the rate.

### 5.3 Information lost during encoding and decoding

**Encoding losses (world to stimulation)** [D][I]:

- Continuous ball y-position is quantized to **8 bins** (one electrode). Sub-bin precision is lost.
- Continuous ball x-proximity is mapped to a **rate in [4, 40] Hz**; the exact quantization is unpublished [U].
- The ball's **velocity vector** is reduced to **proximity** (rate). The direction of ball travel along the paddle axis (whether y is increasing or decreasing) is **not explicitly encoded**; the culture could in principle infer it from the sequence of place codes over time, but the encoding does not provide it directly. [I]

**Decoding losses (activity to paddle)** [D][I]:

- The activity of a dense culture across **398 motor electrodes** is collapsed to **two aggregate region counts**, then to **one binary direction**. This is extreme compression: individual spikes, their precise timing, and which neurons fired are all discarded.
- The paddle's **velocity** is not part of the decoded signal — only direction (and the unpublished step/velocity rule).

### 5.4 Representation capacity

The interface is extraordinarily sparse. The table gives the **configuration-space cardinalities** of the representation (under stated assumptions), **not** measured information rates:

| Channel | Representation | Configuration-space cardinality | Caveats |
|---|---|---|---|
| Sensory (place) | 1 of 8 electrodes | 8 (log2 = 3 bits) | Cardinality of choices, not Shannon entropy or bits transmitted per tick (Section 2.4). |
| Sensory (rate) | 4-40 Hz | 37 settings (≈5.2 bits) **only if** integer-quantized | Quantization is an assumption [U]; the pulse interval (250 ms at 4 Hz, 25 ms at 40 Hz) describes physical delivery, not the configuration's update cadence [U]. |
| Motor (action) | up / down | 2 (≈1 bit) | Binary direction per control interval; the paddle's actual motion rule is unpublished [U]. |

For comparison, the follow-up's reinforcement-learning baselines received **40 × 40 = 1,600 pixels** per frame [F], and a human Pong player sees the full display. DishBrain's sensory channel is **orders of magnitude sparser** in representational choices. Yet the cultures still learned to intercept the ball. This extreme input sparsity paired with measurable learning is one of the paper's most striking results, and it is central to the sample-efficiency discussion. No effective bits-per-tick or biological information-throughput figure is claimed: physical stimulus delivery, recoverable information, and utilized information are distinct quantities, none established by the configuration count (Section 2.4).

**Software analogy.** This is like controlling a robot through a 3-value sensor and a 1-bit actuator. The channel capacity is tiny, so any successful control must exploit structure in the environment and in the controller, not raw bandwidth.

**Where the analogy breaks.** A robot's 3-value sensor is exact and deterministic. DishBrain's "sensor" is a population-level electrical stimulation whose interpretation by a living network is not controlled by the programmer, and the "actuator" is the aggregated spike activity of a noisy biological network.

### 5.5 Sensitivity to biological variability

The interface is **not robust to arbitrary cultures**. Published evidence [D]:

- **Baseline asymmetry biases the paddle.** "asymmetrical spontaneous spiking activity in cultures would cause the paddle to move swiftly in only one direction." The gain function (Section 3.4) is the published mitigation.
- **Symmetry predicts performance.** The normalized deviation from symmetry in motor-region activity was significantly **negatively** correlated with rally length; "any asymmetry exceeding approximately 1 deviation appeared to completely prevent performance above that observed in controls."
- **Dead regions are dysfunctional.** "if there are no active cells in an area to either record signal from or deliver stimulation too, it would result in a dysfunctional system" [F].
- **Cell source matters.** Human cortical cells outperformed mouse cortical cells at the later timepoint, with nuances [D].

So the computational interface presupposes a reasonably **symmetric, active, well-distributed** culture. Performance is a property of both the interface and the biological substrate.

### 5.6 Potential biases introduced by the computational interface

The designers were explicitly aware that the interface could manufacture apparent "performance" without genuine learning, and took published steps against each:

| Potential bias | Mitigation | Source |
|---|---|---|
| Stimulation directly driving motor output (a stimulation-to-movement shortcut) | Counterbalanced split-motor layout (Configuration 3) that "precludes a direct relationship between input stimulation and output activity recording" | [D] |
| Stimulation artifacts counted as spikes | Command-count blinding (all motor readout blinded when a stim command is sent); see Section 4.5 for the unresolved relationship between the two reported blinding descriptions | [D] |
| Control groups exploiting a biased layout | EXP3 showed experimental cultures preferred lateral-inhibition layouts while media-only controls preferred the bias-prone Configuration 0; Configuration 3 adopted for all | [D] |
| Paddle movement alone explaining performance | Paper showed no significant correlation between paddle movement and rally length (in-silico control moved more but performed no better) | [D] |
| Stimulation alone driving learning | No-feedback condition (no explicit outcome-contingent feedback; sensorimotor coupling may still exist) showed no statistically significant within-session improvement — absence of significant improvement is not proof of the absence of learning | [D][I] |

**Residual uncertainty.** The exact gain formula is unpublished [U], so a residual calibration bias cannot be fully ruled out from the text alone. **[I]**

### 5.7 What conventional software solved versus what the culture solved

This is the crux of the embodiment claim. The division of labor is:

| Sub-problem | Solved by | Detail |
|---|---|---|
| Game physics (ball motion, collisions, bouncing) | **Software** | Pong environment component [P] |
| Paddle movement mechanics | **Software** | Pong environment component [P] |
| Sensory encoding (ball position to stimulation) | **Software** | Encoder / stimulation sequencer [D] |
| Spike detection and counting | **Software** | DishServer IIR pipeline [D] |
| Motor signal aggregation and gain | **Software** | Fixed decoder (no learned weights; internal-state constancy not established, Section 3.9) [D][I] |
| Blinding, outcome evaluation, feedback scheduling | **Software** | DishServer [D] |
| Session management and metrics | **Software** | DishServer / analysis code [D] |
| **Sensorimotor control policy** (deciding how to move the paddle to intercept the ball, given the sparse sensory input) | **The culture** (by experimental design intent and author attribution) | The learned mapping from stimulation patterns to motor-region activity — design intent and author attribution, not an established exclusivity; software-side state not excluded (Sections 3.9, 5.7) [D] |

**The key point.** The software solved everything **except the control policy** — by experimental design: the decode path contained no trainable weights, and the paper is explicit that "all learning was required to occur within the biological neural cultures" [D]. The authors attribute the observed improvement to learning within the biological culture. Four things must be distinguished here: (a) the **design intent** (delegating "what to do" to the culture), (b) the **authors' attribution**, (c) the **measured behavioral improvement** (statistically significant within-session rally-length gains under Stimulus), and (d) the **remaining potential confounders** (stateful non-trainable software processing is not excluded, Section 3.9; and the absence of statistically significant improvement in No-feedback or Silent is not proof of the absence of learning). Under the investigated conditions and the published evidence, the improvement is best read as culture-driven control adaptation; the claim that the culture *exclusively* solved the control problem is stronger than the implementation description establishes.

**Why this matters for interpretation.** The observed improvement in rally length supports the interpretation that the **culture** solved the control problem under the investigated conditions: the decode path contained no trainable weights, and the software deliberately did not solve "what to do." The attribution is not absolute, however: a fixed decoding algorithm does not establish fixed internal state, and stateful non-trainable operations (adaptive thresholds, calibration, gain updates) are not excluded by the published description (Section 3.9). The software's role was to create fair conditions (unbiased layout, effective blinding, fixed decode) in which biological learning could be observed; this is what makes the result a claim about biological computation rather than a classical control result.

**Active-inference framing.** The paper interprets the culture as an active-inference agent: it adopts paddle-moving activity that avoids the states producing **unpredictable** stimulation (a miss), and maintains activity that keeps stimulation **predictable** (a hit). The "goal" is operationalized as minimizing input unpredictability, not as a scalar reward. Whether this interpretation is mechanistically correct is a separate scientific question; the interface design is what makes it testable. [D]

### 5.8 Reported versus inferred (information representation)

| Item | Status | Source |
|---|---|---|
| What the culture receives (place + rate + feedback) | Reported | [D] |
| Full world state held by software only | Reported | [P][D] |
| Encoding/decoding losses (quantization, compression) | Reported structure / inferred detail | [D][I] |
| Sensory channel configuration space (8 place choices; 37 rate settings if integer-quantized); motor ~1 bit direction | Configuration-space cardinality, not transmitted bits (Section 2.4) | [I][U] |
| Sparsity vs 1,600-pixel RL baselines | Reported | [F] |
| Sensitivity to symmetry / dead regions / cell source | Reported | [D][F] |
| Bias mitigations (layout, blinding, controls) | Reported | [D] |
| Software solved everything but the control policy | Reported (explicit in paper) | [D] |
| Ball y-velocity not explicitly encoded | Inferred | [I] |
| Exact bit capacities / information rates | Not established (rate quantization unknown; capacity ≠ bandwidth) | [U] |

---

## 6. Consolidated unknown implementation details

This is the master list of implementation details that a complete software reimplementation would need but that this document cannot fix. It consolidates the per-section "reported versus unknown" tables. Three categories are distinguished, and each item should be read against them:

1. **Not established by the reviewed sources** — the reviewed text sources (Neuron paper, preprint, follow-up) do not establish the detail (e.g., gain formula, blinding duration, event semantics). Most items below fall in this category.
2. **Not recovered during the text-only investigation** — the detail is known or likely to exist in sources this pass could not read as text (figure images such as Kagan et al. Figure 4D and supplementary Figures S2-S5; supplementary text). These are candidates for future visual inspection, not necessarily absent.
3. **Genuinely undocumented** — not known to exist in any public source (e.g., DishServer's internal API, scheduling policy, or source code).

For each item: what is unknown, why it matters for a reimplementation, and what (if anything) is known. Items are **not** guessed here; a reimplementer must choose values and document them as their own assumptions. No item should be read as definitively "unpublished" unless it falls in category 3.

### 6.1 Pong environment

- **Field dimensions** (play-area size in pixels or any unit). *Why it matters:* collision boundaries and ball/paddle travel. *Known:* a bounded 2D rectangle [D]; the follow-up's RL baselines used 40 × 40 pixels, but that is a reimplementation, **not** a DishBrain value [F].
- **Ball size, paddle length, paddle travel range.** *Why it matters:* collision geometry and interception tolerance. *Known:* the paddle translates up/down along one edge [D].
- **Ball speed (exact value).** *Why it matters:* timing and time-to-impact. *Known:* "fixed speed" [D]; magnitude unpublished.
- **Ball reflection law at the paddle.** *Why it matters:* outgoing trajectory after an interception (conventional Pong varies angle by strike point). *Known:* the ball "bounces" off the paddle [D]; the law is unpublished.
- **Serve position at rally start.** *Why it matters:* initial conditions. *Known:* served on a **random vector** (direction) [D]; position unpublished.
- **Paddle velocity / step size** (pixels or units per 10 ms). *Why it matters:* how far the paddle moves per control interval, and thus how the binary direction becomes motion. *Known:* the paddle moves up/down [D] and in discrete pixel steps [F]; the per-update step is unpublished.

### 6.2 Sensory encoding

- **Exact ball-y → electrode mapping** (bin boundaries, topographic spacing, index assignment). *Why it matters:* what the culture perceives as "ball position." *Known:* 8 electrodes, topographic, place-coded [D][F]; the mapping function is unpublished.
- **Whether the encoding is ball-relative-to-paddle (Reading A) or absolute ball position (Reading B).** *Why it matters:* whether the culture receives closed-loop error feedback or only ball position. *Known:* the text supports both; both readings are documented in Section 2.2 and **not** resolved.
- **Sensory pulse width / charge per phase.** *Why it matters:* stimulation strength and neural effect. *Known:* "short square bi-phasic pulse," 75 mV [D]; phase durations unpublished.
- **Rate quantization** (continuous vs. integer Hz). *Why it matters:* precision of the rate code. *Known:* linear 4-40 Hz [D]; quantization unpublished.
- **Stimulation scheduling semantics** (pending-event behavior on electrode/rate change, phase continuity, cancellation and rescheduling when sensory and feedback patterns switch; randomization of unpredictable feedback). *Why it matters:* timing of delivered pulses relative to game events. *Known:* 20 kHz countdown sequencer [D][P]; semantics not established by the reviewed sources; no particular randomization algorithm assumed.
- **Exact spatial layout of the 8 electrodes on the MEA.** *Why it matters:* the topographic arrangement. *Known:* shown in the paper's figures (Kagan et al. Figure 4D) as images; not recoverable from text.
- **Whether the 8 stimulation electrodes are among the 626 recorded electrodes.** *Why it matters:* whether stimulation directly enters the recording. *Known:* not specified.

### 6.3 Motor decoding

- **Exact spatial geometry of the four motor regions** (positions, shapes, and which physical regions belong to region 1 vs. region 2). *Why it matters:* which activity drives the paddle. *Known:* "Configuration 3," a counterbalanced split layout [D][F]; geometry is in figure images.
- **Exact gain function** (the correction factor as a function of rate relative to the 20 Hz target). *Why it matters:* how baseline asymmetry is compensated, and thus the decoder's sensitivity. *Known:* qualitative rule only — above 20 Hz → factor > 1, below 20 Hz → factor < 1, target 20 Hz [D]; the algebraic form is unpublished.
- **Tie handling, silence handling, hysteresis / dead zone.** *Why it matters:* behavior at the decision boundary and when the culture is quiet. *Known:* not specified; the published mitigation for baseline asymmetry is the gain.
- **Relationship between the envelope-proportional threshold and the 6-sigma criterion.** *Why it matters:* spike-detection sensitivity. *Known:* both descriptions exist (Neuron STAR Methods vs. follow-up / MaxLab assay); their relationship is unspecified.
- **Exact EXP3 loss algebraic form.** *Why it matters:* pilot-stage layout selection. *Known:* printed as `L_i = min(score_i, 10)/10 − 1` with the fraction arrangement garbled in the available text; the intent is a bounded loss favoring longer rallies [D].
- **Spike event semantics** (signal used for threshold comparison, polarity, distinct-event/duplicate-suppression rules, persistent filter state). *Why it matters:* what counts as a detected spike. *Known:* reported filter chain and envelope-proportional threshold [D], plus a 6-sigma relative-activity criterion in the follow-up [F]; event semantics not established by the reviewed sources.
- **Whether the gain is computed once or updated during gameplay.** *Why it matters:* decoder drift behavior. *Known:* qualitative rule only [D] (Task 02, Section 6.3).

### 6.4 Closed loop and timing

- **Feedback-phase unknowns** (game-physics progression, paddle movement, and decoder consumption during the 100 ms / 4 s / 4 s phases; whether Silent includes a separate rest after the withholding period; sensory-encoding resumption semantics). *Why it matters:* phase semantics. *Known:* phase durations reported [D]; intra-phase behavior unpublished.
- **Formal scheduling policy / ordering guarantees** among the four asynchronous components. *Why it matters:* real-time correctness under load. *Known:* asynchronous components [P], a sample-synchronized sequencer [D], and a 10 ms game tick [D]; no formal policy is published.
- **Blinding duration** (the "configurable number of samples" ignored after stimulation). *Why it matters:* how long the readout is suppressed. *Known:* command-count blinding, configurable [D]; the value is not established by the reviewed sources.
- **Rest-period length after unpredictable feedback.** *Why it matters:* feedback timing. *Known:* 4 seconds as reported [D]; described as "configurable."
- **DAC resolution and exact stimulation waveform parameters.** *Why it matters:* stimulation fidelity. *Known:* biphasic, 75/150 mV [D]; resolution and phase widths unpublished for DishBrain.

### 6.5 System configuration

- **Session length.** *Why it matters:* the experimental protocol. *Known:* approximately 20 minutes (T1 = 0-5 min, T2 = 6-20 min [D]; the follow-up states 20 minutes [F]).
- **Cell counts.** *Known:* approximately 800,000 primary mouse cells, or about 10^6 hiPSC-derived cells, per MEA (Task 02; DishBrain paper).
- **Motor layout consistency.** *Known:* Configuration 3 was locked in for all cultures in the main study [D].

**Reimplementation guidance.** A faithful reimplementation can fix everything tagged [D]/[P]/[F] above and must **choose and document** every [U] item. Because several [U] items (field size, paddle step, reflection law, gain formula, y-mapping) materially change the dynamics, a reimplementation should treat them as a parameter sweep rather than a single guessed value, and should report results as sensitive to those choices.

---

## References

**[D]** Kagan, B.J., Kitchen, A.C., Tran, N.T., Habibollahi, F., Khajehnejad, M.A., Parker, B.J., Bhat, A., Rollo, B., Razi, A. & Friston, K.J. (2022). In vitro neurons learn and exhibit sentience when embodied in a simulated game-world. *Neuron* 110(23):3952-3969.e8. doi:10.1016/j.neuron.2022.09.001. (Main text and STAR Methods; open access. Authoritative source for the DishBrain experimental configuration.)

**[P]** Kagan, B.J., Kitchen, A.C., Tran, N.T., Parker, B.J., Bhat, A., Rollo, B., Razi, A. & Friston, K.J. In vitro neurons learn and exhibit sentience when embodied in a simulated game-world. bioRxiv 2021.12.02.471005 (v2). (Preprint of the same work; source of the detailed DishServer four-component architecture caption, Figure 4, and of the Pilot-1 description that conflicts with the Neuron version.)

**[F]** Khajehnejad, M., Habibollahi, F., Paul, A., Razi, A. & Kagan, B.J. (2024). Biological Neurons Compete with Deep Reinforcement Learning in Sample Efficiency in a Simulated Gameworld. arXiv:2405.16946. (Follow-up by overlapping authors, Cortical Labs / Monash. Corroborating description of the encoding (rate = x, place = y) and the counterbalanced motor summation. Its reinforcement-learning reimplementation choices — e.g., the 40 × 40 pixel environment and the 8-equal-segment y mapping — are **distinguished** from DishBrain's actual implementation throughout this document. A peer-reviewed version of this study is available as [F2]; see that entry for the targeted comparison performed in Revision Task 03.)

**[F2]** Khajehnejad, M., Habibollahi, F., Loeffler, A., Paul, A., Razi, A. & Kagan, B.J. (2025). Dynamic Network Plasticity and Sample Efficiency in Biological Neural Cultures: A Comparative Study with Deep Reinforcement Learning. *Cyborg and Bionic Systems* 6:0336. doi:10.34133/cbsystems.0336; PMC12320521. (Peer-reviewed version of [F]. Targeted comparison for Revision Task 03: its Materials and Methods corroborate the reported DishBrain details cited under [F] — 4-40 Hz rate coding (x-axis), place coding over 8 topographically organized electrodes (y-axis), 75 mV sensory / 150 mV unpredictable / 75 mV predictable amplitudes, 4 s unpredictable feedback + 4 s configurable rest, 100 ms predictable feedback replacing sensory information, the Bessel filter chain with envelope-proportional threshold plus a "6 sigma greater than background noise" relative-activity criterion, counterbalanced motor summation, ~5 ms spike-to-stim latency, 1,024 channels at 20 kHz. It introduces no DishBrain implementation details that resolve the [U] items below; its RL input designs (40 × 40 image; 8-equal-segment y mapping; integer [4, 40] values) remain reimplementation choices, not statements about DishBrain.)

**Hardware context.** Hardware facts (MaxOne chip, 26,400 electrodes, 1,024 recording channels, 32 stimulation buffers, 20 kHz sampling, electrode geometry) are described in Task 02 (`02-dishbrain-hardware.md`), which cites Müller, J., et al. (2015). High-resolution CMOS MEA platform to study neurons at subcellular, cellular, and network levels. *Lab on a Chip* 15(13):2767-2780 for the MaxWell CMOS MEA platform.

**Sources partially usable / not recovered as text.** The DishBrain paper's figures and supplementary figures (Kagan et al. Figure 4D, the electrode-layout schematic; supplementary Figures S2-S5, including the alternative motor configurations) are images whose exact geometry could not be recovered in this text-only pass; they are candidates for future visual inspection and their content must not be assumed absent. The official supplementary text (Supplementary Text 1, referenced by the preprint) could not be located as accessible text. The DishServer source code is proprietary to Cortical Labs and has not been published; no public repository was found. Details in these categories are tagged as not recovered or unresolved, not as genuinely unpublished.

---

*End of Research Task 03. This document reconstructs the computational interface — the Pong environment, the sensory encoder, the motor decoder, and the closed loop — of the original DishBrain Pong experiment, to the extent permitted by the published evidence. It does not design the corresponding 2048 encoder or decoder.*