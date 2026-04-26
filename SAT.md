# 📚 EXAM NOTES: Network Performance & Analysis

---

# ═══════════════════════════════════════════════
# PART 1: RANDOM PROCESS & MARKOV CHAIN (Lecture 4)
# ═══════════════════════════════════════════════

## 1.1 What is a Random Process?
A **Random Process** X(t) associates a time function with a random experiment outcome.

| **Component** | **Meaning** |
|---|---|
| Sample Space S | All possible outcomes of the experiment |
| Sample Function x(t) | A single time-path for one outcome |
| Ensemble | The complete set of ALL possible time-paths |
| Time parameter t | Can be continuous or discrete |

## 1.2 The 4 Types of Random Processes

| # | Time | Value | Example from Slides |
|---|---|---|---|
| **Type 1** | **Discrete** | **Discrete** | No. of cars on road: x(n) ∈ {0, 1, 2 … 10} at t = nT |
| **Type 2** | **Discrete** | **Continuous** | Outside temperature: x(n) ∈ [−30°, +45°] at fixed intervals |
| **Type 3** | **Continuous** | **Discrete** | 8-bit digitized voice: x(t) ∈ {0, 1, 2 … 255} |
| **Type 4** | **Continuous** | **Continuous** | Analog voice waveform: x(t) ∈ [0V, 5V] |

---

## 1.3 Markov Process

**Definition:** A random process where the FUTURE depends ONLY on the PRESENT state, NOT on past states.

```
P[X(n) | X(n-1), X(n-2), ..., X(0)]  =  P[X(n) | X(n-1)]
```

This is called the **Memoryless Property** (also called the Markov Property).

**Real-World Examples from Slides:**
- Weather: today's weather depends only on yesterday's
- Bank queues: current queue length depends only on previous step
- DNA mutation, machine breakdown, car traffic at intersection

---

## 1.4 Markov Chain Classification

A Markov process with a **finite number of states** is called a **Markov Chain**.

| Type | Hold Time | Transition | Example |
|---|---|---|---|
| **Discrete Time Markov Chain (DTMC)** | Discrete (t = nT) | At fixed clock ticks: n = 0, 1, 2... | Daily weather model |
| **Continuous Time Markov Chain (CTMC)** | Continuous | Can change at ANY time | Phone call arrivals |

**Key Markov Chain Features:**
1. Each experiment outcome = one of a set of **discrete states**
2. Outcome depends ONLY on **current state**, not history
3. Chain stays in a state for a **hold time**, then moves randomly

---

## 1.5 State Transition Matrix — Full Derivation

**Rule 1:** Element p_ij = probability of going FROM state **j** TO state **i**
**Rule 2:** Columns represent the **PRESENT** state
**Rule 3:** Rows represent the **NEXT** state
**Rule 4:** Every COLUMN must sum exactly to **1.0**

### ★ Example: Weather Model (from Slides)

States: {Rain, No Rain}
- If raining today → 40% rain tomorrow, 60% no rain tomorrow
- If NOT raining today → 20% rain tomorrow, 80% no rain tomorrow

**Step 1 — Build the Transition Matrix:**
```
           Rain   No Rain
          ┌              ┐
Rain      │  0.4    0.2  │
          │              │
No Rain   │  0.6    0.8  │
          └              ┘

P = [ 0.4   0.2 ]
    [ 0.6   0.8 ]
```

**Step 2 — Verify column sums:**
```
Column 1: 0.4 + 0.6 = 1.0  ✓
Column 2: 0.2 + 0.8 = 1.0  ✓
```

**Step 3 — State Diagram:**
```mermaid
graph LR
    Rain((☁️ Rain)) -- "0.4" --> Rain
    Rain -- "0.6" --> NoRain((☀️ No Rain))
    NoRain -- "0.2" --> Rain
    NoRain -- "0.8" --> NoRain
```

**Step 4 — Find Steady State (π P = π):**
```
Let π₁ = prob(Rain),  π₂ = prob(No Rain)

Equation 1:  0.4·π₁ + 0.2·π₂ = π₁
             → -0.6·π₁ + 0.2·π₂ = 0
             → π₁ = (1/3)·π₂

Equation 2:  π₁ + π₂ = 1
             → (1/3)π₂ + π₂ = 1
             → (4/3)π₂ = 1
             → π₂ = 3/4 = 0.75

Therefore:   π₁ = 1/4 = 0.25

ANSWER: Long-run rain probability = 25%, No rain = 75%
```

---

## 1.6 ★ Example 3.8 — CSMA/CD Ethernet Network (Fully Worked)

**Problem Statement:**
In an Ethernet network (CSMA/CD), a user requests access by transmitting when the channel is NOT busy. If another user also starts at the same time → COLLISION → both stop.

**Part (a): Why use Markov Chain?**
The channel state (Idle → Transmit → Collision) depends ONLY on the current state.
Therefore it satisfies the Markov (Memoryless) property. ✓

**Part (b): Time Step?**
Time step = one **propagation delay** (time for signal to reach across network).
Collisions are detected within one round-trip propagation delay.

**Part (c): State Transition Diagram:**
```mermaid
stateDiagram-v2
    Idle --> Transmit : Channel free, start tx
    Transmit --> Success : No collision
    Transmit --> Collision : Other user also starts
    Collision --> Idle : Jam signal, backoff
    Success --> Idle : Transmission done
```

**States:**
| State | Meaning |
|---|---|
| Idle | No transmission. Channel is empty. |
| Transmit | User is sending data. |
| Collision | Two users started simultaneously. |

---

## 1.7 ★ Example 3.12 — Galton Board / Ball and Pegs (Fully Worked)

**Problem:** A ball falls through a peg board. At each peg it bounces LEFT or RIGHT with prob = 0.5.

**Part (a) — Define Markov Chain:**
- State = **horizontal column position** of the ball at level n
- State changes only based on current position (Markov property) ✓

**Part (b) — Transition Matrix:**
For positions {1, 2, 3, 4, 5}:
```
     From: 1    2    3    4    5
      ┌                          ┐
To 1  │  0   0.5   0    0    0  │
To 2  │ 0.5   0   0.5   0    0  │
To 3  │  0   0.5   0   0.5   0  │
To 4  │  0    0   0.5   0   0.5 │
To 5  │  0    0    0   0.5   0  │
      └                          ┘
```

**Part (c) — Initial Distribution (ball dropped in middle = state 3):**
```
s(0) = [0, 0, 1, 0, 0]   ← All probability at state 3
```

**Part (d) — Probability of hitting middle bucket:**
```
s(n) = P^n · s(0)
Entry for middle bucket in s(n) = probability of hitting there
```

**Part (e) — Average Money Won:**
```
E[money] = s(final) · prize_vector
         = Σ [probability at state i × prize at state i]
```

---

# ═══════════════════════════════════════════════
# PART 2: QUEUING ANALYSIS (Chapter 7)
# ═══════════════════════════════════════════════

## 2.1 What is Queuing Analysis?

**Definition:** The mathematical study of waiting lines (queues). Used to predict system performance.

**Applications:**
- Packets stored in a router buffer
- Workstations on a LAN competing for access
- Bank tellers serving customers
- Print jobs in a printer queue

**3 Components of every Queue:**
1. **Arrival Process** — how customers/packets arrive
2. **Waiting in Line** — the queue (buffer)
3. **Service/Departure Process** — how they are served and leave

---

## 2.2 Kendall's Notation (A/B/C/n/p) — Complete Table

| Symbol | Meaning | Values |
|---|---|---|
| **A** | Arrival distribution | M (Markov/Poisson), D (Deterministic/Fixed), G (General) |
| **B** | Service distribution | M, D, G, Mm (Multiple departures) |
| **C** | Number of servers | 1, 2, 3 ... |
| **n** | Queue buffer size | B (finite), ∞ (infinite, usually omitted) |
| **p** | Population size | Finite k, or infinite (usually omitted) |

**All Queue Types from Slides:**

| Queue Type | Description |
|---|---|
| **M/M/1** | Single arrival, Single departure, INFINITE buffer |
| **M/M/1/B** | Single arrival, Single departure, FINITE buffer = B |
| **M/D/1/B** | Single arrival, Deterministic departure, Finite buffer |
| **D/M/1/B** | Deterministic arrival, Single departure, Finite buffer |
| **Mm/M/1/B** | Multiple arrival, Single departure, Finite buffer |
| **M/Mm/1/B** | Single arrival, Multiple departure, Finite buffer |

---

## 2.3 Queue Performance: Throughput, Efficiency, Access Probability

**Throughput (Th):** Average packets LEAVING per time step.
```
Th = Na(out)
```

**Efficiency / Access Probability:**
```
η = pa = Na(out) / Na(in)
```
- η = 1 → No packets lost (infinite queue)
- η < 1 → Some packets dropped (finite queue)

**Traffic Conservation Law:**
```
Na(in) = Na(out) + Na(lost)
```

---

## 2.4 M/M/1 Queue — COMPLETE Step-by-Step Derivation

**Setup:**
```
a  = probability ONE packet arrives per time step
b  = 1 - a  (no arrival)
c  = probability ONE packet departs per time step
d  = 1 - c  (no departure)
```

**4 Events per time step:**
```
Event          What Happens       Probability
──────────────────────────────────────────
Arrive + Stay   Queue grows by 1   a × d = ad
Leave + No arr  Queue shrinks by 1  b × c = bc
Arrive + Leave  Queue stays same   a × c = ac
Neither         Queue stays same   b × d = bd
```

**Step 1 — Queue stays same probability (f):**
```
f = ac + bd
f₀ = 1 - ad   (special case for state 0: can't go below 0)
```

**Step 2 — State Transition Matrix:**
```
      s₀         s₁        s₂        s₃  ...
s₀ [ f₀ = 1-ad   bc         0         0  ... ]
s₁ [   ad      f=ac+bd      bc         0  ... ]
s₂ [    0         ad      f=ac+bd      bc ... ]
s₃ [    0          0         ad      f=ac+bd ]
:
```

