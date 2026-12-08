# Biological Computing Fundamentals

**The biological substrate of in vitro neuronal networks: from single neurons to plastic networks and closed-loop interaction**

Prepared for the CL2048 project (Cortical Labs CL1). This is Research Task 01. It explains the biology that a biological computing system has to work with, before any attempt is made to have a neuronal network learn a task such as 2048.

---

## 0. How to read this document

**Audience.** Experienced software and infrastructure engineers with no formal neuroscience training. Software analogies are used throughout, and every analogy is followed by an explicit statement of where it breaks down.

**Progression.** The document builds from the single neuron (Section 1), to networks of neurons (Section 2), to how networks change over time, i.e. plasticity (Section 3), to how those networks are grown and maintained in vitro (Section 4), to how they compute (Section 5), and finally to how we talk to them electrically (Section 6). Section 7 synthesizes everything into the specific context of DishBrain and what it implies for a 2048-style task. A glossary, a list of unresolved questions, and a full reference list follow.

**Evidence tags.** Every significant claim carries a tag so that established biology is never confused with a hypothesis or a contested interpretation. A tag covers exactly the claim it marks: where a paragraph mixes claim types — e.g., an observed result whose mechanism is inferred — the individual claims carry their own tags and references rather than inheriting a paragraph-level one:

| Tag | Meaning |
|---|---|
| **[Established]** | A mechanism that is well characterized and reproducibly demonstrated in the literature. |
| **[Observed]** | An experimental observation, often in a specific preparation; true as measured, but preparation-dependent. |
| **[Theory]** | A theoretical framework or interpretation that organizes observations but is not itself a measured mechanism. |
| **[Contested]** | A claim that is actively disputed in the literature. |
| **[Open]** | An unresolved scientific question; no consensus answer exists. |

**Scope limits.** This document does not design or implement the 2048 system. Detailed hardware implementation of stimulation and recording electronics is also out of scope; Section 6 introduces electrical interaction conceptually and uses the DishBrain and CL1 platforms only as concrete examples.

---

## 1. The individual neuron

The neuron is the basic computational unit. Everything in a biological computing system ultimately reduces to the behavior of these cells and the connections between them.

### 1.1 Structure and function

A typical neuron has five functional parts **[Established]** (see Figure 1):

- **Dendrites.** A bushy tree of processes that *receive* signals from other neurons. A single cortical pyramidal neuron can receive on the order of thousands of synaptic inputs. Dendrites are not passive wires: they contain voltage-gated channels and can locally amplify or suppress incoming signals.
- **Soma (cell body).** Contains the nucleus and organelles. It integrates the incoming dendritic signals and is the site of protein synthesis.
- **Axon hillock (trigger zone).** The junction between soma and axon. It has a high density of voltage-gated sodium channels and acts as the decision point: if the integrated input depolarizes the membrane here past threshold, an action potential is initiated.
- **Axon.** A single long process that *conducts* the action potential away from the soma toward other cells. Many axons are wrapped in **myelin**, an insulating sheath, which allows the spike to jump between gaps (nodes of Ranvier) in a process called **saltatory conduction**, greatly increasing speed.
- **Axon terminals (synaptic boutons).** The branches at the far end of the axon. When an action potential arrives, these release neurotransmitter into the **synapse**, the junction with the next cell.

```
                Dendrites  (receive; thousands of synapses)
                   \ | /
        ____________\|/____________
       /                           \
      |   Soma (cell body)          |
      |   integrates inputs,        |--- Axon hillock (trigger zone,
      |   contains nucleus          |     decision point)
       \___________________________/       |
                                           |  Axon (conducts the spike)
                                           |  ~~~~ myelin ~~~~
                                           |   (saltatory conduction)
                                            \
                                             \___ Axon terminals
                                                  (release neurotransmitter
                                                   at synapses onto the
                                                   next neuron's dendrites)
```

*Figure 1. Canonical neuron structure. Signal flows dendrite -> soma -> axon hillock -> axon -> terminals -> (chemical synapse) -> next neuron.*

**Software analogy.** Think of a neuron as a function with many inputs (dendrites), a local accumulator (soma), a threshold gate (axon hillock), a broadcast channel (axon), and an output API (synaptic terminals).

**Where the analogy breaks.** A real neuron is analog and spatial. Inputs arrive at different locations on the dendritic tree at different times, and the cell computes a nonlinear, location-dependent weighted sum, not a simple sum. The "output API" is chemical and modulatory, not a clean function call, and the same cell simultaneously receives, computes, broadcasts, and *changes its own wiring* (Section 3).

### 1.2 Membrane potential

The resting neuron maintains a voltage difference across its membrane, typically about **-70 mV** (inside negative relative to outside) **[Established]**. This **resting membrane potential** is maintained by three things:

1. **Ion concentration gradients.** Sodium (Na+) is concentrated outside the cell; potassium (K+) inside; chloride (Cl-) outside; calcium (Ca2+) much higher outside. These gradients are the stored energy, like a charged capacitor.
2. **Selective permeability.** At rest the membrane is most permeable to K+ (via leak channels), so the resting potential sits near the K+ equilibrium potential.
3. **The Na+/K+ ATPase pump.** This actively exports 3 Na+ and imports 2 K+ per ATP, maintaining the gradients and contributing a small direct current. It is the "power supply" that keeps the battery charged.

The voltage across the membrane is thus an electrochemical state, and any change in ion flow changes it. This is the fundamental signal of the neuron.

### 1.3 Action potentials

An **action potential** (spike) is a rapid, all-or-none reversal of membrane potential **[Established]**, quantitatively described by the Hodgkin-Huxley model (Hodgkin & Huxley, 1952) [1]:

```
 Membrane potential (mV)
  +40 |         /\
      |        /  \
    0 |       /    \        rising phase: Na+ channels open, Na+ rushes in
      |      /      \       falling phase: K+ channels open, K+ rushes out
  -70 |-----/        \__________
      |    ^ threshold          \____ after-hyperpolarization / refractory ____
      |
      +---------------------------------------------------------> time (ms)
```

*Figure 2. The action potential waveform. Threshold is the crossing point that commits the cell to fire.*

The sequence:

1. **Rest.** Membrane at about -70 mV.
2. **Depolarization to threshold.** Excitatory inputs raise the membrane potential; if the axon hillock reaches threshold (roughly -55 mV), voltage-gated Na+ channels open.
3. **Rising phase.** Na+ floods in, driving the potential up toward +40 mV. This is a positive feedback loop: depolarization opens more Na+ channels.
4. **Falling phase.** Na+ channels inactivate and voltage-gated K+ channels open; K+ flows out, repolarizing the membrane.
5. **After-hyperpolarization.** K+ channels close slowly, briefly driving the potential below rest.

Two properties matter for computing:

- **All-or-none.** Once threshold is crossed, the spike is stereotyped. Its amplitude does not encode stimulus strength. Information is therefore carried by spike *timing* and spike *count*, not spike size (Section 5).
- **Refractory periods.** Immediately after a spike, the cell cannot fire again at full strength (**absolute refractory period**, while Na+ channels are inactivated), and then needs a stronger-than-usual stimulus (**relative refractory period**). This limits maximum firing rate (often a few hundred Hz) and enforces a minimum interval between spikes, which is a real constraint on temporal coding.

**Software analogy.** A spike is like a digital pulse or an interrupt: a stereotyped event with a timestamp. The all-or-none property makes neurons look "digital," which is why spike-based models are attractive for neuromorphic computing.

**Where the analogy breaks.** Between spikes the cell is deeply analog and continuously integrating. The "digital pulse" is just the visible tip of a continuous electrochemical process, and the refractory period is a hard physical timing constraint with no clean equivalent in software.

### 1.4 Electrical and chemical signaling

Neurons communicate in two ways **[Established]**:

- **Electrical synapses (gap junctions).** Ions flow directly between cells through connexon channels. Very fast, bidirectional, little processing. Common in circuits that need synchrony.
- **Chemical synapses.** The dominant mode in the brain and the one relevant to cultures. An arriving action potential opens voltage-gated Ca2+ channels at the terminal; Ca2+ influx triggers vesicles to fuse and release **neurotransmitter** into the synaptic cleft; the transmitter binds receptors on the postsynaptic cell, opening ion channels (ionotropic) or triggering second-messenger cascades (metabotropic). Chemical synapses are slower (about 0.5-5 ms delay), unidirectional, and, crucially, *modifiable*, which is the basis of learning (Section 3).

The postsynaptic response is a graded potential, not a spike:

- **EPSP (excitatory postsynaptic potential).** A depolarization that moves the cell *toward* threshold. Typically mediated by glutamate acting on AMPA and NMDA receptors.
- **IPSP (inhibitory postsynaptic potential).** A hyperpolarization that moves the cell *away* from threshold. Typically mediated by GABA.

A single EPSP is usually not enough to trigger a spike. The neuron must sum many inputs spatially (many synapses at once) and temporally (repeated inputs in quick succession) at the axon hillock. This summation is the neuron's core computation.

A notable detail: **NMDA receptors** are coincidence detectors. Their channel is blocked by Mg2+ at rest; the block is relieved only when the postsynaptic membrane is already depolarized *and* glutamate is bound. So an NMDA synapse only passes current when presynaptic release and postsynaptic depolarization coincide. This molecular coincidence detection is the leading candidate mechanism for spike-timing-dependent plasticity (Section 3.3) [9].

**Dale's principle and its limits.** The classic **Dale's principle** states that a neuron releases the same neurotransmitter at all of its synapses. It is a useful simplification, attributed to Henry Dale and formalized by Eccles (1954), but it has many exceptions: many neurons **co-release** classical transmitters with neuropeptides or even with a second classical transmitter (for example, some GABAergic interneurons also release glutamate) [Gutierrez, Baas-Thomas & Marder, 2026]. So "one neuron, one transmitter" should be treated as an approximation, not a law.

### 1.5 Excitatory and inhibitory neurons

Neurons are functionally classified by their effect on their targets **[Established]**:

- **Excitatory neurons** (most use glutamate) increase the likelihood that target cells fire.
- **Inhibitory neurons** (most use GABA) decrease it. Inhibitory interneurons come in many subtypes and are essential for controlling the timing and spread of activity.

The balance between excitation and inhibition (**E/I balance**) is a central organizing principle of cortical circuits. Too much excitation risks runaway activity (seizure-like); too much inhibition silences the network. In vivo, this balance is tightly regulated. In vitro, it develops over time and is, importantly, *different during early development*: GABA can be **depolarizing (excitatory)** in immature neurons because intracellular Cl- is high, and only becomes inhibitory later as chloride transporters mature [Ben-Ari et al., 2007; Ben-Ari et al., 2012]. This developmental detail matters for interpreting young cultures (Section 4).

