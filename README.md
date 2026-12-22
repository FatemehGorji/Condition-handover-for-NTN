# NTN Conditional Handover Simulation

A MATLAB-based partial reimplementation and simulation study of Conditional Handover for Non-Terrestrial Networks (IEEE WINCOM 2023).

## Objective

Investigate signaling overhead reduction through multi-tier Conditional Handover (CHO) in Low Earth Orbit (LEO) satellite networks. The purpose of handover (HO) is to maintain the UE's connection to the network and minimize service interruptions.


# $\color{yellow}{\textsf{How can we reduce signaling?}}$ 
## Implementation - V1.0

We have one stationary User Equipment (UE) and four moving satellite cells. LEO satellite scenario at 600 km altitude. 
As the satellite coverage moves, the UE needs to change its serving cell to maintain its connection.
There are four cells but only three handovers.

In V1, we already know this sequence. We do not calculate dynamically when the UE needs to change its serving cell.

## Mathematical Model and Methodology

### 1. Cell Crossing Time

The approximate cell crossing time is calculated as:

```math
T_{\text{cross}} = \frac{D_{\text{beam}}}{v_{\text{beam}}}
```

Where:

- `D_beam`: Beam diameter (50 km).
- `v_beam`: Assumed beam movement speed (7.56 km/s).

```math
T_{\text{cross}} = \frac{50}{7.56} \approx 6.61\ \text{s}
```

Under our assumptions, it takes approximately 6.61 seconds for the entire beam diameter to pass over a stationary UE.

### 2. Number of Handovers

For a predefined sequence of consecutive cells visited once:

```math
N_{\text{HO}} = N_{\text{cells}} - 1
```

For four cells:

```math
N_{\text{HO}} = 4 - 1 = 3
```

### 3. Handover Execution Time

The assumed handover times are:

```math
t_i = i \times T_{\text{cross}}
```

Here, `i` is the handover index, starting at 1. These times are predefined estimates, not dynamically detected handover events.

### 4. Baseline CHO Signaling

The baseline model counts seven signaling events for each handover.

| Signaling Event | Purpose |
|---|---|
| Measurement Report | Inform the network about UE measurements. |
| Handover Request | Ask the target cell to prepare for the handover. |
| Handover ACK | Confirm that the target cell is prepared. |
| RRC Reconfiguration | Deliver the handover configuration to the UE. |
| RRC Reconfiguration Complete | Confirm reception and application of the configuration. |
| Synchronization | Synchronize with and access the target cell. |
| Handover Success | Notify the source cell of successful handover. |

```math
S_{\text{baseline}} = N_{\text{HO}} \times N_{\text{messages}}
```

```math
S_{\text{baseline}} = 3 \times 7 = 21
```

### 5. Proposed Multi-tier CHO Signaling

The proposed model (Proposed Conditional Handover) assumes one preparation batch and shared configuration delivery for three successive target cells.

```math
S_{\text{proposed}} = S_{\text{shared}} + S_{\text{target}} + S_{\text{execution}}
```

- `S_shared`: Shared preparation events (one Measurement Report, one RRC Reconfiguration and one RRC Reconfiguration Complete).
- `S_target`: Target preparation events (one Handover Request and one ACK for each target).
- `S_execution`: Execution and completion events (one abstract synchronization event and one Handover Success per handover).

```math
S_{\text{shared}} = 3
```

```math
S_{\text{target}} = 2N_{\text{HO}}
```

```math
S_{\text{execution}} = 2N_{\text{HO}}
```

Therefore, for one preparation batch:

```math
S_{\text{proposed}} = 3 + 4N_{\text{HO}}
```

```math
S_{\text{proposed}} = 3 + 4(3) = 15
```

<img width="840" height="630" alt="v1_comp_paper_1" src="https://github.com/user-attachments/assets/e7ade05f-a345-478f-8b82-2f1022dd08ab" />




### 6. Signaling Overhead Reduction

The percentage reduction in counted events relative to the simplified baseline is:

```math
R = \frac{S_{\text{baseline}} - S_{\text{proposed}}}{S_{\text{baseline}}} \times 100\%
```

```math
R = \frac{21 - 15}{21} \times 100\% \approx 28.57\%
```

<img width="840" height="630" alt="v1_sig_oh_1" src="https://github.com/user-attachments/assets/3756c9ee-fd73-4c9b-9765-9b6619701f43" />



### 7. Comparison with the Reference Paper

```math
\Delta R = R_{\text{paper}} - R_{\text{model}}
```

```math
\Delta R \approx 33.34 - 28.57 = 4.77
```

The numerical difference is approximately 4.77 percentage points when the reductions are expressed in percent. This is a descriptive comparison, not a validation error, because the two models use different assumptions and the paper does not disclose its full signaling accounting methodology.

## Preliminary Results

| Parameter | Baseline CHO | Proposed CHO |
|---|---:|---:|
| Total handovers | 3 | 3 |
| Preparation events | 15 | 9 |
| Execution and completion events | 6 | 6 |
| Total signaling events | 21 | 15 |
| Signaling reduction | — | 28.57% |