**Step 3 — Steady-State Equation (from balance equations):**
```
diff. eq:  ad·s(i-1) - (ad+bc)·s(i) + bc·s(i+1) = 0

Solve recursively:
  s₁ = (ad/bc)·s₀
  s₂ = (ad/bc)²·s₀
  sᵢ = (ad/bc)ⁱ·s₀
```

**Step 4 — Define Distribution Index ρ:**
```
     ad
ρ =  ──   (must have ρ < 1 for stability)
     bc
```

**Step 5 — Normalization (sum of all probs = 1):**
```
Σ sᵢ = 1   (i = 0 to ∞)
s₀ · Σ ρⁱ = 1
s₀ / (1-ρ) = 1       [geometric series sum]
∴ s₀ = 1 - ρ
```

**Step 6 — FINAL ANSWERS:**
```
┌─────────────────────────────────────────────────┐
│  s₀ = 1 - ρ                                     │
│  sᵢ = (1 - ρ) · ρⁱ      for i ≥ 0              │
│  ρ  = ad / bc                                   │
│  Throughput Th = a       [= arrival rate]        │
│  Efficiency η = 1        [infinite queue]        │
│  Avg Queue Qa = ρ/(1-ρ)                         │
└─────────────────────────────────────────────────┘
```

---

## 2.5 M/M/1/B Queue (Finite Buffer)

**Key Difference:** Buffer can hold maximum B packets. When full, new arrivals are **DROPPED**.

**Modified s₀ formula:**
```
If ρ ≠ 1:    s₀ = (1-ρ) / (1-ρ^(B+1))
If ρ = 1:    s₀ = 1 / (B+1)
```

---

## 2.6 ★ Example 7.3 — M/M/1/B Queue (Full Numerical Solution)

**Given:** a = 0.6, c = 0.8, B = 4

**Step 1 — Compute all basic quantities:**
```
b = 1 - a = 1 - 0.6 = 0.4
d = 1 - c = 1 - 0.8 = 0.2
f = ac + bd = (0.6)(0.2) + (0.4)(0.8) = 0.12 + 0.32 = 0.44
f₀ = 1 - ad = 1 - (0.6)(0.2) = 1 - 0.12 = 0.88
ρ = ad/bc = (0.6)(0.2)/[(0.4)(0.8)] = 0.12/0.32 = 0.375
```

**Step 2 — State Transition Matrix P (5×5 for B=4):**
```
     s₀      s₁      s₂      s₃      s₄
  ┌                                        ┐
s₀│ 0.88    0.32     0       0       0    │
s₁│ 0.12    0.56    0.32     0       0    │
s₂│  0      0.12    0.56    0.32     0    │
s₃│  0       0      0.12    0.56    0.32  │
s₄│  0       0       0      0.12    0.68  │
  └                                        ┘
Note: Bottom-right corner = 1-bc = 1-0.32 = 0.68
(when buffer full, arrivals blocked)
```

**Step 3 — Find Steady-State Distribution:**
```
Using sᵢ = ρⁱ · s₀ and normalization:
s₀ = (1-0.375)/(1-0.375⁵) = 0.625/0.991 ≈ 0.6297

s₀ = 0.6297
s₁ = 0.375 × 0.6297 = 0.2361
s₂ = 0.375² × 0.6297 = 0.0885
s₃ = 0.375³ × 0.6297 = 0.0332
s₄ = 0.375⁴ × 0.6297 = 0.0125

Check: 0.6297 + 0.2361 + 0.0885 + 0.0332 + 0.0125 = 1.0 ✓
```

**Step 4 — Performance Results:**
```
Throughput:   Th = 0.5985 packets/step
Efficiency:   η  = 0.5985/0.6 = 99.75%
Packet loss:  Na(lost) = 0.0015 packets/step
Loss prob:    L = 0.0025 (only 0.25% dropped!)
Avg queue:    Qa = 0.5626 packets
```

---

# ═══════════════════════════════════════════════
# PART 3: ERROR CONTROL PROTOCOLS (Chapter 9)
# ═══════════════════════════════════════════════

## 3.1 ARQ Overview
**ARQ** = Automatic Repeat reQuest — uses ACKs + Timeouts for reliable transmission.

| Protocol | Noisy? | Window | Pipelining |
|---|---|---|---|
| Simplest | No (Noiseless) | — | — |
| **Stop-and-Wait** | No | — | — |
| **SW ARQ** | YES | 1 | No |
| **GBN ARQ** | YES | N | YES |
| **SR ARQ** | YES | N | YES |

---

## 3.2 Stop-and-Wait ARQ (SW ARQ) — Complete

**How it works:**
1. Sender transmits **one frame**, then STOPS
2. Waits for ACK from receiver
3. If ACK received → send next frame
4. If NAK received → retransmit same frame
5. If TIMEOUT → retransmit same frame (ACK was lost)

**Problems Solved by SW ARQ:**

| Problem | Solution |
|---|---|
| Lost Data Frame (1A) | Timer fires → retransmit |
| Lost ACK (1B) | Timer fires → retransmit duplicate (receiver ignores dup) |
| Out-of-order frames (2A) | Sequence numbers detect duplicates |
| Out-of-order ACK (2B) | Sequence numbers resolve ordering |

---

## 3.3 ★ All 4 SW ARQ Scenarios (from Slides)

**Scenario (a) — Normal Transmission:**
```mermaid
sequenceDiagram
    participant S as Sender
    participant R as Receiver
    S->>R: Frame 1
    R-->>S: ACK 1
    S->>R: Frame 2
    R-->>S: ACK 2
```

**Scenario (b) — Lost Data Frame:**
```mermaid
sequenceDiagram
    participant S as Sender
    participant R as Receiver
    S-xR: Frame 1 (LOST ✗)
    Note over S: Timeout Timer Expires
    S->>R: Retransmit Frame 1
    R-->>S: ACK 1
```

**Scenario (c) — Lost ACK:**
```mermaid
sequenceDiagram
    participant S as Sender
    participant R as Receiver
    S->>R: Frame 1
    R--xS: ACK 1 (LOST ✗)
    Note over S: Timeout Timer Expires
    S->>R: Retransmit Frame 1 (Duplicate!)
    Note over R: Receiver detects duplicate → drops it → re-sends ACK
    R-->>S: ACK 1
```

**Scenario (d) — Delayed/Late ACK:**
```mermaid
sequenceDiagram
    participant S as Sender
    participant R as Receiver
    S->>R: Frame 1
    Note over S: Timer expires before ACK arrives
    S->>R: Retransmit Frame 1 (Duplicate)
    R-->>S: Old ACK 1 (arrives late!)
    R-->>S: ACK 1 (for duplicate)
```

---

## 3.4 SW ARQ Performance Analysis

**Setup variables:**
```
n         = average frame length in bits
ε (eps)   = bit error rate (BER)
τt        = frame transmission time = n / bit_rate
τp        = propagation delay (one way)
τack      = ACK transmission time
τproc     = processing time at receiver
```

**Frame Error Probability:**
```
Pe = 1 - (1-ε)^n     [prob at least 1 bit is wrong]
Ps = 1 - Pe           [prob frame received correctly]
```

**When is SW ARQ efficient?**
```
Efficient when:  τt  >>  2τp + τack + τproc
(i.e., frame is very long compared to round-trip time)
```

**Efficiency Formula:**
```
η = Ps × τt / (τt + 2τp + τack + τproc)
  = (1-ε)^n × τt / (τt + 2τp)      [simplified, ignoring ack/proc]
```

### ★ Worked Example — SW ARQ

**Given:** n = 1000 bits, R = 1 Mbps, τp = 10 ms, ε = 10⁻³

**Step 1 — Frame transmission time:**
```
τt = n/R = 1000 / 10⁶ = 0.001 s = 1 ms
```

**Step 2 — Frame error probability:**
```
Pe = 1 - (1-10⁻³)^1000 ≈ 1 - e⁻¹ ≈ 1 - 0.368 = 0.632
```

**Step 3 — Success probability:**
```
Ps = 1 - Pe = 0.368
```

**Step 4 — Efficiency:**
```
η = Ps × τt / (τt + 2τp)
  = 0.368 × 1ms / (1ms + 20ms)
  = 0.368 / 21
  = 0.0175  (only 1.75%!)
```
**Conclusion:** Very low efficiency due to high BER and large propagation delay.

---

## 3.5 Go-Back-N ARQ (GBN ARQ) — Complete Analysis

**Definition:** Sliding window protocol. Sender sends N frames without waiting for individual ACKs.