### 1.6 Spike generation and propagation, summarized

The full chain of events in one neuron:

```mermaid
flowchart LR
    A[Synaptic inputs<br/>EPSPs and IPSPs] --> B[Dendritic integration]
    B --> C{"Axon hillock<br/>threshold?"}
    C -- yes --> D[Action potential<br/>all-or-none spike]
    C -- no --> E[Subthreshold decay<br/>keep integrating]
    D --> F[Axon conduction<br/>saltatory if myelinated]
    F --> G["Terminal Ca2+ influx"]
    G --> H[Neurotransmitter release]
    H --> I[Postsynaptic receptors]
    I --> A
```

*Figure 3. The life of a spike in one neuron. The loop back to the start is the recurrence that makes networks dynamic.*

**The single most important idea for biological computing.** A neuron is a recurring, adaptive, analog-digital hybrid unit. It integrates graded analog inputs, emits a stereotyped digital spike, and the act of firing changes the strength of its own synapses. Neither "analog integrator" nor "digital pulse" alone captures it.

---

## 2. Biological neuronal networks

A dish of neurons is not a collection of isolated cells; it is a self-organizing network. This section explains how that network forms and behaves.

### 2.1 Prerequisite vocabulary

Three terms are used throughout and defined here in full in Section 4:

- **Culture.** Neurons grown outside the body, typically dissociated from embryonic or stem-cell-derived tissue and plated on a substrate.
- **DIV (days in vitro).** Age of the culture, counted from plating. Developmental stage is almost always specified in DIV.
- **MEA (microelectrode array).** A chip with an array of small electrodes on which the culture grows; the electrodes both record electrical activity and deliver stimulation. **HD-MEA** (high-density MEA) packs tens of thousands of electrodes.

### 2.2 How neurons establish connections

In vivo, neurons extend axons and dendrites along molecular guidance cues to form specific wiring. In dissociated culture, this precision is lost, but a different kind of self-organization takes over **[Established]**:

1. **Plating and adhesion.** Cells are plated on a coated surface (poly-D-lysine or polyethyleneimine plus laminin) that promotes adhesion.
2. **Neurite outgrowth.** Within hours to days, neurons extend neurites that wander and contact neighboring cells.
3. **Synaptogenesis.** Contact points become synapses. Which cells connect is driven largely by geometry (who is near whom) and by activity.
4. **Activity-dependent refinement.** Connections that are repeatedly co-active are strengthened; unused ones weaken or are pruned. This is the developmental window in which Hebbian and homeostatic mechanisms (Section 3) shape the network.

The result is a dense, locally connected, recurrent network whose exact wiring depends on plating density, substrate, and stochastic growth. Two cultures from the same source are never identical (Section 4.5).

**Software analogy.** Imagine a peer-to-peer network where nodes spontaneously discover neighbors by proximity, then tune their link weights based on traffic patterns, with no central configuration.

**Where the analogy breaks.** The "topology" is physical and grows in 3D-like clusters even on a 2D chip; link weights change continuously and locally without any global protocol; and the same activity that carries information also *rewires* the network. There is no separation between the routing table and the data.

### 2.3 Spontaneous neural activity

A culture in a dish has no eyes, no ears, no limbs. Yet it is never silent. Even without any external input, neuronal cultures develop **spontaneous activity** **[Observed]**:

- **Early stage (first days after plating).** Little or no organized activity; mostly isolated, irregular spikes.
- **Onset of synchronous bursting.** As synapses form, the network begins to produce **synchronized bursts**, periods where many neurons fire together. In primary rodent cortical cultures this typically emerges around **DIV 10-14** [Kamioka et al., 1996; Maeda, Robinson & Kawana, 1995; Kagan et al., 2022]. In the DishBrain work, primary mouse cortical cultures began upregulating spontaneous activity and synchronized firing around DIV 10 [Kagan et al., 2022].
- **Human iPSC-derived cultures mature more slowly.** In the same study, hiPSC-derived cortical neurons differentiated by dual SMAD inhibition (DSI) did not show synchronized bursting until about **DIV 73-80**, while a faster NGN2 direct-differentiation protocol produced activity between roughly **DIV 14 and 24** [Kagan et al., 2022].

This spontaneous activity is not noise to be ignored. It is the network's "idle" dynamics, and it is the raw material that closed-loop stimulation shapes (Sections 3.7 and 6.4).

### 2.4 Network bursts and synchronization

Cortical cultures produce a remarkably rich repertoire of burst patterns **[Observed]**:

- **Synchronous bursting.** Whole-network or large-population bursts, the classic signature of a maturing culture [Kamioka et al., 1996; Wagenaar, Pine & Potter, 2006].
- **Persistent dynamic attractors.** The activity of a culture settles into repeating spatiotemporal patterns that persist over time, like "activity motifs" the network falls into and out of [Wagenaar, Nadasdy & Potter, 2006].
- **Neuronal avalanches.** Spontaneous activity propagates as cascades whose sizes follow a power-law distribution, a signature often interpreted as the network operating near a **critical point**, a state with maximal dynamic range and information transmission [Beggs & Plenz, 2003].

Synchronization is a double-edged property. Moderate synchronous bursting reflects healthy network coupling, but excessive, hypersynchronous activity is epilepsy-like and is a known failure mode of cultures and of closed-loop stimulation experiments.

### 2.5 Excitation-inhibition balance in networks

At the network level, E/I balance (Section 1.5) determines whether the culture settles into irregular asynchronous activity, balanced bursts, or runaway synchrony. Homeostatic mechanisms (Section 3.5) push the network toward a stable firing regime. In young cultures, where GABA can still be excitatory, the effective balance is shifted toward excitation, which contributes to the intense early synchrony seen during development [Ben-Ari et al., 2007; Ben-Ari et al., 2012].

### 2.6 Emergent network behavior

The whole network does things no single neuron does **[Observed and Theory]**:

- **Collective dynamics.** Bursts, avalanches, and attractors are population-level phenomena; they are not properties of any one cell.
- **Self-organization.** The network spontaneously differentiates regions of higher and lower activity. In DishBrain, cultures self-organized activity around fixed "motor" and "sensory" electrode regions, and performance depended on how symmetric that self-organization was [Kagan et al., 2022].
- **Information at the population level.** The information content of a single spike depends on its timing, the network's context, and the encoding scheme — spike trains can carry substantial information when temporal structure is exploited [Strong et al., 1998] — but the most robust meaning in most settings is read from the coordinated activity of many neurons (Section 5).

**Critical caveat.** Emergent network behavior is real and measurable, but interpreting it as "intelligence," "intent," or "sentience" is a theoretical and contested step, not a measurement. The DishBrain authors frame their results through the free-energy principle and use the term "sentience"; this interpretation is explicitly disputed (Section 7 and [Balcı et al., 2023]).

### 2.7 Individual activity versus population dynamics

This distinction is central to biological computing and to the DishBrain result:

| Level | What it is | What it tells you | Limitation |
|---|---|---|---|
| Single neuron | Action potentials of one cell | Biophysics, firing rate, burst structure | Says little about computation; too noisy alone |
| Local population | Multi-electrode activity in one region | Synchrony, local fields, functional coupling | Still a coarse average over many cells |
| Whole network | Activity across the full array | Attractors, avalanches, self-organized regions, task-relevant dynamics | Averages away cellular detail; hard to attribute to specific cells |

DishBrain deliberately operates at the population level. It does not identify or control individual neurons; it reads aggregate activity over predefined electrode regions and writes stimulation back to other regions [Kagan et al., 2022]. This is both its practical constraint and, arguably, its biological realism: real brains also compute at the population level.

---

## 3. Neuroplasticity

Plasticity is the ability of synapses and networks to change their strength in response to activity. It is the mechanism by which a biological network can "learn," and it is the single most important property for any attempt to train a culture on a task. This section separates mechanisms that are well established in cultures from those studied mainly in intact brains, and flags what has and has not been demonstrated in the DishBrain system specifically.

### 3.1 Synaptic plasticity: the general idea

**[Established]** Synaptic strength is not fixed. When two neurons are active together, the connection between them can be strengthened; when they are active out of sync or uncorrelated, it can weaken. This is the cellular basis of memory and learning, and it is what makes a culture a trainable substrate rather than a fixed random network.

There are two broad families, and a biological computing system has to cope with both at once:

- **Correlation-based (Hebbian) plasticity.** Changes depend on the *relationship* between pre- and postsynaptic activity. This is the "learning" component.
- **Homeostatic plasticity.** Changes that stabilize the neuron's or network's overall activity level. This is the "stabilization" component that prevents Hebbian learning from running away.

Real networks use both simultaneously (Section 3.5).

### 3.2 Hebbian learning

**[Established]** Donald Hebb proposed in 1949 that when a presynaptic neuron repeatedly and persistently takes part in firing a postsynaptic neuron, the synapse between them is strengthened. This is popularly summarized as "cells that fire together, wire together" [Hebb, 1949].

Hebbian learning is *correlation-based*: it strengthens synapses whose inputs are correlated with the postsynaptic cell's output. It is unsupervised, local, and does not require a teacher or an explicit error signal. This is a key difference from backpropagation in artificial networks (Section 5.7).

**Software analogy.** Hebbian learning is like a recommendation system that strengthens the connection between items that are frequently seen together, with no labels and no central trainer.

**Where the analogy breaks.** Hebbian change is local (only the pre- and postsynaptic cells matter), analog, and always paired with homeostatic counter-pressure. It also does not distinguish "correct" from "incorrect" by itself; it only reinforces co-activation, so it needs additional gating signals (Section 3.3) or homeostatic control (Section 3.5) to be useful.

### 3.3 Spike-timing-dependent plasticity (STDP)

**[Established]** Hebb's idea was refined into **spike-timing-dependent plasticity (STDP)**: the direction of change depends on the precise *timing* of pre- and postsynaptic spikes, within a window of a few tens of milliseconds [Bi & Poo, 1998; Markram, Lübke, Frotscher & Sakmann, 1997].

```
Synaptic change vs. spike timing (Bi & Poo, 1998)

  Presynaptic fires FIRST, then postsynaptic (causal order):
      pre ---[ a few ms ]---> post      =>   LTP  (strengthening)

  Postsynaptic fires FIRST, then presynaptic:
      post ---[ a few ms ]---> pre       =>   LTD  (weakening)

  Window is roughly +/- 20-50 ms. Outside the window, little or no change.
  The asymmetry (LTP for pre-before-post) implements a crude causal-learning rule.
```

