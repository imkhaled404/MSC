# 📚 EXAM NOTES: Network Performance & Analysis

# ═══════════════════════════════════════════════

# PART 1: RANDOM PROCESS & MARKOV CHAIN (Lecture 4)

# ═══════════════════════════════════════════════

## 1.1 What is a Random Process?

A **Random Process** X(t) associates a time function with a random experiment outcome.

| **Component**        | **Meaning**                                 |
| -------------------- | ------------------------------------------- |
| Sample Space S       | All possible outcomes of the experiment     |
| Sample Function x(t) | A single time-path for one outcome          |
| Ensemble             | The complete set of ALL possible time-paths |
| Time parameter t     | Can be continuous or discrete               |

## 1.2 The 4 Types of Random Processes

| #          | Time           | Value          | Example from Slides                                         |
| ---------- | -------------- | -------------- | ----------------------------------------------------------- |
| **Type 1** | **Discrete**   | **Discrete**   | No. of cars on road: x(n) ∈ {0, 1, 2 … 10} at t = nT        |
| **Type 2** | **Discrete**   | **Continuous** | Outside temperature: x(n) ∈ [−30°, +45°] at fixed intervals |
| **Type 3** | **Continuous** | **Discrete**   | 8-bit digitized voice: x(t) ∈ {0, 1, 2 … 255}               |
| **Type 4** | **Continuous** | **Continuous** | Analog voice waveform: x(t) ∈ [0V, 5V]                      |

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

| Type                                    | Hold Time         | Transition                           | Example             |
| --------------------------------------- | ----------------- | ------------------------------------ | ------------------- |
| **Discrete Time Markov Chain (DTMC)**   | Discrete (t = nT) | At fixed clock ticks: n = 0, 1, 2... | Daily weather model |
| **Continuous Time Markov Chain (CTMC)** | Continuous        | Can change at ANY time               | Phone call arrivals |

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

| Symbol | Meaning              | Values                                                   |
| ------ | -------------------- | -------------------------------------------------------- |
| **A**  | Arrival distribution | M (Markov/Poisson), D (Deterministic/Fixed), G (General) |
| **B**  | Service distribution | M, D, G, Mm (Multiple departures)                        |
| **C**  | Number of servers    | 1, 2, 3 ...                                              |
| **n**  | Queue buffer size    | B (finite), ∞ (infinite, usually omitted)                |
| **p**  | Population size      | Finite k, or infinite (usually omitted)                  |

**All Queue Types from Slides:**

| Queue Type   | Description                                            |
| ------------ | ------------------------------------------------------ |
| **M/M/1**    | Single arrival, Single departure, INFINITE buffer      |
| **M/M/1/B**  | Single arrival, Single departure, FINITE buffer = B    |
| **M/D/1/B**  | Single arrival, Deterministic departure, Finite buffer |
| **D/M/1/B**  | Deterministic arrival, Single departure, Finite buffer |
| **Mm/M/1/B** | Multiple arrival, Single departure, Finite buffer      |
| **M/Mm/1/B** | Single arrival, Multiple departure, Finite buffer      |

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

| Protocol          | Noisy?         | Window | Pipelining |
| ----------------- | -------------- | ------ | ---------- |
| Simplest          | No (Noiseless) | —      | —          |
| **Stop-and-Wait** | No             | —      | —          |
| **SW ARQ**        | YES            | 1      | No         |
| **GBN ARQ**       | YES            | N      | YES        |
| **SR ARQ**        | YES            | N      | YES        |

---

## 3.2 Stop-and-Wait ARQ (SW ARQ) — Complete

**How it works:**

1. Sender transmits **one frame**, then STOPS
2. Waits for ACK from receiver
3. If ACK received → send next frame
4. If NAK received → retransmit same frame
5. If TIMEOUT → retransmit same frame (ACK was lost)

**Problems Solved by SW ARQ:**

| Problem                  | Solution                                                  |
| ------------------------ | --------------------------------------------------------- |
| Lost Data Frame (1A)     | Timer fires → retransmit                                  |
| Lost ACK (1B)            | Timer fires → retransmit duplicate (receiver ignores dup) |
| Out-of-order frames (2A) | Sequence numbers detect duplicates                        |
| Out-of-order ACK (2B)    | Sequence numbers resolve ordering                         |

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

| Feature       | SW ARQ             | GBN ARQ                           |
| ------------- | ------------------ | --------------------------------- |
| Window size   | 1                  | N (N > 1)                         |
| Pipelining    | No                 | Yes                               |
| On error      | Retransmit 1 frame | Retransmit ALL N frames           |
| Buffer needed | 1 frame            | Last N frames                     |
| Efficiency    | Low                | Higher                            |
| ACK type      | 1 ACK per frame    | 1 ACK can confirm multiple frames |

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

| Advantages                      | Disadvantages                                    |
| ------------------------------- | ------------------------------------------------ |
| High efficiency via pipelining  | Timer only at receiver side                      |
| Low wait time                   | Must store last N packets                        |
| One ACK can confirm many frames | Retransmits many error-free frames after 1 error |
| Multiple frames sent at once    | Wasted bandwidth on retransmission               |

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
P = [0.8 0.3 | 0.2 0.7]. (i) Find P(running on 3rd day) given running today. (ii) Find P(running on 3rd day) if P(running) = P(not running) = 0.5.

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

**📌 Good Luck with Your Exam! 🎓**