**Key Rules:**
- Window size N > 1 (otherwise it's SW ARQ)
- If frame i is in error → receiver sends NAK(i) → sender retransmits ALL N frames starting from i
- Receiver discards all frames that arrive after an error until the erroneous frame is re-sent

**GBN vs SW ARQ Comparison:**

| Feature | SW ARQ | GBN ARQ |
|---|---|---|
| Window size | 1 | N (N > 1) |
| Pipelining | No | Yes |
| On error | Retransmit 1 frame | Retransmit ALL N frames |
| Buffer needed | 1 frame | Last N frames |
| Efficiency | Low | Higher |
| ACK type | 1 ACK per frame | 1 ACK can confirm multiple frames |

---

## 3.6 GBN ARQ — State Model

**States of the Sender:**
```
τ  = {t₁, t₂, ..., tₙ}          ← Fresh window being transmitted
R₁ = R₁,₁ ∪ R₁,₂ ∪ ... ∪ R₁,N  ← 1st retransmission states
R₂ = R₂,₁ ∪ R₂,₂ ∪ ... ∪ R₂,N  ← 2nd retransmission states
...
```

**Distribution vector (N=2 example):**
```
S = [t₁ t₂ | r₁,₁ r₁,₂ r₁,₂ | r₂,₁ r₂,₂ r₂,₂ | ...]
```

---

## 3.7 GBN ARQ — ALL Performance Formulas

**Frame error probability:**
```
e = 1 - (1-ε)^n    [prob of at least one bit error in a frame]
```

**Retransmission state probability:**
```
αk = (1-e) · eᵏ    [prob source is on k-th retransmission]
```

**Ra — Average Number of Retransmissions:**
```
Ra = Σ k·αk  (k from 1 to km)
   = e/(1-e)             [for infinite retransmissions]
```

**Na — Average Number of Frames Sent:**
```
Na = N · Ra = N · e / (1-e)
```

**Ta — Average Delay:**
```
Ta = N · τt · e / (1-e)
```

**η — GBN Efficiency:**
```
η = 1 / (1 + Na)
  = 1 / (1 + N·e/(1-e))
  = (1-e) / (1-e+Ne)
  = (1-e) / (1 + e(N-1))
```

**Throughput (Th):**
```
Th = η × (1/τt)   [frames per second]
```

**Large-Scale Example (from Slides):**
```
Window size: N = 32 frames
Max retransmissions: km = 16
Size of state vector s: 33,344
State transition matrix: 33,344 × 33,344
```

---

## 3.8 GBN ARQ Advantages & Disadvantages

| Advantages | Disadvantages |
|---|---|
| High efficiency via pipelining | Timer only at receiver side |
| Low wait time | Must store last N packets |
| One ACK can confirm many frames | Retransmits many error-free frames after 1 error |
| Multiple frames sent at once | Wasted bandwidth on retransmission |

---

# ═══════════════════════════════════════════════
# PART 4: ALL PRACTICE PROBLEMS (example.pdf — FULLY SOLVED)
# ═══════════════════════════════════════════════

## 4.1 ★ Problem 1: College Student Study Habits

**Question:** A college student studies one night, then 70% chance he won't study the next night. If he doesn't study, 60% chance he won't study the next night either. Find TPM and how often he studies in the long run.

**Step 1 — Build TPM:**
```
States: {Study (S₀), Not Study (S₁)}
- Study → Not Study:       70% (0.7)
- Study → Study:           30% (0.3)
- Not Study → Not Study:   60% (0.6)
- Not Study → Study:       40% (0.4)

      Study  Not Study
P = [  0.3    0.4  ]   ← next state = Study
    [  0.7    0.6  ]   ← next state = Not Study
```

**Step 2 — Steady state (πP = π):**
```
(π₀, π₁) × [0.3  0.4] = (π₀, π₁)
             [0.7  0.6]

Equation (2): 0.3·π₀ + 0.4·π₁ = π₀
→ -0.7·π₀ + 0.4·π₁ = 0
→ π₀ = (0.4/0.7)·π₁ = (4/7)·π₁
```

**Step 3 — Apply sum = 1:**
```
π₀ + π₁ = 1
(4/7)·π₁ + π₁ = 1
(11/7)·π₁ = 1
π₁ = 7/11       → Prob(Not Study) = 7/11
π₀ = 4/11       → Prob(Study) = 4/11
```

**ANSWER: He studies 4/11 ≈ 36.4% of the time in the long run.**

---

## 4.2 ★ Problem 2: Salesman in 3 Cities (A, B, C)

**Question:** Salesman never sells in the same city on successive days. If he's in A → next day always B. If in B or C → twice as likely to go to A as to the other city. Find long-run fraction in each city.

**Step 1 — Build TPM:**
```
From A: goes to B with prob 1 (never stays, never goes to C)
From B: A with prob 2/3, C with prob 1/3
From C: A with prob 2/3, B with prob 1/3

     A     B     C
A [  0    2/3   2/3 ]
B [  1     0    1/3 ]
C [  0    1/3    0  ]
```

**Step 2 — Steady state equations:**
```
(2/3)π_B + (2/3)π_C = π_A   ...(2)
π_A + (1/3)π_C = π_B         ...(3)
(1/3)π_B = π_C               ...(4) → π_B = 3·π_C
```

**Step 3 — Solve:**
```
From (2): (2/3)(3π_C) + (2/3)π_C = π_A
          2π_C + (2/3)π_C = π_A
          (8/3)π_C = π_A

From (1): π_A + π_B + π_C = 1
          (8/3)π_C + 3π_C + π_C = 1
          (8/3 + 4)π_C = 1
          (20/3)π_C = 1
          π_C = 3/20

π_B = 3 × 3/20 = 9/20
π_A = (8/3) × 3/20 = 8/20 = 2/5
```

**ANSWER:**
```
City A: 2/5   = 40% of the time
City B: 9/20  = 45% of the time
City C: 3/20  = 15% of the time
```

---

## 4.3 ★ Problem 3: Digital Signal Distortion

**Question:** 1 out of 15 distorted signals is followed by another distorted signal. 20 out of 23 recognizable signals are followed by another recognizable signal. Find the TPM and fraction of signals that are distorted.

**Step 1 — Build TPM:**
```
States: {Recognizable (R), Distorted (D)}

P(R→R) = 20/23,  P(R→D) = 3/23
P(D→R) = 14/15,  P(D→D) = 1/15

        R        D
P = [ 20/23   14/15 ]  ← TO Recognizable
    [  3/23    1/15 ]  ← TO Distorted
```

**Step 2 — Steady state (πP = π):**
```
(20/23)·π₁ + (14/15)·π₂ = π₁    ...(2)
(3/23)·π₁  + (1/15)·π₂  = π₂    ...(3)
π₁ + π₂ = 1                      ...(1)
```

**Step 3 — Solve equation (3):**
```
(3/23)·π₁ = π₂ - (1/15)·π₂
(3/23)·π₁ = (14/15)·π₂
π₁ = (14/15) × (23/3) × π₂
π₁ = (322/45)·π₂
```

**Step 4 — Apply sum = 1:**
```
(322/45)·π₂ + π₂ = 1
(367/45)·π₂ = 1
π₂ = 45/367
π₁ = 322/367
```

**ANSWER: Fraction of distorted signals = 45/367 ≈ 12.3%**

---

## 4.4 ★ Problem 4: Dry Day / Rainy Day Probability

**Question:** P(dry|rainy) = 1/3, P(rainy|dry) = 1/2. Given May 1 is dry, find P(May 3 dry) and P(May 5 dry).

**Step 1 — TPM:**
```
States: {Dry, Rainy}

         Dry   Rainy
P = [ 1/2    1/3  ]   ← To Dry
    [ 1/2    2/3  ]   ← To Rainy
```

**Step 2 — Initial distribution (May 1 is Dry):**
```
P(1) = [1   0]   (certain to be dry)
```

**Step 3 — Multiply for each day:**
```
P(May 2) = P(1) × P = [1  0] × [1/2  1/3] = [1/2  1/2]
                                [1/2  2/3]

P(May 3) = P(May 2) × P = [1/2  1/2] × [1/2  1/3] = [5/12  7/12]
                                         [1/2  2/3]

P(May 4) = P(May 3) × P = [5/12  7/12] × P = [29/72  43/72]

P(May 5) = P(May 4) × P = [29/72  43/72] × P = [173/432  259/432]
```

**ANSWERS:**
```
P(May 3 is Dry) = 5/12 ≈ 0.4167
P(May 5 is Dry) = 173/432 ≈ 0.4005
```

---

## 4.5 ★ Problem 5: Welding Process (2-State Markov Chain)

**Question:** State 0 = process running, State 1 = process NOT running.
P = [0.8  0.3 | 0.2  0.7]. (i) Find P(running on 3rd day) given running today. (ii) Find P(running on 3rd day) if P(running) = P(not running) = 0.5.

**Part (i) — Given running today:**
```
P(0) = [1  0]

Day 1: P(1) = [1 0] × [0.8  0.2] = [0.8  0.2]
                       [0.3  0.7]

Day 2: P(2) = [0.8  0.2] × P = [0.70  0.30]

Day 3: P(3) = [0.70  0.30] × P = [0.65  0.35]

P(running on day 3) = 0.65
```

**Part (ii) — Initial prob equally likely:**
```
P(0) = [0.5  0.5]

Day 1: P(1) = [0.5  0.5] × P = [0.55  0.45]

Day 2: P(2) = [0.55  0.45] × P = [0.575  0.425]

Day 3: P(3) = [0.575  0.425] × P = [0.5875  0.4125]

P(running on day 3) = 0.5875
```

---

## 4.6 ★ Problem 6: Man Drives Car or Takes Train

**Question:** Man never takes train 2 days in a row. If he drives one day, next day is 50-50 drive or train. On Day 1 he drives only if die shows "6". Find P(train on Day 3) and P(drives in long run).

**Step 1 — TPM:**
```
States: {Train (T), Car (C)}
P(T→T) = 0  (never 2 trains in a row!)
P(T→C) = 1
P(C→T) = 1/2
P(C→C) = 1/2

P = [ 0    1/2 ]   ← To Train
    [ 1    1/2 ]   ← To Car
```

**Step 2 — P(drives Day 1) = P(die shows 6) = 1/6:**
```
P(1) = [P(Train), P(Car)] = [5/6,  1/6]
```

**Step 3 — Day 2:**
```
P(2) = P(1) × P = [5/6  1/6] × [0   1/2] = [1/12  11/12]
                               [1   1/2]
```

**Step 4 — Day 3:**
```
P(3) = P(2) × P = [1/12  11/12] × P = [11/24  13/24]

P(Train on Day 3) = 11/24
```

**Step 5 — Steady state:**
```
(1/2)·π_car = π_train      → π_car = 2·π_train
π_train + π_car = 1
3·π_train = 1  →  π_train = 1/3

P(drives in long run) = π_car = 2/3
```

---

## 4.7 ★ Problem 7: Fair Die — Maximum Values (TPM + P²)

**Question:** Xₙ = maximum value in first n tosses of a fair die. Find TPM, P², and P(X₂=6).

**Step 1 — State space = {1, 2, 3, 4, 5, 6}**

**TPM Logic:**
- If current max = i, the max in next toss stays i if die ≤ i (prob i/6)
- Max jumps to j > i if die shows j (prob 1/6 for each j > i)

**TPM:**
```
P = (1/6) ×

     1   2   3   4   5   6
1  [ 1   1   1   1   1   1 ]
2  [ 0   2   1   1   1   1 ]
3  [ 0   0   3   1   1   1 ]
4  [ 0   0   0   4   1   1 ]
5  [ 0   0   0   0   5   1 ]
6  [ 0   0   0   0   0   6 ]
```

**P(X₂=6):**
```
Since initial distribution = [1/6, 1/6, 1/6, 1/6, 1/6, 1/6]

P(X₂=6) = Σ p_i6² × P(X₀=i)

From P²: p_i6² = 11/36 for all i = 1..5, 36/36 for i=6

P(X₂=6) = (5 × 11/36 × 1/6) + (36/36 × 1/6)
         = 55/216 + 36/216
         = 91/216
```

---

## 4.8 ★ Problem 8: Gambler's Ruin (Rs. 2, Wins Rs.4)

**Question:** Gambler starts with Rs. 2. Bets Rs. 1 at a time (win/lose with prob 1/2). Stops if Rs. 0 (ruin) or Rs. 6 (won Rs.4). Find TPM, P(lost at 5th play), P(game lasts more than 7 plays).

**Step 1 — State space = {0, 1, 2, 3, 4, 5, 6}**

**TPM:**
```
     0   1   2   3   4   5   6
0  [ 1   1/2  0   0   0   0   0 ]  ← Absorbing state
1  [ 0    0  1/2  0   0   0   0 ]
2  [ 0   1/2  0  1/2  0   0   0 ]  ← Start here
3  [ 0    0  1/2  0  1/2  0   0 ]
4  [ 0    0   0  1/2  0  1/2  0 ]
5  [ 0    0   0   0  1/2  0  1/2]
6  [ 0    0   0   0   0  1/2  1 ]  ← Absorbing state
```

**Initial distribution (starts with Rs.2):**
```
P(0) = [0, 0, 1, 0, 0, 0, 0]
```

**Step-by-step computations:**
```
P(1) = [0, 1/2, 0, 1/2, 0, 0, 0]

P(2) = [1/4, 0, 1/2, 0, 1/4, 0, 0]

P(3) = [1/4, 1/4, 0, 3/8, 0, 1/8, 0]

P(4) = [3/8, 0, 5/16, 0, 1/4, 0, 1/16]

P(5) = [3/8, 5/32, 0, 9/32, 0, 1/8, 1/16]

P(lost at 5th play) = P₅(state 0) = 3/8
```

**P(game lasts more than 7 plays):**
```
P(7) = [29/64, 7/64, 0, 27/128, 0, 13/128, 1/8]

P(game > 7 plays) = P₇(1) + P₇(2) + P₇(3) + P₇(4) + P₇(5)
                 = 7/64 + 0 + 27/128 + 0 + 13/128
                 = 14/128 + 27/128 + 13/128
                 = 54/128 = 27/64
```

---

## 4.9 ★ Problem 9: 3-State Chain with Given P and P(0)

**Question:** TPM is P = [0.1 0.5 0.4 / 0.6 0.2 0.2 / 0.3 0.4 0.3], P(0) = [0.7 0.2 0.1].
Find: (i) P[X₃=2, X₂=3, X₁=3, X₀=2], (ii) P[X₃=1 | X₂=3, X₀=2], (iii) P[X₂=3]

**Part (i):**
```
P[X₃=2, X₂=3, X₁=3, X₀=2] = p₃₂ × p₃₃ × p₂₃ × P(X₀=2)
                             = 0.4 × 0.3 × 0.2 × 0.2
                             = 0.0048
```

**Part (ii):**
```
P[X₃=1 | X₂=3, X₀=2] = P[X₃=1 | X₂=3]   (Markov property!)
                       = p₃₁ = 0.3
```

**Part (iii) — Compute P²:**
```
P² = P × P = (compute matrix multiplication):

     1      2      3
1  [0.43   0.31   0.26]
2  [0.24   0.42   0.34]
3  [0.36   0.35   0.29]

P[X₂=3] = p₁₃² × 0.7 + p₂₃² × 0.2 + p₃₃² × 0.1
         = 0.26×0.7 + 0.34×0.2 + 0.29×0.1
         = 0.182 + 0.068 + 0.029
         = 0.279
```

---

# ═══════════════════════════════════════════════
# PART 5: EXAM CHECKLIST (From Handwritten Notes)
# ═══════════════════════════════════════════════

## ✅ Lecture 4 — Random Process & Markov Chain
- [x] Define Random Process + its 4 components (S, x(t), ensemble, t)
- [x] ALL 4 types of random processes with examples (Color-coded table ↑)
- [x] Markov Process definition + memoryless property mathematical proof
- [x] Examples of Markov processes (weather, DNA, traffic... 9 examples)
- [x] Markov Chain definition vs Markov Process
- [x] 2 types of Markov Chain (DTMC vs CTMC) with differences
- [x] State Transition Matrix — rules (column sum=1, p_ij meaning)
- [x] Example 3.8 CSMA/CD — justify, time step, state diagram
- [x] Example 3.12 Galton Board — define states, TPM, initial vector, avg money
- [x] Steady-state method: πP=π with normalization

## ✅ Chapter 7 — Queuing Analysis
- [x] Define Queuing Analysis, its purpose and applications
- [x] 3 Components (Arrival, Waiting, Service)
- [x] Kendall's Notation A/B/C/n/p — all 5 symbols with values
- [x] All 6 Queue Types (M/M/1, M/M/1/B, M/D/1/B, D/M/1/B, Mm/M/1/B, M/Mm/1/B)
- [x] Throughput, Efficiency, Access Probability — definitions and formulas
- [x] Traffic Conservation equation (In = Out + Lost)
- [x] M/M/1 Queue — full derivation (ρ=ad/bc, sᵢ=(1-ρ)ρⁱ, Qa=ρ/(1-ρ))
- [x] M/M/1/B Queue — finite buffer formula for s₀
- [x] Example 7.3 numerical solution (a=0.6, c=0.8, B=4) — every step

## ✅ Chapter 9 — Error Control Protocols
- [x] SW ARQ definition, features, how it works
- [x] ALL 4 SW ARQ scenarios with sequence diagrams (a, b, c, d)
- [x] Problems + Solutions (1A, 1B, 2A, 2B)
- [x] SW ARQ performance: Pe, Ps, η formula with worked example
- [x] GBN ARQ — definition, window size N, retransmission behavior
- [x] GBN state sets: τ, R₁, R₂, ...
- [x] GBN ALL performance formulas: Ra, Ta, Na, η, Th
- [x] GBN vs SW ARQ comparison table
- [x] Advantages and Disadvantages of both protocols

---
**📌 Good Luck with Your MSC Exam! 🎓**
*All content derived from Sajeeb Saha's lecture slides and your course PDFs.*


# ═══════════════════════════════════════════════
# CHAPTER 7 EXTRA: QUEUING ANALYSIS — ALL EXAMPLES (Detailed)
# ═══════════════════════════════════════════════

## CH7-Q1: What is Queuing Analysis? Write advantages for Computer Applications.

**ANSWER:**

Queuing analysis is the mathematical study of waiting lines. It is one of the most important tools for studying communication systems.

**Purpose:** It allows us to predict:
- How many packets get processed per time step
- The average delay before a packet is served
- The buffer size needed to avoid excessive packet loss
- Which customer/packet should be served next (service discipline)

**Advantages / Applications in Computer Networks:**

| Application | How Queuing Helps |
|---|---|
| Router buffer | Calculates how large the buffer needs to be to avoid packet loss |
| LAN workstations | Predicts the access delay for stations competing for Ethernet |
| Parallel processing | Models shared memory access conflicts |
| Printer queue | Estimates average waiting time for print jobs |
| Cloud servers | Determines server capacity needed for a traffic load |

**Key Definitions:**
- Queue: The waiting line (customers not yet being served)
- System: All customers in area (waiting + being served)
- Server: The entity processing customers (router, teller, CPU)

---

## CH7-Q2: Explain Kendall's Notation — Define each symbol with all possible values.

**Notation: A/B/C/n/p**

| Symbol | Meaning | Values |
|---|---|---|
| **A** | Arrival distribution | M = Markovian (Poisson), D = Deterministic, G = General |
| **B** | Service distribution | M = Markovian, D = Deterministic, G = General, Mm = Multiple departures |
| **C** | Number of servers | 1, 2, 3 ... |
| **n** | Queue size (buffer) | B = finite integer; if omitted means infinite |
| **p** | Population size | Finite k, or infinite (usually omitted) |

**All Queue Types:**

| Queue | Arrival | Service | Buffer | Meaning |
|---|---|---|---|---|
| M/M/1 | Markov | Markov | Infinite | Standard internet buffer model |
| M/M/1/B | Markov | Markov | B (finite) | Router buffer — drops packets when full |
| M/D/1/B | Markov | Fixed | B | Fixed-rate server (constant service time) |
| D/M/1/B | Fixed | Markov | B | Regular injection, random service time |
| Mm/M/1/B | Multiple | Markov | B | Burst arrivals (many packets at once) |
| M/Mm/1/B | Markov | Multiple | B | Multiple packets served per step |

---

## CH7-Q3: Define Throughput, Efficiency, and Traffic Conservation — with formulas and example.

**Throughput (Th):**
```
The average number of packets that successfully LEAVE the queue per time step.
Th = Na(out)
```

**Efficiency / Access Probability (η = pa):**
```
η = Na(out) / Na(in)

This is the fraction of incoming traffic that is successfully served.
When η = 1: zero packet loss (infinite queue)
When η < 1: some packets dropped (finite queue, buffer overflows)
```

**Traffic Conservation Law:**
```
Everything that comes in either goes out or is lost:

Na(in) = Na(out) + Na(lost)

Rearranging:
Na(lost) = Na(in) × (1 - η)
```

**Worked Example:**
```
Given: Na(in) = 0.8 packets/step, η = 0.9975

Na(out)  = 0.8 × 0.9975 = 0.7980 packets/step  (successfully forwarded)
Na(lost) = 0.8 × (1-0.9975) = 0.8 × 0.0025 = 0.002 packets/step  (dropped)
```

---

## CH7-Q4: Derive the M/M/1 Queue — Complete derivation from scratch

**Parameters:**
```
a = probability one packet arrives per time step
b = 1 - a (no arrival)
c = probability one packet departs per time step
d = 1 - c (no departure)
```

**STEP 1 — Four Possible Events Each Time Step:**
```
Event              Prob   Effect
─────────────────────────────────
Arrive + No Leave  ad     Queue grows +1
Leave + No Arrive  bc     Queue shrinks -1
Arrive + Leave     ac     Queue same size
No event           bd     Queue same size
```

**STEP 2 — 'Stay Same' Probability:**
```
f  = ac + bd       (for states i ≥ 1)
f₀ = 1 - ad        (state 0 — cannot shrink below 0)
```

**STEP 3 — State Transition Matrix:**
```
       s₀       s₁      s₂     s₃    ...
s₀ [ 1-ad       bc       0      0    ... ]
s₁ [   ad     ac+bd      bc     0    ... ]
s₂ [    0       ad     ac+bd    bc   ... ]
s₃ [    0        0       ad   ac+bd  ... ]
```

**STEP 4 — Balance Equation (from πP = π):**
```
For state 0:    ad·s₀ = bc·s₁           → s₁ = (ad/bc)·s₀
For state 1:    ad·s₁ = bc·s₂           → s₂ = (ad/bc)²·s₀
General:        sᵢ    = (ad/bc)ⁱ·s₀     ...(*)
```

**STEP 5 — Define Distribution Index ρ:**
```
ρ = ad/bc       Condition for stability: ρ < 1
```

**STEP 6 — Find s₀ by normalisation:**
```
Σ sᵢ = 1   (i=0 to ∞)
s₀ × (1 + ρ + ρ² + ...) = 1
s₀ × 1/(1-ρ) = 1
∴ s₀ = 1 - ρ
```

**STEP 7 — Final Answers:**
```
sᵢ = (1 - ρ) · ρⁱ      for i ≥ 0
ρ  = ad/bc              (must be < 1)
Qa = ρ/(1-ρ)            (average queue length)
Th = a                  (throughput = arrival rate)
η  = 1                  (100% efficiency — infinite queue, zero loss)
```

---

## CH7-Q5: Derive M/M/1/B Queue — Finite Buffer Modification

**Key Difference:** Queue can hold MAXIMUM B packets. Arrivals when full are DROPPED.

**Changes from M/M/1:**
- States are bounded: only s₀, s₁, ..., sB (B+1 states total)
- At state sB (full): new arrivals blocked → top-right entry = 1-bc

**State equations are the same:** sᵢ = ρⁱ · s₀

**But normalization sum goes from 0 to B, not ∞:**
```
Σsᵢ = s₀(1 + ρ + ρ² + ... + ρᴮ) = 1

Using geometric sum formula:
s₀ × [(1 - ρᴮ⁺¹)/(1 - ρ)] = 1

∴ s₀ = (1-ρ) / (1-ρᴮ⁺¹)     if ρ ≠ 1
   s₀ = 1/(B+1)               if ρ = 1
```

**Efficiency formula:**
```
η = 1 - sB     (1 minus probability buffer is full)
```

---

## CH7-Q6 ★ Example 7.3 Full Solution — M/M/1/B (a=0.6, c=0.8, B=4)

**GIVEN:** a = 0.6, c = 0.8, B = 4

**STEP 1 — Basic quantities:**
```
b = 1 - 0.6 = 0.4
d = 1 - 0.8 = 0.2
ad = 0.6 × 0.2 = 0.12
bc = 0.4 × 0.8 = 0.32
f  = ac + bd = 0.6×0.2 + 0.4×0.8 = 0.12 + 0.32 = 0.44
f₀ = 1 - ad = 1 - 0.12 = 0.88
fB = 1 - bc = 1 - 0.32 = 0.68
ρ  = ad/bc = 0.12/0.32 = 0.375
```

**STEP 2 — The 5×5 Transition Matrix:**
```
     s₀     s₁     s₂     s₃     s₄
s₀ [0.88   0.32    0      0      0   ]
s₁ [0.12   0.56   0.32    0      0   ]
s₂ [ 0     0.12   0.56   0.32    0   ]
s₃ [ 0      0     0.12   0.56   0.32 ]
s₄ [ 0      0      0     0.12   0.68 ]
```

**STEP 3 — Equilibrium Distribution:**
```
s₀ = (1-0.375)/(1-0.375⁵)
   = 0.625/(1-0.00742)
   = 0.625/0.99258
   = 0.6297

s₁ = 0.375 × 0.6297 = 0.2361
s₂ = 0.375² × 0.6297 = 0.0885
s₃ = 0.375³ × 0.6297 = 0.0332
s₄ = 0.375⁴ × 0.6297 = 0.0125

Sum verification: 0.6297+0.2361+0.0885+0.0332+0.0125 = 1.000 ✓
```

**STEP 4 — Performance:**
```
Throughput Th = 0.5985 packets/step
Efficiency η  = 0.5985/0.6 = 0.9975 = 99.75%
Avg queue Qa  = 1×0.2361 + 2×0.0885 + 3×0.0332 + 4×0.0125 = 0.5627
Packet loss L = 1 - η = 0.0025 = 0.25%
```

---

# ═══════════════════════════════════════════════
# CHAPTER 9 EXTRA: ERROR CONTROL — ALL EXAMPLES (Detailed)
# ═══════════════════════════════════════════════

## CH9-Q1: What does Stop-and-Wait mean? What is ARQ? Define SW ARQ fully.

**ARQ = Automatic Repeat reQuest**
Error control method using acknowledgements + timeouts for reliable transmission over noisy channels.

**Stop-and-Wait meaning:**
- After sending ONE frame, sender STOPS and WAITS for ACK
- Nothing else is sent until the reply is received (or timeout fires)

**SW ARQ = Stop-and-Wait + Timeout Timer + Sequence Numbers**

**Full Mechanism:**
```
Step 1: Sender puts sequence number (0 or 1) in frame header
Step 2: Sender transmits the frame → starts TIMEOUT TIMER
Step 3: Receiver checks frame using error detection code

  Case A — No errors:
    → Receiver sends ACK(seq_no)
    → Sender receives ACK → cancels timer → sends NEXT frame

  Case B — Errors detected:
    → Receiver sends NAK(seq_no)
    → Sender receives NAK → RETRANSMIT same frame

  Case C — Timer fires (no ACK or NAK received):
    → Sender assumes frame (or ACK) was lost
    → RETRANSMIT same frame automatically
```

---

## CH9-Q2: Describe the 4 SW ARQ Scenarios with full explanation

**Scenario (a) — Normal:**
```
Sender ──── Frame 1 ────────────────► Receiver
           (arrives with no errors)
Sender ◄─── ACK 1 ─────────────────── Receiver
Sender ──── Frame 2 ────────────────► Receiver  (next frame sent)
```
EXPLANATION: Normal working. Frame arrives, receiver checks it, sends ACK. Sender moves to next frame.

**Scenario (b) — Lost Frame:**
```
Sender ──── Frame 1 ───X                Receiver  (frame LOST)
       [Timer started]
       [TIMEOUT FIRES!]
Sender ──── Frame 1 ────────────────► Receiver  (RETRANSMIT)
Sender ◄─── ACK 1 ─────────────────── Receiver
```
EXPLANATION: Frame lost in network. Receiver never gets it, sends nothing. Sender's timer fires and retransmits.

**Scenario (c) — Lost ACK:**
```
Sender ──── Frame 1 ────────────────► Receiver  (frame OK)
       [Timer started]
                         ACK 1 ──X             (ACK LOST!)
       [TIMEOUT FIRES!]
Sender ──── Frame 1 ────────────────► Receiver  (DUPLICATE sent)
                                      Receiver detects dup via seq no.
                                      Discards duplicate, re-sends ACK
Sender ◄─── ACK 1 ─────────────────── Receiver
```
EXPLANATION: Frame arrived fine but ACK got lost. Timer fires. Duplicate frame arrives. Receiver detects this using sequence number, discards it, and re-ACKs.

**Scenario (d) — Delayed ACK:**
```
Sender ──── Frame 1 ────────────────► Receiver
       [Timer started, ACK slow!]
       [TIMEOUT FIRES before ACK!]
Sender ──── Frame 1 ────────────────► Receiver  (unnecessary duplicate)
Sender ◄─── ACK 1 ─────────────────── Receiver  (old ACK arrives late)
Sender ◄─── ACK 1 ─────────────────── Receiver  (ACK for duplicate)
```
EXPLANATION: ACK was delayed by network congestion. Timer fired unnecessarily. Both the duplicate and old ACK arrive. Sequence numbers let sender and receiver sort it out correctly.

---

## CH9-Q3: Problems Solved by ARQ — Full Analysis

| Problem | Root Cause | SW ARQ Solution |
|---|---|---|
| **1A Lost Frame** | Frame corrupted or dropped | Timer fires → sender retransmits |
| **1B Lost ACK** | ACK corrupted or dropped | Timer fires → sender retransmits (receiver re-ACKs) |
| **2A Duplicate Frame** | Retransmit caused by 1B | Sequence numbers: receiver identifies & discards duplicate |
| **2B Out-of-order ACK** | Old ACK arrives late | Sequence numbers: ACK matched to correct frame number |

---

## CH9-Q4: SW ARQ Performance — Complete Derivation of η

**STEP 1 — Transmission Cycle Time T:**
```
One cycle = transmit frame + propagation to receiver + ACK propagation back

T = τt + τp + τack + τp + τproc
  ≈ τt + 2τp            (ignoring small τack and τproc)
```

**STEP 2 — Frame Error Probability:**
```
Pe = 1 - (1-ε)^n      [prob ≥ 1 bit error in n-bit frame]
Ps = (1-ε)^n           [prob frame received correctly]
```

**STEP 3 — Useful Fraction of Time:**
```
Efficiency = Useful time in cycle / Total cycle time

Useful time = τt × Ps    (only Ps fraction of cycles are useful)
Total time  = T per attempt × average number of attempts

η = Ps × τt / T
  = (1-ε)^n × τt / (τt + 2τp)

Or using a = τp/τt:
η = (1-ε)^n / (1 + 2a)
```

---

## CH9-Q5 ★ SW ARQ Worked Example

**GIVEN:** n=1000 bits, R=1 Mbps, τp=10 ms, ε=10⁻³

**STEP 1 — Frame time:** τt = 1000/10⁶ = 1 ms

**STEP 2 — Error prob:** Pe = 1-(1-10⁻³)^1000 ≈ 1-e⁻¹ ≈ 0.632

**STEP 3 — Success prob:** Ps = 1-0.632 = 0.368

**STEP 4 — Ratio a:** a = τp/τt = 10ms/1ms = 10

**STEP 5 — Efficiency:**
```
η = Ps/(1+2a) = 0.368/(1+20) = 0.368/21 = 0.0175 ≈ 1.75%
```

CONCLUSION: Only 1.75% useful! Terrible because BER is high AND propagation delay is long.

---

## CH9-Q6: GBN ARQ — Define, Explain, and Derive ALL Performance Metrics

**Definition:** Sliding window protocol. Sender sends N frames WITHOUT waiting for individual ACKs.

**Behavior:**
```
1. Sender fills window with N frames → transmits all N
2. Receiver checks each frame for errors
3. If frame i has error → NAK(i) sent → sender GOES BACK to i
4. Sender retransmits ALL N frames starting from i (even error-free ones!)
5. Receiver discards frames received after the bad one
```

### ALL Performance Formulas — Derived Step by Step

**Frame error probability:**
```
e = 1 - (1-ε)^n
```

**Alpha_k (prob of k-th retransmission):**
```
αk = e^k × (1-e)       [fail k times then succeed]
```

**Average retransmissions Ra:**
```
Ra = Σ k·αk (k=1 to ∞)
   = (1-e) × Σ k·eᵏ
   = (1-e) × e/(1-e)²
   = e/(1-e)
```

**Average frames sent Na:**
```
Na = N × Ra = N·e/(1-e)
(retransmit all N frames per error event)
```

**Average delay Ta:**
```
Ta = N × τt × Ra = N·τt·e/(1-e)
```

**GBN Efficiency η:**
```
η = 1/(1+Na)
  = 1/(1 + N·e/(1-e))
  = (1-e)/(1-e+Ne)
  = (1-e)/(1+e(N-1))
```

**Throughput:**
```
Th = η/τt   [frames per second]
```

---

## CH9-Q7 ★ GBN ARQ Worked Example

**GIVEN:** n=1000 bits, N=4, R=1 Mbps, ε=10⁻⁴

**STEP 1:** τt = 1ms

**STEP 2:** e = 1-(1-10⁻⁴)^1000 ≈ 1-e^(-0.1) ≈ 0.0952

**STEP 3:** Ra = 0.0952/(1-0.0952) = 0.0952/0.9048 ≈ 0.1052

**STEP 4:** Na = 4 × 0.1052 = 0.421 extra frames per delivery

**STEP 5:** Ta = 4 × 1ms × 0.1052 = 0.421 ms extra delay

**STEP 6:**
```
η = (1-e)/(1+e(N-1))
  = 0.9048/(1+0.0952×3)
  = 0.9048/1.2856
  = 0.7039 ≈ 70.4%
```

**STEP 7:** Th = 0.7039/0.001 = 703.9 frames/s ≈ 704 kbps

**Result: GBN at 70.4% vs SW ARQ at 1.75% — GBN is ~40× more efficient!**

---

## CH9-Q8: GBN vs SW ARQ — Full Comparison

| Feature | SW ARQ | GBN ARQ |
|---|---|---|
| Window size | 1 (one frame only) | N frames (pipelining) |
| Pipelining | No — idle while waiting for ACK | Yes — N frames in flight |
| On error | Retransmit 1 frame | Retransmit ALL N frames |
| Buffer needed | 1 frame only | Last N frames at sender |
| Efficiency | η = Ps/(1+2a) ← very low | η = (1-e)/(1+e(N-1)) ← higher |
| When best | Short propagation, long frames | Long propagation, small frames |
| Sequence bits | 1 bit (0 or 1) | Need ≥ log₂(N+1) bits |
| Complexity | Very simple | Moderate |

---

## CH9-Q9: Advantages & Disadvantages of Both ARQ Protocols

**Stop-and-Wait ARQ:**
```
✅ Advantages:
  - Works on noisy channels (error control)
  - Also provides flow control
  - Very simple to implement
  - Timer implementation straightforward

❌ Disadvantages:
  - Efficiency is very low (channel idle during propagation)
  - Only ONE frame in flight at a time
  - No pipelining
  - Timer must be set for each individual frame
  - Sender and receiver window size = 1
```

**Go-Back-N ARQ:**
```
✅ Advantages:
  - Much higher efficiency via pipelining (N frames in flight)
  - Low wait time at receiver
  - One ACK can acknowledge multiple frames (cumulative)
  - Widely used in real protocols (HDLC, TCP)

❌ Disadvantages:
  - Timeout timer runs at receiver side only
  - Transmitter must store the last N packets in buffer
  - After ONE error: ALL N frames are retransmitted (even error-free ones!)
  - Wastes bandwidth when error rate is high
```

---

*📌 END OF COMPLETE EXAM NOTES — All content sourced from course PDFs (Lecture 4, Chapter 7, Chapter 9) by Sajeeb Saha, JnU*


# ════════════════════════════════════════════════════════════════
# 🎯 BONUS SECTION: EXTRA PRACTICE EXAMPLES WITH DIAGRAMS
# ════════════════════════════════════════════════════════════════

---

## 🎓 EXTRA MARKOV CHAIN EXAMPLES (Question First → Then Answer)

---

### 🧪 Bonus Example M-1: The Student Exam Markov Chain 😂

**📌 QUESTION:**

A student's study session can be modelled as a Markov Chain with 3 states:
- **State 0 = Studying 📚**
- **State 1 = Sleeping 😴**
- **State 2 = Gaming 🎮**

Transitions observed:
- **If Studying:** 30% study again, 50% fall asleep, 20% start gaming
- **If Sleeping:** 40% wake up to study, 40% keep sleeping, 20% wake up gaming
- **If Gaming:** 10% stop to study, 30% fall asleep, 60% keep gaming

**(a)** Write the State Transition Matrix P.
**(b)** Verify each column sums to 1.
**(c)** If student is currently Studying, find distribution after 2 steps.
**(d)** Find the steady-state distribution π using πP = π.
**(e)** In the long run what % of time is spent Gaming?

---

**✅ FULL SOLUTION:**

**Part (a) — State Transition Matrix:**

> Rule: Columns = Present state, Rows = Next state

```
              Study   Sleep   Gaming
            ┌                       ┐
Study   →   │  0.3    0.4    0.1   │
            │                       │
Sleep   →   │  0.5    0.4    0.3   │
            │                       │
Gaming  →   │  0.2    0.2    0.6   │
            └                       ┘

P = [ 0.3  0.4  0.1 ]
    [ 0.5  0.4  0.3 ]
    [ 0.2  0.2  0.6 ]
```

**Part (b) — Column Sum Verification:**
```
Column 1 (Study):   0.3 + 0.5 + 0.2 = 1.0  ✓
Column 2 (Sleep):   0.4 + 0.4 + 0.2 = 1.0  ✓
Column 3 (Gaming):  0.1 + 0.3 + 0.6 = 1.0  ✓
```

**State Transition Diagram:**

```mermaid
graph LR
    Study((📚 Study))
    Sleep((😴 Sleep))
    Gaming((🎮 Gaming))

    Study  -- "0.3" --> Study
    Study  -- "0.5" --> Sleep
    Study  -- "0.2" --> Gaming
    Sleep  -- "0.4" --> Study
    Sleep  -- "0.4" --> Sleep
    Sleep  -- "0.2" --> Gaming
    Gaming -- "0.1" --> Study
    Gaming -- "0.3" --> Sleep
    Gaming -- "0.6" --> Gaming
```

**Part (c) — Distribution after 2 steps (start = Studying):**

```
Initial: s(0) = [1,  0,  0]    (100% in Study state)

Step 1:  s(1) = s(0) × P
              = [1 0 0] × [0.3  0.4  0.1]
                           [0.5  0.4  0.3]
                           [0.2  0.2  0.6]
              = [0.3,  0.4,  0.1]      (just the first row of P)

   Meaning after 1 step:  30% studying, 40% sleeping, 10% gaming (+ ... hmm)
   Wait: s(1) = [1×0.3 + 0×0.5 + 0×0.2,  1×0.4 + 0×0.4 + 0×0.2,  1×0.1 + 0×0.3 + 0×0.6]
              = [0.30,  0.40,  0.20]   ← Note: sums to 0.9? No:

   Actually:  [0.3+0.5+0.2 are the column values]
   For row vector × matrix: s(1)_j = Σ s(0)_i × P_ij
   s(1)_Study  = 1×0.3 + 0×0.4 + 0×0.1 = 0.3
   s(1)_Sleep  = 1×0.5 + 0×0.4 + 0×0.3 = 0.5
   s(1)_Gaming = 1×0.2 + 0×0.2 + 0×0.6 = 0.2
   s(1) = [0.3,  0.5,  0.2]

Step 2:  s(2) = s(1) × P
   s(2)_Study  = 0.3×0.3 + 0.5×0.4 + 0.2×0.1 = 0.09 + 0.20 + 0.02 = 0.31
   s(2)_Sleep  = 0.3×0.5 + 0.5×0.4 + 0.2×0.3 = 0.15 + 0.20 + 0.06 = 0.41
   s(2)_Gaming = 0.3×0.2 + 0.5×0.2 + 0.2×0.6 = 0.06 + 0.10 + 0.12 = 0.28

   s(2) = [0.31,  0.41,  0.28]

ANSWER: After 2 sessions:  31% Studying,  41% Sleeping,  28% Gaming
```

**Part (d) — Steady-State (πP = π):**
```
Let π = [π₀, π₁, π₂]

Equation 1:  0.3π₀ + 0.4π₁ + 0.1π₂ = π₀  →  -0.7π₀ + 0.4π₁ + 0.1π₂ = 0  ...(A)
Equation 2:  0.5π₀ + 0.4π₁ + 0.3π₂ = π₁  →   0.5π₀ - 0.6π₁ + 0.3π₂ = 0  ...(B)
Equation 3:  π₀ + π₁ + π₂ = 1                                              ...(C)

From (A): 7π₀ = 4π₁ + π₂                   ...(A')
From (B): 5π₀ + 3π₂ = 6π₁  →  π₁ = (5π₀ + 3π₂)/6   ...(B')

Substitute (B') into (A'):
7π₀ = 4×(5π₀ + 3π₂)/6 + π₂
7π₀ = (20π₀ + 12π₂)/6 + π₂
42π₀ = 20π₀ + 12π₂ + 6π₂
22π₀ = 18π₂
π₀ = (9/11)π₂

From (B'): π₁ = (5×(9/11)π₂ + 3π₂)/6 = ((45/11) + 3)π₂/6 = (78/11)π₂/6 = (13/11)π₂

From (C): (9/11)π₂ + (13/11)π₂ + π₂ = 1
          (9+13+11)/11 × π₂ = 1
          (33/11)π₂ = 1   →   3π₂ = 1
          π₂ = 1/3 ≈ 0.333

π₁ = (13/11) × (1/3) = 13/33 ≈ 0.394
π₀ = (9/11)  × (1/3) = 9/33  ≈ 0.273
```

**Part (e) — Conclusion:**
```
┌──────────────────────────────────────────────────────┐
│  Long-run time distribution:                         │
│  📚 Studying  →  π₀ = 9/33  ≈ 27.3%                │
│  😴 Sleeping  →  π₁ = 13/33 ≈ 39.4%                │
│  🎮 Gaming    →  π₂ = 11/33 ≈ 33.3%                │
└──────────────────────────────────────────────────────┘

😂 Faculty Comment:
The student spends 33% of time gaming and only 27% studying.
This is a STABLE Markov chain — stability here means the student
will stay in this pattern forever unless the transition matrix changes.
Probability of passing = left as an exercise for the student. 😅
```

---

### 🧪 Bonus Example M-2: Tea or Coffee? ☕🍵

**📌 QUESTION:**

Every morning a student either makes **Tea (T)** or **Coffee (C)**.
- If they had Tea yesterday → 70% chance Tea again, 30% chance Coffee
- If they had Coffee yesterday → 40% chance Tea, 60% chance Coffee

**(a)** Write the Transition Matrix P.
**(b)** Draw the State Transition Diagram.
**(c)** If they had Tea on Day 1, what is P(Coffee on Day 3)?
**(d)** Find the steady state — in the long run, how often do they drink Tea?

---

**✅ FULL SOLUTION:**

**Part (a) — Matrix:**
```
States: T = Tea, C = Coffee

        Tea   Coffee
      ┌              ┐
Tea   │  0.7   0.4  │
Coffee│  0.3   0.6  │
      └              ┘

P = [ 0.7  0.4 ]
    [ 0.3  0.6 ]

Column check:  0.7 + 0.3 = 1.0 ✓   |   0.4 + 0.6 = 1.0 ✓
```

**Part (b) — State Diagram:**

```mermaid
graph LR
    T((☕ Tea))
    C((🍵 Coffee))

    T -- "0.7 (stay Tea)" --> T
    T -- "0.3 (switch)" --> C
    C -- "0.4 (switch)" --> T
    C -- "0.6 (stay Coffee)" --> C
```

**How to READ this diagram:**
- The arrow from Tea → Tea labelled 0.7 means: if you are at Tea, you stay at Tea with 70% probability
- The arrow from Tea → Coffee labelled 0.3 means: you switch to Coffee with 30% probability
- Every node's OUTGOING arrows must add to 1.0

**Part (c) — P(Coffee on Day 3) given Tea on Day 1:**

```
Day 1 (given): s(1) = [Tea=1,  Coffee=0]

Day 2: s(2) = s(1) × P
  Tea(2)    = 1×0.7 + 0×0.4 = 0.7
  Coffee(2) = 1×0.3 + 0×0.6 = 0.3
  s(2) = [0.7,  0.3]

Day 3: s(3) = s(2) × P
  Tea(3)    = 0.7×0.7 + 0.3×0.4 = 0.49 + 0.12 = 0.61
  Coffee(3) = 0.7×0.3 + 0.3×0.6 = 0.21 + 0.18 = 0.39
  s(3) = [0.61,  0.39]

ANSWER: P(Coffee on Day 3) = 0.39 = 39%
```

**Part (d) — Steady State:**
```
Let π = [π_T, π_C]

Equation 1:  0.7π_T + 0.4π_C = π_T
             → -0.3π_T + 0.4π_C = 0
             → π_T = (4/3)π_C

Equation 2:  π_T + π_C = 1
             (4/3)π_C + π_C = 1
             (7/3)π_C = 1
             π_C = 3/7 ≈ 0.4286

             π_T = 4/7 ≈ 0.5714

ANSWER: In the long run, 4/7 ≈ 57% Tea, 3/7 ≈ 43% Coffee.
```

---

## 🚦 EXTRA QUEUING ANALYSIS EXAMPLES WITH DIAGRAMS

---

### 🧪 Bonus Example Q-1: The Coffee Shop Queue 🏪

**📌 QUESTION:**

A campus coffee shop can be modelled as an **M/M/1/B queue**.
- Customers arrive with probability **a = 0.5** per minute
- The barista serves one customer with probability **c = 0.7** per minute
- Maximum queue size (including person being served) = **B = 3**

**(a)** Draw the Queue System Diagram.
**(b)** Compute ρ, f, f₀, and fB.
**(c)** Write the State Transition Matrix P.
**(d)** Find the equilibrium distribution s₀, s₁, s₂, s₃.
**(e)** Compute Throughput, Efficiency η, and Average Queue Size Qa.
**(f)** What happens if B is increased to 5? Explain qualitatively.

---

**✅ FULL SOLUTION:**

**Part (a) — Queue System Flowchart:**

```mermaid
graph LR
    A[👥 Customers arrive
prob = 0.5 per min] --> Q
    subgraph Coffee Shop System
        Q[📋 Queue
Max B=3 people] --> S[☕ Barista
Server]
    end
    S --> D[✅ Customer leaves
prob = 0.7 per min]
    Q -. Full! Customer rejected .-> R[❌ Turned Away]

    style Q fill:#ffe0b2,stroke:#ff9800
    style S fill:#e8f5e9,stroke:#4caf50
    style R fill:#ffebee,stroke:#f44336
```

**What this diagram shows:**
- Customers arrive randomly at the shop (Markovian arrivals, prob a per step)
- They wait in the queue if server is busy
- If the queue is FULL (all 3 spots taken) → customer is turned away (LOST)
- Barista serves one customer per step with probability c

**Part (b) — Basic Calculations:**
```
Given: a = 0.5, c = 0.7, B = 3

b = 1 - a = 1 - 0.5 = 0.5     (prob no arrival)
d = 1 - c = 1 - 0.7 = 0.3     (prob no departure)

ad = 0.5 × 0.3 = 0.15           (arrive + no departure → queue grows)
bc = 0.5 × 0.7 = 0.35           (no arrival + departure → queue shrinks)

f  = ac + bd
   = (0.5)(0.7) + (0.5)(0.3)
   = 0.35 + 0.15
   = 0.50                       (queue stays same size, intermediate states)

f₀ = 1 - ad = 1 - 0.15 = 0.85  (state 0: can't go below 0)
fB = 1 - bc = 1 - 0.35 = 0.65  (state 3: arrivals BLOCKED when full)

ρ  = ad/bc = 0.15/0.35 = 3/7 ≈ 0.4286
```

**Stability check:**
```
ρ = 0.4286 < 1  ✓ → Queue is STABLE
The barista serves faster than customers arrive, so queue won't grow infinitely.
```

**Part (c) — State Transition Matrix (4×4 for B=3):**

```
           State = Number of customers in system

States: s₀=0 people, s₁=1 person, s₂=2 people, s₃=3 people (FULL)

Each entry P[row][col] = prob of going from column state to row state

         s₀=0   s₁=1   s₂=2   s₃=3
        ┌                             ┐
s₀=0   │  0.85   0.35    0      0   │  ← stay at 0 (f₀), or depart from 1
s₁=1   │  0.15   0.50   0.35    0   │  ← arrival from 0, stay at 1, depart from 2
s₂=2   │   0     0.15   0.50   0.35 │  ← arrive from 1, stay at 2, depart from 3
s₃=3   │   0      0     0.15   0.65 │  ← arrive from 2, stay at 3 (fB, no more entry)
        └                             ┘

Where each entry:
  0.15 = ad   (queue grows: arrival + no departure)
  0.35 = bc   (queue shrinks: departure + no arrival)
  0.50 = f    (queue stays same)
  0.85 = f₀   (queue at 0, stays at 0: only bc can't apply when empty)
  0.65 = fB   (queue at max B, arrivals blocked)
```

**Column Verification:**
```
Col 1 (s₀):  0.85 + 0.15 + 0 + 0 = 1.0  ✓
Col 2 (s₁):  0.35 + 0.50 + 0.15 + 0 = 1.0  ✓
Col 3 (s₂):  0 + 0.35 + 0.50 + 0.15 = 1.0  ✓
Col 4 (s₃):  0 + 0 + 0.35 + 0.65 = 1.0  ✓
```

**Part (d) — Equilibrium Distribution:**

```
Using sᵢ = ρⁱ × s₀:

s₁ = 0.4286 × s₀
s₂ = 0.4286² × s₀ = 0.1837 × s₀
s₃ = 0.4286³ × s₀ = 0.0787 × s₀

Normalisation:
s₀(1 + 0.4286 + 0.1837 + 0.0787) = 1
s₀ × 1.6910 = 1
s₀ = 1/1.6910 = 0.5913

s₀ = 0.5913    (59.1% of time: shop EMPTY)
s₁ = 0.2535    (25.4% of time: 1 customer)
s₂ = 0.1086    (10.9% of time: 2 customers)
s₃ = 0.0465    ( 4.7% of time: FULL — customers turned away!)

Check: 0.5913 + 0.2535 + 0.1086 + 0.0465 = 0.9999 ≈ 1.0  ✓
```

**Map to Queue State Diagram:**

```
Probability "bar chart":

s₀ ████████████████████████████  59.1% (empty)
s₁ ████████████▌                 25.4% (1 person)
s₂ █████▌                        10.9% (2 people)
s₃ ██▌                            4.7% (full — loss!)
```

**Part (e) — Performance Calculations:**

```
Throughput Th (packets/step leaving per step):
Th = c × (1 - s₀)       [prob departure × prob queue not empty]
   = 0.7 × (1 - 0.5913)
   = 0.7 × 0.4087
   = 0.2861 customers/minute

But arrival rate = a = 0.5. So:
Efficiency η = Th / a = 0.2861 / 0.5 = 0.5722 ≈ 57.2%

Meaning: 57.2% of customers are served, 42.8% are turned away!
(High loss rate because B=3 is too small for this traffic)

Average Queue Size Qa:
Qa = Σ i × sᵢ  (i = 0 to B)
   = 0×0.5913 + 1×0.2535 + 2×0.1086 + 3×0.0465
   = 0 + 0.2535 + 0.2172 + 0.1395
   = 0.6102 customers on average
```

**ANSWER SUMMARY:**
```
┌─────────────────────────────────────────────────────────┐
│  ρ = 0.4286 (stable ✓)                                  │
│  s₀ = 0.5913  — empty 59% of time                      │
│  s₃ = 0.0465  — full  4.7% of time                     │
│  Throughput  Th = 0.286 customers/min                   │
│  Efficiency  η  = 57.2% ← LOW! Too many customers lost  │
│  Avg Queue   Qa = 0.61 customers                        │
└─────────────────────────────────────────────────────────┘
```

**Part (f) — What if B = 5?**
```
With larger buffer (B=5):
- More customers can WAIT instead of being TURNED AWAY
- Efficiency η will INCREASE (fewer losses)
- Average queue size Qa will INCREASE (more people waiting)
- Throughput Th will also increase slightly (more customers served)

Key insight: Increasing B improves efficiency but increases average delay.
There is always a trade-off between loss rate and delay in queuing systems.
```

---

### 🧪 Bonus Example Q-2: University Computer Lab 🖥️

**📌 QUESTION:**

A university computer lab has **1 available computer** (M/M/1/B queue):
- Students arrive with probability **a = 0.4** per hour
- A student finishes and frees the computer with probability **c = 0.6** per hour
- **Maximum capacity B = 2** (1 using + 1 waiting only)

**(a)** Draw the System Flowchart.
**(b)** Compute all parameters and ρ.
**(c)** Write State Transition Matrix.
**(d)** Find all sᵢ values.
**(e)** Compute η and the probability that an arriving student is turned away.

---

**✅ FULL SOLUTION:**

**Part (a) — System Diagram:**

```mermaid
graph LR
    IN[🎓 Students arrive
a = 0.4 per hour]
    W[⏳ Waiting spot
max 1 student]
    C[💻 Computer
being used]
    OUT[✅ Student done
c = 0.6 per hour]
    LOST[❌ Turned away
no room!]

    IN --> W
    W --> C
    C --> OUT
    IN -. if B=2 full .-> LOST

    style C fill:#bbdefb,stroke:#1565c0
    style W fill:#fff9c4,stroke:#f9a825
    style LOST fill:#ffcdd2,stroke:#c62828
```

**States:**
```
s₀ = 0 students   (lab empty, computer free)
s₁ = 1 student    (computer busy, no one waiting)
s₂ = 2 students   (computer busy + 1 waiting = FULL)
```

**Part (b) — Parameters:**
```
a = 0.4, b = 0.6, c = 0.6, d = 0.4

ad = 0.4 × 0.4 = 0.16    (queue grows)
bc = 0.6 × 0.6 = 0.36    (queue shrinks)
f  = ac + bd = 0.4×0.6 + 0.6×0.4 = 0.24 + 0.24 = 0.48
f₀ = 1 - ad = 0.84
fB = 1 - bc = 0.64

ρ  = ad/bc = 0.16/0.36 = 4/9 ≈ 0.444

ρ < 1 ✓ → System is STABLE
```

**Part (c) — 3×3 Transition Matrix:**
```
         s₀     s₁     s₂
        ┌                   ┐
s₀     │  0.84   0.36    0  │
s₁     │  0.16   0.48   0.36│
s₂     │   0     0.16   0.64│
        └                   ┘
```

**How to understand each cell:**
```
P[s₀→s₀] = 0.84 = f₀ = 1 - ad
  Reason: When lab is empty, it stays empty unless BOTH an arrival happens AND no one was there to serve.
  In state s₀ there is no packet → departure can't happen → stay at 0 unless arrival.
  Actually: stay at s₀ = prob(no arrival) + prob(arrival but... impossible here since empty)
  = b = 0.6? No — at s₀ empty, the only way to leave s₀ is arrival (ad).
  So P[s₀→s₀] = 1 - ad = 0.84 ✓

P[s₁→s₀] = 0.36 = bc
  Reason: State 1 → 0 needs departure without arrival = bc = 0.36 ✓

P[s₁→s₂] = 0.16 = ad
  Reason: State 1 → 2 needs arrival without departure = ad = 0.16 ✓
```

**Part (d) — Equilibrium Distribution:**
```
s₁ = ρ × s₀ = (4/9) × s₀ = 0.444 s₀
s₂ = ρ² × s₀ = (4/9)² × s₀ = 0.198 s₀

Normalisation:
s₀(1 + 0.444 + 0.198) = 1
s₀ × 1.642 = 1
s₀ = 0.6090

s₀ = 0.6090   (60.9% time lab is empty)
s₁ = 0.2704   (27.0% time 1 student working)
s₂ = 0.1206   (12.1% time full — next student turned away!)

Queue state diagram:
s₀ [EMPTY]   ──── 60.9%
s₁ [USING]   ──── 27.0%
s₂ [FULL ⚠️] ──── 12.1%
```

**Part (e) — Efficiency and Loss Probability:**
```
Efficiency η = 1 - sB = 1 - s₂ = 1 - 0.1206 = 0.8794 ≈ 87.9%

Meaning: 87.9% of arriving students get access to the computer.
12.1% of arriving students are turned away (lab full).

Probability that arriving student is turned away = s₂ = 12.1%

To reduce this:
  → Increase B (add more waiting chairs)
  → Increase c (faster computers or more lab hours)
  → Reduce a (stagger class schedules)
```

---

### 🧪 Bonus Example Q-3: Quick M/M/1 Question

**📌 QUESTION:**

In an M/M/1 queue (infinite buffer):
- Arrival probability a = 0.3 per time step
- Departure probability c = 0.8 per time step

**(a)** Compute ρ.
**(b)** Find the probability that the queue is empty.
**(c)** Find the probability that exactly 2 packets are in the queue.
**(d)** Find the average queue length Qa.
**(e)** Is this system stable? Why?

**✅ SOLUTION:**

```
Given: a = 0.3, b = 0.7, c = 0.8, d = 0.2

Step 1 — Distribution index:
ρ = ad/bc = (0.3)(0.2)/[(0.7)(0.8)] = 0.06/0.56 = 0.1071

Step 2 — s₀:
s₀ = 1 - ρ = 1 - 0.1071 = 0.8929 ≈ 89.3%
(Queue is empty almost 90% of the time! System very lightly loaded)

Step 3 — Probability of exactly 2 packets:
s₂ = (1-ρ) × ρ² = 0.8929 × (0.1071)² = 0.8929 × 0.01147 = 0.01024 ≈ 1.0%

Step 4 — Average queue size:
Qa = ρ/(1-ρ) = 0.1071/(1-0.1071) = 0.1071/0.8929 = 0.1200 packets

Step 5 — Stability check:
ρ = 0.1071 << 1 → System is VERY stable.
The server (c=0.8) is much faster than arrivals (a=0.3) → very low load.
```

**ANSWER TABLE:**
```
┌────────────────────────────────────────┐
│  ρ   = 0.107   (very light load)       │
│  s₀  = 89.3%   (empty most of time)   │
│  s₂  = 1.0%    (2 packets: rare)      │
│  Qa  = 0.12    (almost no queue!)     │
│  η   = 1.0     (infinite buffer)      │
│  Th  = 0.3     (= arrival rate a)     │
└────────────────────────────────────────┘
```

---

*📌 EXAM TIP: For ALL queuing questions:*
*1. First compute ρ and check stability (ρ < 1)*
*2. Compute s₀ using the correct formula (M/M/1 vs M/M/1/B)*
*3. Then compute all other sᵢ = ρⁱ × s₀*
*4. Verify sum = 1*
*5. Then compute Th, η, Qa from the distribution*

---

**📌 Good Luck with Your MSC Exam! 🎓**
*All content derived from Sajeeb Saha's lecture slides and your course PDFs.*