*Figure 4. The STDP window. Causal spike order strengthens the synapse; reverse order weakens it.*

STDP was first demonstrated in cultured hippocampal neurons and in acute brain slices [Bi & Poo, 1998; Markram et al., 1997], and has since been observed in vivo. Its leading molecular candidate is the NMDA receptor coincidence detection described in Section 1.4: the receptor only passes current when presynaptic glutamate release coincides with postsynaptic depolarization.

STDP matters for biological computing because it is a *local, unsupervised, causal* learning rule. A network can, in principle, learn temporal relationships in its input without any external reward signal. Whether STDP operates with slice-like precision inside a closed-loop culture such as DishBrain is not directly established (Section 3.9 and Section 7).

### 3.4 Long-term potentiation and long-term depression (LTP and LTD)

**[Established]** **LTP** is a persistent strengthening of a synapse after high-frequency or correlated activity; **LTD** is a persistent weakening. LTP was first described by Bliss and Lømo in the dentate gyrus of anesthetized rabbits in 1973 [Bliss & Lømo, 1973], and is now understood as a canonical model of synaptic memory. A half-century later it remains one of the most-studied forms of plasticity [Caya-Bissonnette & Béïque, 2024].

Core mechanisms **[Established]**:

- LTP induction often requires Ca2+ influx through NMDA receptors (the coincidence detector).
- Ca2+ triggers cascades (e.g., CaMKII) that insert more AMPA receptors into the postsynaptic membrane, strengthening the synapse.
- LTD is associated with lower Ca2+ signals and removal of AMPA receptors.
- Both can be input-specific (only the active synapses change) and can persist for long periods.

LTP and LTD have been demonstrated in brain slices and in cultured neurons, and STDP (Section 3.3) is one specific timing-dependent way to induce them.

### 3.5 Homeostatic plasticity

**[Established]** Pure Hebbian learning is unstable: strengthened synapses drive more firing, which strengthens them further, until the network saturates or seizures. Biological networks counter this with **homeostatic plasticity**, which scales synaptic strength up or down to keep each neuron's activity near a set point [Turrigiano et al., 1998; Turrigiano & Nelson, 2000].

The best-characterized form is **synaptic scaling**: when a neuron is chronically over-active, it scales down the strength of all of its excitatory synapses; when under-active, it scales them up. This was first identified in cultured neocortical neurons [Turrigiano et al., 1998].

```mermaid
flowchart LR
    A[Neuron firing rate] --> B{Compare to<br/>target set point}
    B -- too high --> C[Scale synapses DOWN]
    B -- too low --> D[Scale synapses UP]
    C --> E[Activity returns toward set point]
    D --> E
    E --> A
```

*Figure 5. Homeostatic synaptic scaling as negative feedback. It stabilizes the network so Hebbian learning can operate without runaway.*

Homeostatic plasticity is the reason a culture can be stimulated for long periods without burning out. It is also why the DishBrain authors describe their results as an interplay of "Hebbian and homeostatic plasticity" [Kagan et al., 2022].

**Software analogy.** Homeostasis is like an automatic gain control or a load balancer that keeps each node within a healthy operating range while the application layer (Hebbian learning) optimizes.

**Where the analogy breaks.** The "set point" is itself dynamic and activity-dependent, and the scaling is global across a neuron's synapses rather than targeted, so it can partially undo specific Hebbian changes. The two mechanisms are in constant tension, not stacked in clean layers.

### 3.6 Structural plasticity

**[Established]** Beyond changing synaptic strength, neurons can physically rewire: dendritic spines (the small protrusions that receive most excitatory synapses) grow, retract, split, and merge over timescales from minutes to days [Holtmaat & Svoboda, 2009; Caroni, Donato & Muller, 2012]. New synapses can form and old ones be eliminated, and this structural change underlies longer-term learning and development.

Structural plasticity is best characterized in intact nervous systems using in vivo imaging [Holtmaat & Svoboda, 2009]. In culture, spine dynamics can be imaged, but they are less systematically characterized, and they are not measured in DishBrain.

### 3.7 Adaptation to external stimulation

**[Observed]** Neuronal cultures adapt to repeated and contingent electrical stimulation. This is the experimental bridge between plasticity theory and closed-loop computing:

- Closed-loop multi-electrode stimulation can suppress or enhance spontaneous bursting in cortical cultures [Wagenaar, Madhavan, Pine & Potter, 2005].
- Spatio-temporal stimulation patterns can shape the behavior of an embodied cortical network in a goal-directed task [Bakkum, Chao & Potter, 2008].
- Embodied networks can be shaped toward adaptive goal-directed behavior through training stimuli [Chao, Bakkum & Potter, 2008].
- In DishBrain, functional plasticity was significantly *increased* during gameplay compared with rest, and the authors interpret the predictable-versus-unpredictable stimulation as stabilizing and destabilizing connectivity respectively [Kagan et al., 2022].

The general principle, stated precisely: **lasting plasticity does not require contingency** — classic induction protocols drive persistent changes without any behavioral association (high- and low-frequency stimulation producing LTP/LTD in slices and cultures) [Bliss & Lømo, 1973; Citri & Malenka, 2008]. What contingency adds is a different property: a *relationship between the network's own activity and its consequences*, which is what lets stimulation shape behavior toward a goal. In the embodied-culture studies above, adaptation was measured functionally (burst rates, task performance); attributing it to specific synaptic mechanisms is inferential (Section 3.9) [Theory]. DishBrain's own result is task-specific: among its feedback conditions, only the electrical-stimulation (Stimulus) protocol produced statistically significant within-session improvement in average rally length; the withholding-based (Silent) condition nevertheless outperformed No-feedback at later timepoints [Kagan et al., 2022]. Both properties matter for any training protocol (Section 6.4).

### 3.8 Learning retention and forgetting

**[Observed and Open]** How long a culture "remembers" depends on the mechanism and the cell type:

- Within a session, closed-loop training can produce changes that persist for minutes to hours [Bakkum et al., 2008].
- Across days, retention is weaker. In DishBrain, within-session learning was well established, but between-session learning over multiple days was *not* robustly observed; cultures appeared to relearn associations with each new session. The authors note this is expected for cortical cells, which in vivo are not specialized for long-term memory [Kagan et al., 2022].
- In vivo, durable long-term memory typically involves systems and processes that a cortical monolayer lacks or cannot exhibit (e.g., hippocampal-neocortical consolidation, neuromodulatory gating, sleep-dependent consolidation) (Section 4.7).

So the defensible statement is narrower than "cultures forget." DishBrain did not demonstrate robust between-session retention, and the systems that make in vivo memory durable are absent from cortical cultures. But the absence of between-session learning in one experiment does not establish a fundamental inability to retain information over longer periods: cultured networks can sustain stable spatiotemporal activity patterns over extended periods [Wagenaar, Nadasdy & Potter, 2006], and learning-associated structural changes can be long-lived [Caroni, Donato & Muller, 2012]. Whether closed-loop task learning can be made more persistent — through other cell types (e.g., hippocampal cultures, organoids), consolidation-promoting protocols, or external memory — is an open question, and a consequential one for any multi-session task such as 2048.

### 3.9 What is and is not demonstrated in cultures, and in DishBrain

This table is a guard against over-claiming. It separates mechanisms that are well established in some preparation from what has actually been shown in the DishBrain system. **Do not assume that every known biological learning mechanism is present or experimentally demonstrated in DishBrain.**

| Mechanism | Established in cultures / slices? | Established in intact nervous system? | Directly measured in DishBrain? |
|---|---|---|---|
| Hebbian correlation-based plasticity | Yes | Yes | No (inferred, not measured) |
| STDP | Yes (Bi & Poo 1998; Markram 1997) | Yes | No |
| LTP / LTD | Yes (slices and cultures) | Yes | No |
| Homeostatic synaptic scaling | Yes (Turrigiano 1998) | Yes | No (increased "functional plasticity" inferred) |
| Structural plasticity (spines) | Partially (imaged, less characterized) | Yes (Holtmaat & Svoboda 2009) | No |
| Neuromodulatory circuitry (dopamine, ACh inputs) | Absent in cortical culture | Yes | Not present (receptor-level responses to applied substances remain possible, Section 4.7) |
| Reward-based reinforcement (dopamine) | No | Yes | Not present; surrogate feedback used |

Two consequences for the CL2048 project:

1. The plasticity mechanisms that could make a culture trainable (Hebbian, STDP, homeostatic) are real and well established *in general*, but DishBrain did not measure them. What it measured were functional correlates — improved task performance, changed functional connectivity. Attributing those correlates to these specific mechanisms is a plausible inference [Theory], not a measurement; additional or alternative contributors (structural change, activity-dependent excitability shifts) were not excluded.
2. The reward and neuromodulatory *circuits* that drive reinforcement learning in animals are absent from a cortical culture: no dopaminergic or cholinergic input arrives. The molecular picture is different — cortical neurons can express neuromodulator receptors and signaling cascades, and substances can be applied to the medium — so cellular-level responses to dopamine remain possible in vitro. What cannot occur is circuit-level, state-dependent modulation. Any "reward" in a biological computer must therefore be implemented as an engineered surrogate (e.g., a specific stimulation pattern), not as an endogenous dopamine signal.

---

## 4. In vitro neuronal cultures

This section explains how the networks described above are actually grown, what kinds exist, and what the DishBrain cultures specifically consisted of.

### 4.1 How cultures are created and maintained

**[Established]** The general workflow for a dissociated primary or stem-cell-derived culture:

1. **Tissue source or differentiation.** Either dissect tissue from an embryo (primary culture) or differentiate pluripotent stem cells (hiPSC) into neurons in vitro.
2. **Dissociation.** Enzymatically and mechanically break tissue into a single-cell suspension.
3. **Plating.** Plate the cells onto a coated substrate. For electrophysiology, the substrate is an MEA. Coats such as poly-D-lysine (PDL) or polyethyleneimine (PEI), often combined with laminin, promote adhesion and neurite outgrowth.
4. **Maintenance.** Keep cells in nutrient medium at body temperature with controlled CO2/O2 and humidity, changing medium regularly.

Foundational and protocol references: Banker and Cowan's dispersed hippocampal culture (1977) and the Kaech-Banker protocol (2006) [Banker & Cowan, 1977; Kaech & Banker, 2006].