Table II of the original paper reports a signaling overhead reduction of 33.34% for the 600 km LEO scenario. The V1.0 result follows from the simplified event-counting assumptions and is not a reproduction of that result.


## Important Limitation
The satellite parameters are based on Table I of the paper. The event-counting equations are derived from the assumptions of V1.0 and are not directly provided by the original paper.
In V1, we assumed the handover times. But in a real network, the UE needs a condition that determines when it should change cells.

## How to Run

Open `NTN_CHO_Simulation.m` in MATLAB and run the script. It prints the signaling counts and generates two comparison plots.


# $\color{yellow}{\textsf{When should the UE execute a handover?}}$ 
## Implementation - V2.0 - Dynamic Mobility Model

### Objective

Extend the Version 1 signaling-counting model with a separate mobility model that determines when a stationary UE should change its serving cell based on location-based execution conditions.

### Simulation Parameters

| Parameter | Value |
|---|---:|
| Number of UEs | 1 |
| Number of cells | 4 |
| Reference satellite altitude | 600 km |
| Assumed beam movement speed | 7.56 km/s |
| Beam diameter | 50 km |
| Beam radius | 25 km |
| Cell centre spacing | 40 km |
| Along-track coverage overlap | 10 km |
| UE position | 0 km |
| Source distance threshold | 22 km |
| Target distance threshold | 23 km |
| Simulation duration | 20 s |
| Time step | 0.1 s |

### Mathematical Model

**Cell radius and along-track coverage overlap**

```math
r = \frac{D_{\text{beam}}}{2} = 25\ \text{km}
```

```math
L_{\text{overlap}} = D_{\text{beam}} - D_{\text{spacing}} = 10\ \text{km}
```

**Dynamic cell position**

```math
x_j(t) = x_j(0) + vt
```

Here, `j` is the cell index, `t` is the simulation time and `v` is the assumed beam movement speed. The initial cell positions are -25, -65, -105 and -145 km.

**Distance between the UE and each cell centre**

```math
d_j(t) = |x_{\text{UE}} - x_j(t)|
```

**Location-based handover conditions**

```math
d_{\text{source}}(t) \geq 22\ \text{km}
```

```math
d_{\text{target}}(t) \leq 23\ \text{km}
```

A handover is executed when both conditions are satisfied and the closest cell is different from the current serving cell. Successful access is assumed.

### Results

| Handover | Time (s) | Source distance (km) | Target distance (km) |
|---|---:|---:|---:|
| A → B | 6.30 | 22.63 | 17.37 |
| B → C | 11.60 | 22.70 | 17.30 |
| C → D | 16.80 | 22.01 | 17.99 |

Total handovers: 3. Final serving cell: D.

### Simulation Figures

**Figure 1 — Dynamic Satellite Cell Movement**


<img width="840" height="630" alt="v2_dyn_sat_mov" src="https://github.com/user-attachments/assets/2e490b86-dc3c-4c94-8e4e-7ceb5892db9e" />


Cell centre positions over time, with the UE remaining stationary at 0 km.

**Figure 2 — Distance Between UE and Cell Centres**

The first Figure tells us where the cells are. However, knowing their positions is not sufficient to determine whether they cover the UE.

<img width="840" height="630" alt="v2_dst_btw" src="https://github.com/user-attachments/assets/b4845007-52a7-43fd-8341-1f1d8f57f044" />


The distance between the UE and each moving cell centre. The 25 km boundary represents the assumed coverage radius.

**Figure 3 — Location-Based Handover**

The serving cell must be at least 22 km away from the UE, and the target cell must be no more than 23 km away, Because we want to switch when the current cell is approaching the end of its coverage and another cell is sufficiently close.

<img width="840" height="630" alt="v2_lbho" src="https://github.com/user-attachments/assets/1d37787c-3a65-4920-843d-506c40153201" />


The serving cell changes when the location-based conditions are satisfied.



### Assumptions and Limitations

- One-dimensional, constant-speed beam movement; no orbital propagation model.
- Cell spacing, distance thresholds and time step are illustrative modeling choices, not reported paper parameters.
- Satellite altitude is defined but does not affect the current position calculation. The initial positions encode the cell spacing directly.
- Handover success is assumed; radio measurements, propagation delay, resource admission and configuration validity are not modeled.
- V2 implements location-based execution logic, not the complete CHO signaling procedure. V1 signaling accounting has not yet been integrated, so V2 does not calculate signaling overhead reduction.

### How to Run V2

Open `NTN_CHO_Dynamic_Mobility.m` in MATLAB and run the script.




# $\color{yellow}{\textsf{How can dynamic CHO reduce signaling overhead?}}$

## Implementation - V3.0 - Integrated CHO Model

### Objective

Integrate the V1 signaling model with the V2 dynamic mobility model to investigate signaling overhead reduction during dynamic handover preparation and execution.
In V2, we only determined when the UE should execute a handover. In V3, we also determine when the network should prepare the handover.