The DishBrain methods are a concrete example of this workflow at scale [Kagan et al., 2022]:

- **Primary mouse cortical cultures.** Cortices dissected from E15.5 mouse embryos (BL6/C57), dissociated, and approximately **800,000 cells plated per HD-MEA**. Cultures began showing spontaneous, synchronized activity around DIV 10 and were used for experiments from then on.
- **hiPSC-derived cultures.** Either dual SMAD inhibition (DSI) toward cortical neurons (about 10^6 cells per MEA, active around DIV 80) or NGN2 direct reprogramming (about 1x10^5 neurons plus 2.5x10^4 primary human astrocytes per well, active around DIV 14-24).
- **Medium and environment.** BrainPhys neuronal medium with penicillin-streptomycin, at 36 degrees C, 5% CO2, 5% O2, 80% humidity, with half the medium replaced every two days.
- **Support cells.** Astrocytes (GFAP-positive) are present and are described as critical for long-term culture functioning; no dividing cells (Ki67-negative) were observed, and glutamatergic marker vGLUT1 increased over 28 days.

### 4.2 Human-derived versus rodent-derived cultures

**[Observed]** The two main sources have different properties:

| Property | Rodent primary (e.g., mouse/rat embryo) | Human hiPSC-derived |
|---|---|---|
| Maturation speed | Faster; synchronized bursting by ~DIV 10-14 | Slower with DSI (~DIV 73-80); faster with NGN2 (~DIV 14-24) |
| Cell-type diversity | Cortical neurons plus supporting glia | Cortical neurons plus astrocytes (co-culture) |
| Availability / ethics | Embryonic tissue; ethically simpler | Stem-cell derived; "animal-free" appeal |
| Relevance to human brain | Rodent biology | Human biology, but immature (fetal-like) |

In DishBrain, human cortical cells (HCC) and mouse cortical cells (MCC) both learned, and HCC slightly outperformed MCC on average. The authors present this as the first preliminary empirical evidence supporting the hypothesis that human neurons have superior information-processing capacity, while cautioning that the finding was auxiliary and needs more work [Kagan et al., 2022].

An important caveat: hiPSC-derived cortical neurons are *immature* (they resemble fetal, not adult, human cortex). They lack the full diversity and mature physiology of adult human brain.

### 4.3 Characteristics of the cultures used in DishBrain

From the DishBrain methods [Kagan et al., 2022]:

- **Substrate.** MaxOne high-density MEA (MaxWell Biosystems, Switzerland): a CMOS-based array with approximately **26,400 platinum electrodes** spread over an **~8 mm^2** sensing area (MaxWell quotes a density of ~3,265 electrodes/mm^2). Up to **1,024 electrodes** are recorded simultaneously at **20,000 samples per second**. Stimulation was theoretically possible on up to 32 electrodes, but in practice **8 individually controlled electrodes** were used for the sensory input.
- **Electrode regions.** The 1,024 recorded electrodes were split into a **sensory area** (626 electrodes, embedded with the 8 stimulation electrodes) and **motor regions** (motor region 1 moved the paddle "up," motor region 2 moved it "down").
- **Cell counts.** ~800,000 primary mouse cells, or ~10^6 hiPSC-derived cells (DSI), or 1x10^5 NGN2 neurons plus astrocytes, per MEA.
- **Recording.** MaxLab Live software; gain 512x; 300 Hz high-pass filter; spike threshold set at six standard deviations above background noise. Daily "checkerboard" activity scans (14 configurations, 15 s each) monitored maturation.
- **Closed-loop latency.** Packet processing latency typically under 50 microseconds; spike-to-stimulus latency approximately 5 ms, dominated by hardware buffering.
- **Stimulation protocols.** Sensory (ball position) delivered at 75 mV across the 8 sensory electrodes, using place coding combined with rate coding (4 Hz when the ball was far, rising linearly to 40 Hz as it approached the paddle). "Unpredictable" feedback after a miss was 150 mV at 5 Hz for 4 s. "Predictable" feedback after a hit was 75 mV at 100 Hz for 100 ms across all 8 electrodes.

These details matter because they define the *bandwidth* of the biological computer's "senses" and "muscles": a coarse 8-electrode sensory input and a 2-region motor output.

### 4.4 Network development and maturation

**[Observed]** Cultures develop through recognizable stages:

- **Days 0-3.** Cells adhere, extend neurites, begin forming initial contacts. Little organized electrical activity.
- **Days 3-10.** Synaptogenesis accelerates; spontaneous activity appears and begins to synchronize.
- **DIV 10-14 (primary rodent).** Robust synchronized bursting emerges [Kamioka et al., 1996; Kagan et al., 2022].
- **Weeks later.** Activity stabilizes; firing rates and burst structure mature. Human DSI cultures take much longer (DIV 70-80) to reach comparable synchrony.

Maturation is usually monitored by daily activity scans (firing rate, burst frequency, spatial patterns). A culture is considered experimentally ready once it shows stable, organized spontaneous activity.

### 4.5 Biological variability

**[Observed]** No two cultures are identical. Sources of variability include:

- **Plating density and geometry.** Cell density and distribution affect network structure and activity.
- **Stochastic wiring.** Neurite growth and synapse formation are partly random, so connectivity differs between replicates.
- **Donor and batch effects.** For hiPSC, the donor line and differentiation batch matter; for primary, the embryo and dissection matter.
- **Spatial asymmetry.** DishBrain found that asymmetric spontaneous activity across the two motor regions biased paddle movement and limited performance; cultures with uneven active-cell distribution could not self-organize as well [Kagan et al., 2022].

This variability is a practical engineering constraint: results must be replicated across many biological replicates (DishBrain used dozens of cultures per condition), and single-culture results are not trustworthy.

### 4.6 Culture stability and lifespan

**[Observed]** Cultures are durable but not immortal in practice:

- Primary cortical cultures can be maintained for **months** in vitro.
- The DishBrain cultures were imaged by SEM after being maintained for **more than 3 months** and still showed dense, interconnected dendritic networks [Kagan et al., 2022].
- The CL1 platform is designed to keep neurons alive for **up to 6 months** with integrated life support.
- However, *continuous experimental use* was limited in the original DishBrain preparation: cells did not tolerate testing sessions longer than about **1.5 hours**, likely due to temperature rise, evaporation, and osmolarity changes during activity. This session limit is specific to that experimental setup and is not an established biological limit on cultures; platforms with integrated life support such as the CL1 (above) may differ. The paper also reports that cells survived stimulation "up to 3000 mV" for up to one hour without significant lasting changes to spontaneous activity [Kagan et al., 2022]; **caveat:** that value is uncertain. It exceeds the documented output range of the MaxWell platform (±1.0 V per current vendor documentation; a 2.5 V step specification in the platform paper), and possible explanations include a reported DAC-command value rather than delivered voltage, a different 2022-era hardware range, or a units error. The experiment's operational stimulation was 75-150 mV (Section 6.1). Treat the 3000 mV figure as an unresolved reported number, not an established tolerance.

So the culture is a long-lived but delicate substrate: it survives months, but the original DishBrain setup could only sustain intensive closed-loop experiments in bouts of about 1.5 hours with recovery time between them — a limitation of that preparation, not an established biological limit.

### 4.7 What is absent: no sensory organs, no motor system, no reward circuits

**[Established]** A cortical culture is a partial nervous system. It is missing most of what an intact animal has:

- **No sensory organs.** No eyes, ears, skin, or proprioceptors. The only "sensory" input is whatever the experiment engineers deliver through electrodes (Section 6).
- **No motor system.** No muscles, no limbs. The only "motor" output is the electrode activity the experiment reads out.
- **No reward or neuromodulatory *circuits*.** Cortical cultures lack the brain's long-range modulatory inputs: no dopaminergic projections from the ventral tegmental area, no cholinergic input from the basal forebrain, no noradrenergic or serotonergic tone. These inputs gate plasticity and encode reward in vivo, and at the circuit level they are simply not present in a dish. Distinguish this from the molecular level: cultured cortical neurons can express neurotransmitter and neuromodulator receptors and their intracellular signaling cascades, and substances can be added to the medium (some supplement components are themselves bioactive), so isolated cells can respond to dopamine or acetylcholine in vitro. What is missing is organized, state-dependent circuit modulation — not necessarily every receptor and cascade.
- **No body, no embodiment in the biological sense.** No metabolism-driven behavior, no homeostatic drives (hunger, pain), no lifespan clock tied to an organism.
- **No long-range, myelinated communication.** In vivo, cortex talks to thalamus, brainstem, and other cortical areas over long, myelinated tracts. A dissociated monolayer has only local, unmyelinated connections.

**Which biological properties are therefore relevant to computational experiments.** The properties that *are* present and useful:

- Recurrent, dynamic connectivity (Section 2).
- Hebbian, STDP, and homeostatic plasticity (Section 3).
- Spontaneous, self-organized activity and population dynamics (Section 2).
- Excitation-inhibition balance and the capacity for stable yet flexible dynamics.
- Responsiveness to contingent electrical stimulation (Section 6.4).

The properties that are *absent* and must be engineered around:

- Reward and motivation (no dopaminergic circuitry to deliver an endogenous reward signal; must be substituted by stimulation patterns — receptor-level responses to applied neuromodulators are a separate, possible matter, see above).
- Rich sensory-motor grounding (must be substituted by encoded electrode stimuli).
- Robust cross-session memory retention. Not demonstrated in DishBrain (Section 3.8) — an experimental observation, not an established limit; whether persistence can be promoted (other cell types, protocols, external memory) is an open design question, and 2048-style architectures should not assume retention is impossible.
- Global neuromodulation and arousal states.

This is the fundamental asymmetry of biological computing with cultures: you get a living, plastic, dynamic computational substrate, but you must supply the "senses," "motivation," and "body" yourself, as engineered electrical interfaces.

---

## 5. Biological computation

This section explains how a neuronal network processes information, and why that is fundamentally different from both conventional programming and conventional machine learning.

### 5.1 How biological neural networks process information

**[Established and Theory]** A biological network computes through **recurrent, dynamic, spatiotemporal activity**. Three features distinguish it from a feedforward computation:

- **Recurrence.** Neurons connect back to themselves and to earlier layers. Activity circulates, so the network's present state depends on its history. This gives biological networks an implicit internal state, like a recurrent neural network (RNN) or a dynamical system.
- **Dynamics.** The network evolves in continuous time. Information can be carried by *when* things fire, not just *what* fires, so transient dynamics (waves, bursts, attractors) are computational resources.
- **Spatiotemporal structure.** Activity is distributed over space (which neurons, which regions) and time (sequences, synchrony). The "computation" is a trajectory through this space-time.