### Simulation Parameters

| Parameter | Value |
|---|---:|
| Number of UEs | 1 |
| Number of cells | 4 |
| Satellite altitude | 600 km |
| Assumed beam movement speed | 7.56 km/s |
| Beam diameter | 50 km |
| Beam radius | 25 km |
| Cell spacing | 40 km |
| Coverage overlap | 10 km |
| Preparation threshold | 15 km |
| Source execution threshold | 22 km |
| Target execution threshold | 23 km |
| Simulation duration | 20 s |
| Time step | 0.1 s |


This separation between preparation and execution is the fundamental concept of Conditional Handover.


### Mathematical Model

**Dynamic cell position**

```math
x_j(t) = x_j(0) + vt
```

**Distance between the UE and cell centre**

```math
d_j(t) = |x_{UE} - x_j(t)|
```

**Handover preparation conditions**

```math
15 \leq d_{\text{source}}(t) \leq 25
```

```math
d_{\text{next}}(t) \leq 25
```

Preparation starts when the source cell is moving away from the UE, the next cell covers the UE and its configuration has not already been stored.

**Handover execution conditions**

```math
22 \leq d_{\text{source}}(t) \leq 25
```

```math
d_{\text{target}}(t) \leq 23
```

The target must be different from the serving cell, be the closest cell and have a stored configuration.

**Preparation signaling**

```math
S_{\text{prep}} = 3 + 2K
```

Where K is the number of target cells prepared together.

**Cumulative signaling overhead**

```math
S(t) = \sum_{k:t_k \leq t} n_k
```

Where:

- t_k: Time of a signaling event or event batch.
- n_k: Number of signaling events in that batch.

**Signaling overhead reduction**

```math
R = \frac{S_{\text{baseline}} - S_{\text{proposed}}}{S_{\text{baseline}}} \times 100\%
```

### Expected Results

| Parameter | Baseline CHO | Proposed CHO |
|---|---:|---:|
| Total handovers | 3 | 3 |
| Preparation events | 15 | 9 |
| Execution events | 6 | 6 |
| Total signaling events | 21 | 15 |
| Signaling reduction | — | 28.57% |

| Handover | Baseline time (s) | Proposed time (s) |
|---|---:|---:|
| A → B | 6.30 | 6.30 |
| B → C | 11.60 | 11.60 |
| C → D | 16.80 | 16.80 |

### Simulation Figures

**Figure 1 — Cumulative CHO Signaling Overhead**

<img width="840" height="630" alt="v3_1" src="https://github.com/user-attachments/assets/fd216e33-de2d-4a43-bef0-3915c0581f8f" />


Shows how signaling overhead increases over time during handover preparation and execution.

**Figure 2 — Signaling Overhead Comparison**

<img width="840" height="630" alt="v3_2" src="https://github.com/user-attachments/assets/baa49950-c72b-498d-844a-329dd45d1ce6" />


Compares the total signaling events generated by baseline and proposed CHO.

**Figure 3 — Dynamic Handover Comparison**

<img width="840" height="630" alt="v3_3" src="https://github.com/user-attachments/assets/ab1bbe1f-b399-4b9a-b17a-aad716484f4f" />


Both algorithms are expected to execute handovers at the same times because they use identical location-based execution conditions.


### Limitations and Motivation for V4

- The simulation considers only one stationary UE. V4 extends the model to multiple UEs with different spatial positions.
- Cell movement is simplified to one dimension. V4 also considers cross-track UE positions.
- Radio propagation and signal strength are not modeled. V4 introduces RSRP calculations, antenna gain and shadow fading.
- Signaling delivery is assumed to be instantaneous. V4 introduces command delivery delays for conventional and reactive handovers.
- Stored target-cell configurations are assumed to remain valid. V4 introduces configuration expiration and re-preparation.
- All handovers are assumed to be successful. V4 considers handover failures, radio link failures and connection re-establishment.
- Both algorithms use identical location-based execution conditions. V4 compares conventional, RSRP-based, location-based and time-based handover strategies.
- Signaling overhead is calculated using simplified event counting. V4 introduces more detailed signaling accounting.
- Distance thresholds are fixed modeling assumptions. V4 investigates the impact of different simulation parameters.
- Ping-pong handovers, random access contention and signaling storms are not considered. These aspects are investigated in V4.
- No statistical analysis is performed. V4 introduces Monte Carlo simulations and confidence intervals.

These limitations motivate the development of V4, which
extends the integrated CHO model toward a more detailed
performance evaluation under different network conditions.

This implementation is a partial reimplementation of the
reference paper, not a complete reproduction of its
system-level simulation.

### How to Run V3

Open `NTN_CHO_Integrated_V3.m` in MATLAB and run the script.


## Reference

Mehmet Izzet Saglam, "Conditional Handover for Non-Terrestrial Networks," IEEE WINCOM, 2023.

DOI: [10.1109/WINCOM59760.2023.10322919](https://doi.org/10.1109/WINCOM59760.2023.10322919)