This is why reservoir computing (Section 5.5) is a natural framework for cultures: a recurrent, dynamical substrate can be "read out" for computation without needing to know its internal wiring.

### 5.2 Rate coding and temporal coding

**[Established]** Two classic schemes for how spikes carry information:

- **Rate coding.** Information is in the *frequency* of spikes over a window. A stronger stimulus produces a higher average firing rate. This is robust to noise but slow (requires averaging over many spikes).
- **Temporal coding.** Information is in the *precise timing* of spikes: spike latency, exact inter-spike intervals, or synchrony across neurons. This is fast and high-capacity but sensitive to noise and to the refractory constraints of Section 1.3.

Information-theoretic analyses show that spike trains can carry substantial information (bits per spike) when timing is exploited [Strong, Koberle, de Ruyter van Steveninck & Bialek, 1998]. In practice, biological systems appear to use mixtures of both, and the DishBrain sensory input deliberately combined both: ball position was encoded by *which* of 8 electrodes was stimulated (place) and *how fast* they were stimulated (rate) [Kagan et al., 2022].

### 5.3 Population coding

**[Established]** In **population coding**, a feature or state is represented by the *joint* activity of many neurons, each contributing a partial vote. No single neuron "means" one thing; the message is in the pattern across the population. This is why DishBrain reads aggregate activity over electrode *regions* rather than single neurons, and why it found that performance correlated with cross-regional connectivity and spatial symmetry of activity [Kagan et al., 2022].

Population coding is robust: losing individual neurons degrades the message gradually rather than destroying it, because the information is spread out.

### 5.4 Distributed information representation

**[Established]** Related to population coding: information in the brain is **distributed**, not stored at a single address. There is no "memory location" for a fact; instead, a memory is a pattern of changed synaptic strengths across many connections (an **engram**, studied mainly in vivo). This gives:

- **Graceful degradation.** Damage to part of the network degrades performance gradually.
- **Content-addressable recall.** A partial cue can reactivate a whole pattern (a property exploited by attractor network models).
- **No random access.** You cannot read out a single "value" the way you read a variable; you can only observe the population pattern.

### 5.5 Reservoir computing

**[Theory and Observed]** **Reservoir computing** is a machine-learning framework that fits biological substrates unusually well. It was formalized as **liquid state machines** by Maass, Natschläger, and Markram (2002) [Maass, Natschläger & Markram, 2002].

The idea:

```mermaid
flowchart LR
    IN[Input stream] --> R["Reservoir: fixed, high-dimensional<br/>dynamical system"]
    R --> S[Reservoir state<br/>trajectory in time]
    S --> RO["Readout: trained, simple<br/>linear map"]
    RO --> OUT[Output]
```

*Figure 6. Reservoir computing. Only the readout is trained; the reservoir is fixed.*

- The **reservoir** is a high-dimensional dynamical system (in biology, a recurrent neural network) that maps input histories into rich, high-dimensional state trajectories. It is *not* trained.
- The **readout** is a simple (usually linear) map from reservoir state to output, and it *is* trained.

Because only the readout is trained, reservoir computing sidesteps the need to know or control the reservoir's internal wiring. This is exactly the situation with a culture: you cannot rewire individual synapses on demand, but you can record population activity and train a readout.

**Biological reservoir computing has been demonstrated.** Sumi and colleagues showed that rat cortical cultures on MEAs can act as a reservoir, with biological neurons functioning as generalization filters for time-series processing [Sumi et al., 2023]. Related work has applied FORCE learning and other readout-training schemes to living cultures. This is one of the most direct existing bridges between culture biology and conventional machine learning, and it is relevant as a conceptual baseline for any CL2048 approach.

**Two experiments that must not be conflated.** Reservoir computing and DishBrain-style closed-loop learning are fundamentally different protocols, and the difference decides what a success proves:

| | Reservoir computing | DishBrain-style closed-loop learning |
|---|---|---|
| Input | Input stream | Input + contingent feedback |
| Biological network | **Not deliberately trained** — a fixed dynamical system | **The target of adaptation** |
| Software readout | **Trained here** (weights fitted to the target) | Intended to remain fixed |

The attribution consequence is direct: if a trained software decoder interprets culture activity and successfully plays a game, that demonstrates the *readout-culture combination* — not that the culture itself learned. Every CL2048 experiment must state which protocol it runs and how adaptation is attributed between culture and decoder; where the claim "the culture learned" matters, the protocol must isolate the culture's contribution (e.g., by swapping decoders or retesting the culture out of context).

### 5.6 Biological versus artificial neural networks

**[Established]** The differences are structural, not just superficial — though each row describes *typical* mechanisms rather than universal ones:

| Aspect | Biological neural network | Artificial neural network (deep learning) |
|---|---|---|
| Substrate | Neurons, glia, ion channels, lipids | Silicon transistors |
| Signal | Spikes (discrete events) over analog subthreshold dynamics | Continuous activations, updated in discrete time steps |
| Timing | Asynchronous, event-driven | Synchronous, clocked |
| Learning rule | Typically local: Hebbian, STDP, homeostatic — with distributed modulatory signals gating learning relevance in vivo | Typically global: backpropagation, gradient descent — but local and bio-inspired rules also exist |
| Error signal | None explicit; relies on correlation and engineered surrogates | Explicit loss function and gradients |
| Architecture | Grows, rewires, prunes (structural plasticity) | Fixed during training |
| Modulation | Neuromodulators gate plasticity in vivo; the modulatory *inputs* are absent from cortical culture, though receptor-level responses to applied substances are possible (Section 4.7) | No biological analogue |
| Energy | ~20 W for the entire human brain, performing all of its functions | Kilowatt-scale for large models — different scope and workload; not a like-for-like comparison (caveat below) |
| Noise | Intrinsic, often functional | Treated as nuisance, averaged out |
| Memory | Physical connectivity (engrams), consolidates over time | Weights stored in memory |
| Embodiment | Body plus senses; grounded | None, or simulated |

**A caveat on the energy row.** The contrast "~20 W for the brain" versus "kilowatts for large AI models" does not establish comparative computational efficiency: the brain figure covers an entire nervous system performing every function of an organism, while the model figures cover specific workloads on general-purpose hardware. For a platform like CL1, an honest accounting must total the full stack — MEA hardware, incubation and life support, host computation — and divide by the task performance actually achieved (in DishBrain, a statistical improvement in rally length, not expert play). Whether biological substrates win on energy or speed for any given task remains an open, task-specific question (Unresolved question 10).

The two most consequential differences for a biological computer:

1. **Typically local vs. typically global learning.** Synaptic change in the brain is predominantly local and unsupervised (Section 3), though in vivo it is shaped by distributed modulatory signals (Section 4.7), and artificial networks can also be trained with local rules. For a culture the difference remains stark: there is no backpropagation and no global error term available, so any "training" signal must be delivered as local stimulation patterns.
2. **Fixed vs. growing architecture.** An artificial network's structure is fixed during training; a culture's structure *changes* as it learns. The substrate is not a stable object.

### 5.7 Conventional programming vs. machine learning vs. biological adaptation

**[Established and Theory]** Three distinct modes of "changing behavior":

| Dimension | Conventional programming | Machine learning | Biological adaptation |
|---|---|---|---|
| What changes | Explicit instructions | Weights, via global optimization | Synaptic strength, via activity-dependent rules (typically local; Section 5.6) |
| Who sets the goal | Programmer | Engineer (loss function) | None intrinsic; engineered surrogate or selection |
| Code vs. data | Fully separated (von Neumann) | Partially separated (weights vs. code) | Not separated; substrate *is* state |
| Ground truth | Deterministic spec | Labeled data / loss | None; correlation-based |
| Target stability | Fixed | Fixed during training | Non-stationary; network changes while learning |
| Noise | Deterministic | Averaged out | Intrinsic and functional |
| Hardware vs. algorithm | Separate | Separate | Identical; wetware is both |

**Where the software analogies break down.** This is the crux for an engineer:

- **There is no von Neumann architecture.** In a culture, the hardware and the algorithm are the same physical object. You cannot update the "program" without changing the substrate, and you cannot read the substrate without disturbing it.
- **There is no ground truth.** No labeled examples, no correct-answer signal. Learning is driven by correlation (Hebbian/STDP — plausible mechanisms, inferred rather than measured here, Section 3.9) and by engineered surrogate feedback (e.g., a stimulation pattern that stands in for "reward").
- **The target is non-stationary.** The network changes while it is being trained (presumably activity-dependent synaptic change plus homeostatic rescaling — mechanisms inferred in this setting, Section 3.9), so the "optimal" configuration moves. There is no fixed loss landscape to descend.
- **Noise is functional.** Stochasticity is not something to average away; it can enable exploration, probabilistic inference, and escape from local patterns.
- **State is the substrate.** "Memory" is the physical connectivity itself. There is no separate memory to read or write, and no clean way to serialize state.
- **I/O is coarse, analog, and entangled.** Sensory and motor channels are low-bandwidth, analog, and coupled to the network's own dynamics, unlike clean digital input/output.

**The practical upshot.** A biological computer is best thought of as a *trainable dynamical system* rather than a program or a standard neural network. The engineering task is to design stimulation and readout protocols that steer its dynamics, not to write instructions into it.

---

## 6. Electrical interaction

Because a culture has no senses or muscles, an engineered interface must stand in for them. Electricity is the primary interface relevant to DishBrain and CL1: electrodes both record activity and deliver stimulation, and these platforms interact with the culture through electrodes. Other interfaces exist in principle — optical (optogenetics, requiring genetic modification) and chemical (substances applied to the medium, Section 4.7) — but they are not part of these MEA-based platforms. This section introduces stimulation, recording, and microelectrode arrays conceptually. Detailed hardware implementation is out of scope.

### 6.1 External electrical stimulation

**[Established]** Electrical stimulation delivers current or voltage through electrodes to change the membrane potential of nearby neurons, making them more or less likely to fire. Key principles:

- **Charge-balanced pulses.** Stimulation uses biphasic (or multi-phasic) pulses with equal positive and negative charge, so that no net charge is injected. Net charge injection damages tissue and electrodes. Charge balance is a safety requirement [Cogan, 2008].
- **Waveform and amplitude.** Monophasic, biphasic, or triphasic pulses of defined amplitude and width. The CL1 platform, for example, exposes current-based stimulation through a `StimDesign` object (mono/bi/triphasic, specified as width-current pairs), recommends a negative leading edge for charge balancing, uses pulse widths in multiples of 20 microseconds, and caps stimulation at 200 Hz per channel to protect living cells [CL API documentation].
- **Threshold and spread.** A pulse depolarizes (or hyperpolarizes) neurons within some radius of the electrode. The threshold depends on electrode-neuron distance, neuron orientation, and membrane state. Stimulation therefore activates a *population* of nearby neurons, not one cell.
- **DishBrain example.** DishBrain delivered voltage stimulation through the MaxOne DAC: 75 mV for sensory (ball-position) input, 150 mV for "unpredictable" feedback, and 75 mV at 100 Hz for "predictable" feedback [Kagan et al., 2022].

### 6.2 Neural activity recording

**[Established]** Recording measures the electrical potentials generated by neurons near an electrode:

- **Extracellular field potentials.** An electrode outside the cell records the summed current flow from nearby neurons. This is **multi-unit activity** when many neurons contribute, and can approach **single-unit** resolution when one neuron dominates the signal.
- **Local field potential (LFP).** The low-frequency component of extracellular recordings, reflecting aggregated synaptic activity rather than individual spikes.
- **Spike detection.** Spikes are identified by thresholding the filtered signal. DishBrain used IIR filtering (a 100 Hz high-pass Bessel filter, absolute-value smoothing) with a threshold proportional to the smoothed amplitude; MaxLab Live used a six-sigma-above-noise threshold [Kagan et al., 2022].
- **Spike sorting.** Attempting to assign detected spikes to individual neurons. This is hard in dense cultures and is rarely done at scale; most culture experiments use aggregate (multi-unit) activity.

### 6.3 Microelectrode arrays

**[Established]** An **MEA** is a chip with an array of small electrodes on which the culture grows. The electrodes both record and stimulate, making the MEA the single point of contact between biology and electronics.

- **Conventional MEA.** Electrodes typically 10-30 micrometers across, spaced 30-700 micrometers apart, on a glass or semiconductor substrate. Common systems (e.g., Multi Channel Systems) offer 8-60+ electrode arrays.
- **High-density MEA (HD-MEA).** Tens of thousands of microminiature electrodes, enabling single-cell-resolution recording across large areas. The MaxOne used in DishBrain has approximately 26,400 platinum electrodes over an ~8 mm^2 area (MaxWell quotes ~3,265/mm^2), with 1,024 channels recorded simultaneously at 20 kHz [Kagan et al., 2022; MaxWell Biosystems]. Other HD-MEA systems reach 40,000+ electrodes.
- **CMOS implementation.** Modern HD-MEAs are built on CMOS technology, integrating the electrode field with on-chip switching and readout/stimulation circuitry. The amplification topology varies by system, and the MaxWell MaxOne used in DishBrain is a notable case: its electrodes do **not** each have a dedicated amplifier. Instead, a programmable switch matrix (86,000 switches, 59,000 SRAM cells) routes any chosen subset of the 26,400 electrodes to 1,024 shared low-noise readout channels and 32 stimulation buffers at the array periphery [Kagan et al., 2022; Müller et al., 2015]. Sharing amplification decouples electrode density from amplifier area, which is what makes very high electrode counts practical.

### 6.4 How electrical stimulation can influence neuronal behavior

**[Observed]** Stimulation is not just a probe; it is an input that the network can learn from. The critical distinction is **open-loop vs. closed-loop**:

- **Open-loop stimulation** (stimulus present but not contingent on network activity) can drive activity and, depending on pattern, induce lasting change — classic plasticity induction (LTP/LTD) requires no contingency at all [Bliss & Lømo, 1973; Citri & Malenka, 2008]. What it lacks is an association between the network's own actions and the stimulus.
- **Closed-loop (contingent) stimulation** (stimulus depends on the network's recorded activity) establishes a relationship between the network's behavior and its consequences, and can shape behavior toward a goal. This is the basis of the culture "training" protocols investigated so far:
  - Closed-loop stimulation can suppress or enhance spontaneous bursting [Wagenaar et al., 2005].
  - Spatio-temporal stimulation patterns shape embodied network behavior [Bakkum et al., 2008].
  - Embodied networks can be shaped toward adaptive goal-directed behavior [Chao et al., 2008].
  - In DishBrain, the "Stimulus" and "Silent" conditions both implement outcome-contingent closed-loop feedback that is also indirectly dependent on neural activity through the game environment: neural activity -> motor decoding -> paddle movement -> game outcome -> feedback -> culture. The publication classifies both as closed-loop feedback systems (its Figure 1) [Kagan et al., 2022]. The difference between them is feedback modality, not whether feedback depends on neural activity: Stimulus communicates outcomes through additional electrical stimulation patterns, while Silent communicates unsuccessful outcomes by temporarily withholding stimulation and subsequently restarting the rally. The "No-feedback" condition lacks explicit outcome-contingent feedback.

The presumed mechanism is plasticity (Section 3): contingent stimulation creates the activity correlations that Hebbian and STDP mechanisms — plausible contributors established elsewhere but not measured in DishBrain (Section 3.9) — would detect, with homeostatic processes presumably contributing stability [Theory]. What DishBrain's controls establish is task-specific: among the feedback conditions, only Stimulus showed statistically significant within-session improvement in average rally length, while Silent nevertheless outperformed No-feedback at later timepoints. These results support the effectiveness of the investigated Stimulus protocol, not the general necessity or sufficiency of contingency.

### 6.5 What aspects of a network can be observed or controlled externally

**[Established]** A useful summary of the interface's reach:

| Can be observed | Can be controlled | Cannot be controlled |
|---|---|---|
| Firing rate and spike timing | Which electrodes to stimulate | Individual neurons (mostly) |
| Synchrony and burst patterns | Stimulus amplitude, frequency, waveform | Intracellular state |
| Local field potentials | Timing and closed-loop contingency | Molecular / genetic manipulation |
| Functional connectivity (cross-correlations) | Stimulation topography (which regions) | Specific cell types |
| Spatial activity patterns | Duration and scheduling of sessions | Long-range / subcortical circuits |
| Aggregate population dynamics | | Reward or motivational state (must be engineered) |

The asymmetry is stark: observation is broad (thousands of electrodes), but control is coarse and local (a handful of stimulation sites), and nothing reaches inside the cell or into the animal's missing subsystems.

### 6.6 Limitations of electrical interaction

**[Established]** The interface has hard limits that any biological computing system must respect:

- **Distance dependence.** Recorded signal amplitude falls off with distance from the electrode, so only nearby neurons are well resolved. Stimulation likewise only effectively activates neurons close to the electrode.
- **Non-specific stimulation.** A pulse activates a population of nearby neurons, not a targeted cell or pathway. There is no "write to address X" at cellular resolution.
- **Single-unit isolation is hard.** In dense cultures, spikes overlap and cannot be reliably assigned to individual neurons; most work uses aggregate activity.
- **Stimulation artifacts.** The stimulus itself produces large electrical artifacts that contaminate recording. Systems must "blind" the readout during and after stimulation; DishBrain used a "command count blinding" scheme that ignored all motor readout whenever a stimulation command was sent [Kagan et al., 2022].
- **Coarse sensory-motor bandwidth.** DishBrain's entire "sensory world" was 8 electrodes and its "motor output" was 2 regions. This is orders of magnitude below biological sensing.
- **2D geometry.** A monolayer on a planar array samples a flat slice of a 3D network; there is no depth resolution.
- **Safety and charge limits.** Charge injection must stay within safe bounds to avoid electrochemical damage [Cogan, 2008]; platforms impose limits such as the CL1's 200 Hz per-channel cap.
- **Culture variability and drift.** Biological variability (Section 4.5) and slow drift mean the interface's mapping is not stable over time, so protocols must adapt or be re-calibrated.

These limitations are not bugs to be engineered away entirely; they are properties of the substrate that the system design must accommodate.

---

## 7. From fundamentals to DishBrain and beyond

This section ties the biology together and states plainly what the DishBrain result does and does not show, then frames the open questions that a 2048-style task would raise. It deliberately stops short of designing that system.

### 7.1 What DishBrain demonstrated

**[Observed]** In the DishBrain experiment (Kagan et al., 2022) [30], cortical cultures (primary mouse and human hiPSC-derived) were grown on a MaxOne HD-MEA and embedded in a simulated Pong world through a low-latency closed loop:

- **Sensory input.** Ball position was encoded onto 8 stimulation electrodes using place coding plus rate coding (4-40 Hz).
- **Motor output.** Aggregate activity in two motor regions moved a virtual paddle.
- **Feedback.** A successful hit produced predictable stimulation (75 mV, 100 Hz, 100 ms across all 8 electrodes); a miss produced unpredictable stimulation (150 mV, 5 Hz, 4 s).
- **Result.** Average rally length increased over time (learning) for both mouse and human cultures, and this improvement was absent in controls (media-only, rest, in-silico random, and non-neural HEK293T). Among the feedback conditions, only the "Stimulus" condition showed statistically significant within-session improvement in average rally length; "Silent" nevertheless outperformed "No-feedback" at later timepoints. Functional plasticity and sensory-motor connectivity increased during gameplay.

The central finding is task- and metric-specific: **in this experiment, with this task and this performance metric (rally length), the investigated Stimulus protocol was the only feedback condition to show statistically significant within-session improvement in average rally length.** Stimulus and Silent both implement outcome-contingent closed-loop feedback that is indirectly dependent on neural activity through the game environment (neural activity -> motor decoding -> paddle movement -> game outcome -> feedback -> culture; both classified as closed-loop in the publication's Figure 1) [Kagan et al., 2022]. The difference between them is feedback modality, not whether feedback depends on neural activity: Stimulus communicates outcomes through additional electrical stimulation patterns; Silent communicates unsuccessful outcomes by temporarily withholding stimulation and subsequently restarting the rally. No-feedback lacks explicit outcome-contingent feedback. Silent nevertheless outperformed No-feedback at later timepoints — an absence of significant improvement over time in a control is not evidence of absent beneficial effects. These results support the effectiveness of the investigated Stimulus protocol, not the general necessity or sufficiency of contingency for learning; open-loop stimulation can still induce lasting plasticity (Sections 3.7, 6.4).

**Platform trajectory ("beyond" DishBrain).** Since this 2022 proof of concept the approach has been productized. Cortical Labs' CL1 (commercialized in 2025) is a self-contained biological computer that keeps human-derived neurons alive for up to six months on an HD-MEA and exposes recording and closed-loop stimulation through a Python API [38][40]. By 2026, company demonstrations had extended the platform to a first-person-shooter-style task ("Doom") driven by human-neuron cultures [43][44][45]. This marks the direction of travel from a single proof of concept toward a programmable biological computing platform, although the stronger cognitive and "sentience" claims around these systems remain contested [31].

### 7.2 What DishBrain did not demonstrate, and what is contested

It is important not to over-read the result:

- **Plasticity was inferred, not measured.** DishBrain did not directly measure molecular LTP, LTD, STDP, or synaptic scaling. It measured the *functional consequence* (better performance, changed connectivity) and attributed it to plasticity [Theory]. The underlying mechanisms are well established in other preparations (Section 3.9), but were not assayed here.
- **The "sentience" and active-inference framing is contested.** The paper's title uses "sentience," and the authors interpret results through the free-energy principle. A group of neuroscientists responded that these are over-claims [Balcı et al., 2023] [31]. Treat "sentience" as [Contested], not as a measurement.
- **Learning was within-session.** Between-session learning across days was not robustly observed in this experiment; the authors note this is expected for cortical cells, but a fundamental retention limit is not established (Sections 3.8, 7.3).
- **Performance was modest.** The cultures were not strong Pong players; the effect was a statistical improvement over controls, not expert play.
- **Variability was large.** Results depended on culture quality and spatial symmetry of activity, requiring many biological replicates.

### 7.3 Implications for a 2048-style task (framing, not design)

A 2048-style task differs from Pong in ways that matter biologically. These are open questions, not a specification:

- **Discrete, combinatorial state space.** 2048 has a large discrete state space (board configurations) and discrete legal actions, unlike Pong's continuous spatial trajectory. Mapping discrete game states onto population activity (which electrodes, which spike patterns) and reading a "chosen" action back out is the central encoding/decoding problem.
- **No intrinsic reward circuitry.** No dopaminergic input reaches a cortical culture — the absence of circuitry, not necessarily of receptors or cellular signaling (Section 4.7). Any "reward" (a tile merge, a score increase) must be implemented as an engineered surrogate stimulation pattern, and it is unknown how well such surrogates gate plasticity compared with real neuromodulation.
- **Memory across sessions.** DishBrain demonstrated robust within-session learning but did not demonstrate robust between-session retention (Section 3.8) — an observation about that experiment, not an established retention limit. A 2048-style task would need to be learnable within a session, or persistence would need to be carried by an external mechanism or a consolidation-promoting protocol; assuming cortical cultures categorically cannot retain information across days would impose a limitation that has not been established.
- **Reservoir computing as a conceptual baseline.** The culture could be treated as a fixed dynamical reservoir with a trained readout mapping activity to moves (Section 5.5), an approach with existing biological demonstrations [Sumi et al., 2023] [27]. Whether a learned-reservoir scheme or a fully closed-loop shaping scheme is more appropriate is unresolved — and the choice decides what success proves: in a reservoir scheme the readout learns, so a trained decoder that plays 2048 does not by itself demonstrate that the culture learned (Section 5.5).
- **Bandwidth.** The sensory-motor interface is coarse (a handful of stimulation regions), so the "game world" presented to the culture would be a heavily compressed representation.

### 7.4 Key takeaways

1. A neuron is an analog-digital hybrid: it integrates graded analog inputs and emits all-or-none spikes whose information lies in rate, timing, and population pattern.
2. A culture self-organizes into a recurrent, dynamic network with spontaneous activity, bursts, and population-level dynamics.
3. Plasticity mechanisms (Hebbian, STDP, homeostatic) are real and established in cultures and slices, but were not directly measured in DishBrain.
4. A cortical culture lacks reward circuits, senses, and a body; these must be supplied as engineered interfaces — electrical in current platforms such as DishBrain and CL1.
5. In DishBrain, Stimulus and Silent both implement outcome-contingent closed-loop feedback — indirectly dependent on neural activity through the game environment — differing in feedback modality (additional electrical stimulation patterns vs. withholding stimulation), not in whether feedback depends on neural activity; only Stimulus produced statistically significant within-session improvement, supporting that protocol's effectiveness rather than the general necessity or sufficiency of contingency (Sections 3.7, 6.4).
6. A biological computer is best understood as a trainable dynamical system, not a program. The hardware and the algorithm are the same object, there is no ground truth, and the target moves while it is being learned.

---

## Glossary

| Term | Definition |
|---|---|
| Action potential (spike) | Rapid, all-or-none reversal of membrane potential that propagates along the axon. |
| All-or-none | Spike amplitude is stereotyped once threshold is crossed; strength is not encoded in amplitude. |
| Astrocyte | Supporting glial cell; critical for culture health and long-term function. |
| Attractor (dynamic) | A repeating activity pattern a network settles into. |
| Axon | Long process conducting the action potential away from the soma. |
| Axon hillock | Trigger zone where integrated inputs are compared to threshold. |
| BNN (biological neural network) | A living neuronal network used as a computational substrate. |
| BrainPhys | A defined neuronal culture medium used in DishBrain. |
| Charge-balanced stimulation | Biphasic/multi-phasic pulses with zero net charge, to avoid tissue damage. |
| Closed-loop | Stimulation that depends on the network's activity, directly or indirectly (e.g., through a task environment the network acts in). |
| Culture | Neurons grown in vitro outside the body. |
| Dendrite | Process that receives synaptic inputs. |
| DIV (days in vitro) | Culture age, counted from plating. |
| Distributed representation | Information stored across many connections, not at one address. |
| E/I balance | Excitation-inhibition balance; governs network stability. |
| Embodiment | Coupling a system to an environment with sensory input and motor output. |
| Engram | The physical pattern of synaptic changes underlying a memory. |
| EPSP | Excitatory postsynaptic potential; depolarizing input. |
| Free-energy principle | Theoretical framework (Friston) used to interpret DishBrain; contested. |
| GABA | Main inhibitory neurotransmitter; can be excitatory in immature neurons. |
| Glutamate | Main excitatory neurotransmitter. |
| HD-MEA | High-density microelectrode array; tens of thousands of electrodes. |
| Hebbian learning | Correlation-based plasticity: "cells that fire together, wire together." |
| hiPSC | Human induced pluripotent stem cell; differentiated into neurons. |
| Homeostatic plasticity | Activity stabilization, e.g., synaptic scaling. |
| IPSP | Inhibitory postsynaptic potential; hyperpolarizing input. |
| LFP (local field potential) | Low-frequency aggregate extracellular potential. |
| Liquid state machine | Reservoir computing framework for recurrent dynamical systems. |
| LTP / LTD | Long-term potentiation (strengthening) / depression (weakening). |
| Membrane potential | Voltage difference across the neuronal membrane (~-70 mV at rest). |
| MEA | Microelectrode array; electrodes that record and stimulate. |
| Multi-unit activity | Extracellular signal from many neurons. |
| Myelin | Insulating axon sheath enabling saltatory conduction. |
| NGN2 | A transcription factor used for rapid direct differentiation of iPSC to neurons. |
| Open-loop | Stimulation not contingent on network activity. |
| Outcome-contingent | Feedback tied to task outcomes or events (e.g., a hit or a miss); can be indirectly dependent on the network's activity when the network's own actions produce those outcomes (as in DishBrain's closed-loop conditions). |
| Population coding | Information represented by the joint activity of many neurons. |
| Rate coding | Information encoded in spike frequency. |
| Refractory period | Post-spike window when firing is limited (absolute, then relative). |
| Reservoir computing | Fixed dynamical "reservoir" plus a trained readout. |
| Resting membrane potential | Baseline membrane voltage (~-70 mV). |
| Saltatory conduction | Fast spike propagation jumping between myelin nodes. |
| Spike sorting | Assigning detected spikes to individual neurons. |
| Spontaneous activity | Self-generated activity absent external input. |
| STDP | Spike-timing-dependent plasticity. |
| Synaptic scaling | Homeostatic adjustment of all of a neuron's synapses. |
| Synapse | Junction where neurotransmitter is released onto a target cell. |
| Synchronized bursting | Coordinated firing of many neurons. |
| Temporal coding | Information encoded in precise spike timing. |
| DSI | Dual SMAD inhibition; an iPSC-to-cortical-neuron differentiation protocol. |

---

## Unresolved questions

These are open scientific and engineering questions, not gaps in this document's coverage. They are the frontier the CL2048 project would be working at its edge.

1. **Does slice-like plasticity operate in a closed-loop culture?** STDP, LTP, and LTD are established in slices and cultures, but were not directly measured in DishBrain. Do they operate with the same molecular precision under closed-loop stimulation?
2. **Can cultures retain learning across sessions?** DishBrain did not robustly observe between-session learning. Would hippocampal cultures, organoids, consolidation-promoting protocols, or external memory workarounds retain closed-loop learning longer?
3. **How to map discrete tasks onto population activity?** For a combinatorial task like 2048, what encoding of board states and actions is most learnable by a culture?
4. **What is the computational capacity difference between human and rodent cultures?** DishBrain's finding that human cells slightly outperformed mouse cells is preliminary and needs replication.
5. **Is the "sentience"/active-inference interpretation valid?** The free-energy framing is [Theory] and is contested [31]. What benchmark would settle it?
6. **How much do variability and drift limit reproducible learning?** Culture-to-culture variability and slow drift may bound what any protocol can achieve.
7. **What is the role of astrocytes in closed-loop learning?** Astrocytes are critical for culture health; their contribution to learning is not characterized.
8. **Can engineered surrogate "reward" gate plasticity as well as neuromodulation?** No dopaminergic circuitry reaches a dish, though receptor-level responses to applied substances are possible (Section 4.7); how effective are stimulation-pattern surrogates?
9. **What are the scaling limits?** How do electrode count, neuron count, and task complexity scale together?
10. **Under what conditions do biological computers beat silicon on energy and speed?** The ~20 W brain figure and low-power claims need careful, task-specific substantiation.
11. **Ethics and moral status.** Human-neuron-based computers raise unresolved questions about moral status and oversight.

---

## References

Inline citations use the author-year form; the numbered list below gives full references. Items marked (further reading) were consulted for context but are not tied to a single inline claim.

1. Hodgkin, A.L. & Huxley, A.F. (1952). A quantitative description of membrane current and its application to conduction and excitation in nerve. *J. Physiol.* 117(4):500-544. doi:10.1113/jphysiol.1952.sp004764.
2. Kandel, E.R., Koester, D., Mack, S.H. & Siegelbaum, S.A. (eds.) (2021). *Principles of Neural Science*, 6th ed. McGraw-Hill. (further reading)
3. Dayan, P. & Abbott, L.F. (2001). *Theoretical Neuroscience*. MIT Press. (further reading)
4. Hebb, D.O. (1949). *The Organization of Behavior*. Wiley.
5. Bliss, T.V.P. & Lømo, T. (1973). Long-lasting potentiation of synaptic transmission in the dentate area of the anaesthetized rabbit following stimulation of the perforant path. *J. Physiol.* 232(2):331-356. doi:10.1113/jphysiol.1973.sp010273.
6. Caya-Bissonnette, L. & Béïque, J.C. (2024). Half a century legacy of long-term potentiation. *Curr. Biol.* 34(13):R640-R662. doi:10.1016/j.cub.2024.05.008.
7. Citri, A. & Malenka, R.C. (2008). Synaptic plasticity: multiple forms, functions, and mechanisms. *Neuropsychopharmacology* 33(1):18-41. doi:10.1038/sj.npp.1301559.
8. Bi, G.Q. & Poo, M.M. (1998). Synaptic modifications in cultured hippocampal neurons: dependence on spike timing, synaptic strength, and postsynaptic cell type. *J. Neurosci.* 18(24):10464-10472. doi:10.1523/JNEUROSCI.18-24-10464.1998.
9. Markram, H., Lübke, M., Frotscher, M. & Sakmann, B. (1997). Regulation of synaptic efficacy by coincidence of postsynaptic APs and EPSPs. *Science* 275(5297):213-215. doi:10.1126/science.275.5297.213.
10. Turrigiano, G.G., Leslie, K.R., Desai, N.S., Rutherford, L.C. & Nelson, S.B. (1998). Activity-dependent scaling of quantal amplitude in neocortical neurons. *Nature* 391(6670):892-896. doi:10.1038/36103.
11. Turrigiano, G.G. & Nelson, S.B. (2000). Hebb and homeostasis in neuronal plasticity. *Curr. Opin. Neurobiol.* 10(3):358-364. doi:10.1016/S0959-4388(00)00091-X.
12. Holtmaat, A. & Svoboda, K. (2009). Experience-dependent structural synaptic plasticity in the mammalian brain. *Nat. Rev. Neurosci.* 10:647-658. doi:10.1038/nrn2699.
13. Caroni, P., Donato, F. & Muller, D. (2012). Structural plasticity upon learning: regulation and functions. *Nat. Rev. Neurosci.* 13. doi:10.1038/nrn3258.
14. Strong, S.P., Koberle, R., de Ruyter van Steveninck, R. & Bialek, W. (1998). Entropy and information in neural spike trains. *Phys. Rev. Lett.* 80(1):197-200. doi:10.1103/PhysRevLett.80.197.
15. Maass, W., Natschläger, T. & Markram, H. (2002). Real-time computing without stable states: a new framework for neural computation based on perturbations. *Neural Comput.* 14(11):2531-2560. doi:10.1162/089976602760407955.
16. Beggs, J.M. & Plenz, D. (2003). Neuronal avalanches in neocortical circuits. *J. Neurosci.* 23(35):11167-11177. doi:10.1523/JNEUROSCI.23-35-11167.2003.
17. Kamioka, H., Maeda, E., Jimbo, Y., Robinson, H.P.C. & Kawana, A. (1996). Spontaneous periodic synchronized bursting during formation of mature patterns of connections in cortical cultures. *Neurosci. Lett.* 206:109-112.
18. Maeda, E., Robinson, H.P.C. & Kawana, A. (1995). The mechanisms of generation and propagation of synchronized bursting in developing networks of cortical neurons. *J. Neurosci.* 15(10):6834-6845. doi:10.1523/JNEUROSCI.15-10-06834.1995.
19. Wagenaar, D.A., Madhavan, R., Pine, J. & Potter, S.M. (2005). Controlling bursting in cortical cultures with closed-loop multi-electrode stimulation. *J. Neurosci.* 25(3):680-688. doi:10.1523/JNEUROSCI.4209-04.2005.
20. Wagenaar, D.A., Pine, J. & Potter, S.M. (2006). An extremely rich repertoire of bursting patterns during the development of cortical cultures. *BMC Neurosci.* 7:11. doi:10.1186/1471-2202-7-11.
21. Wagenaar, D.A., Nadasdy, Z. & Potter, S.M. (2006). Persistent dynamic attractors in activity patterns of cultured neuronal networks. *Phys. Rev. E.*
22. Okujeni, S. & Egert, U. (2019). Inhomogeneities in network structure and excitability govern initiation and propagation of spontaneous burst activity. *Front. Neurosci.* 13:543. doi:10.3389/fnins.2019.00543. (further reading)
23. Bakkum, D.J., Chao, Z.C. & Potter, S.M. (2008). Spatio-temporal electrical stimuli shape behavior of an embodied cortical network in a goal-directed learning task. *J. Neural Eng.* 5(3):310-323. doi:10.1088/1741-2560/5/3/004.
24. Chao, Z.C., Bakkum, D.J. & Potter, S.M. (2008). Shaping embodied neural networks for adaptive goal-directed behavior. *PLoS Comput. Biol.* 4(3):e1000042. doi:10.1371/journal.pcbi.1000042.
25. Isomura, T., Kotani, K. & Jimbo, Y. (2015). Cultured cortical neurons can perform blind source separation according to the free-energy principle. *PLoS Comput. Biol.* 11(12):e1004643. doi:10.1371/journal.pcbi.1004643. (further reading)
26. Isomura, T., Kotani, K., Jimbo, Y. & Friston, K. (2023). Experimental validation of the free-energy principle with in vitro neural networks. *Nat. Commun.* doi:10.1038/s41467-023-40141-z. (further reading)
27. Sumi, T., Yamamoto, H., Katori, Y., Moriya, S., Konno, T., Sato, S. & Hirano-Iwata, A. (2023). Biological neurons act as generalization filters in reservoir computing. *Proc. Natl Acad Sci USA.* doi:10.1073/pnas.2217008120.
28. Ben-Ari, Y., Gaiarsa, J.L., Tyzio, R. & Khazipov, R. (2007). GABA: a pioneer transmitter that excites immature neurons and generates primitive oscillations. *Physiol. Rev.* doi:10.1152/physrev.00017.2006.
29. Ben-Ari, Y., Khalilov, I., Kahle, K.T. et al. (2012). The GABA excitatory/inhibitory shift in brain maturation and neurological disorders. *The Neuroscientist* 18(5):467-486. doi:10.1177/1073858412438697.
30. Kagan, B.J., Kitchen, A.C., Tran, N.T., Habibollahi, F., Khajehnejad, M., Parker, B.J., Bhat, A., Rollo, B., Razi, A. & Friston, K.J. (2022). In vitro neurons learn and exhibit sentience when embodied in a simulated game-world. *Neuron* 110(23):3952-3969.e8. doi:10.1016/j.neuron.2022.09.001.
31. Balcı, F., Ben Hamed, S., Boraud, T., Bouret, S., Brochier, T., Brun, C., Cohen, J.Y., Coutureau, E., Deffains, M., Doyère, V. et al. (2023). A response to claims of emergent intelligence and sentience in a dish. *Neuron* 111(5):604-605.
32. Gutierrez, G.J., Baas-Thomas, N. & Marder, E. (2026). What Dale never said: multiple incarnations of Dale's Law from the birth of pharmacology to modeling brain circuits. *J. Neurophysiol.* 136(2):702-708.
33. Cogan, S.F. (2008). Neural stimulation and recording electrodes. *Annu. Rev. Biomed. Eng.* 10:275-309. doi:10.1146/annurev.bioeng.10.061807.160518.
34. Banker, G.A. & Cowan, W.M. (1977). Rat hippocampal neurons in dispersed cell culture. *Brain Res.* 126(3):397-425. doi:10.1016/0006-8993(77)90594-7.
35. Kaech, S. & Banker, G. (2006). Culturing hippocampal neurons. *Nat. Protoc.* 1:2406-2415. doi:10.1038/nprot.2006.356.
36. Shepherd, G.M. & Erulkar, S.D. (1997). Centenary of the synapse: from Sherrington to the molecular biology of the synapse and beyond. *Trends Neurosci.* 20(9):385-392. doi:10.1016/S0166-2236(97)01059-X. (further reading)
37. Tanskanen, J.M.A., Ahtiainen, A. & Hyttinen, J.A.K. (2020). Toward closed-loop electrical stimulation of neuronal systems: a review. doi:10.1089/bioe.2020.0028. (further reading)
38. Kagan, B.J. et al. (2025). The CL1 as a platform technology to leverage biological neural system functions. *Nat. Rev. Bioeng.* doi:10.1038/s44222-025-00340-3. (further reading)
39. Hogan, D., Doherty, A., Khoo, B.K., Zhou, J., Salib, R., Stewart, J., Lawson, K., Loeffler, A. & Kagan, B.J. (2026). CL API: Real-Time Closed-Loop Interactions with Biological Neural Networks. doi:10.48550/arXiv.2602.11632.
40. Cortical Labs. CL1 product page and developer documentation. https://corticallabs.com/cl1 ; https://docs.corticallabs.com/ (accessed 2026).
41. MaxWell Biosystems. MaxOne single-well HD-MEA product documentation and brochure. https://www.mxwbio.com/products/maxone (accessed 2026).
42. Multi Channel Systems. Microelectrode array products and MEA manual. https://www.multichannelsystems.com (accessed 2026).
43. Scientific American (2026). How human neurons on a chip learned to play Doom. (further reading)
44. The Guardian (2026). A petri dish of human brain cells is currently playing Doom. (further reading)
45. IEEE Spectrum (2022). Pong-in-a-Dish; IEEE Spectrum (2025). Biological Computer: Human Brain Cells on a Chip. (further reading)
46. Müller, J., Ballini, M., Livi, P., Chen, Y., Radivojevic, M., Shadmani, A., Viswam, V., Jones, I.L., Fiscella, M., Diggelmann, R., Stettler, A., Frey, U., Bakkum, D.J. & Hierlemann, A. (2015). High-resolution CMOS MEA platform to study neurons at subcellular, cellular, and network levels. *Lab on a Chip* 15(13):2767-2780. doi:10.1039/c5lc00133a.

---

*End of Research Task 01. This document establishes the biological substrate for the CL2048 project. It does not design or implement the 2048 system.*