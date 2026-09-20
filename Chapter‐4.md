<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Chapter 4 — USB Speeds, Timing &amp; Electrical Signaling</h1><blockquote><p><strong>Goal:</strong> Understand how USB 2.0 communication moves from logical protocol concepts down to the physical USB bus — including USB speeds, D+/D− signaling, device speed detection, reset, NRZI, bit stuffing, timing, and High-Speed negotiation.</p></blockquote><hr><h2>📚 Chapter Objectives</h2><p>By the end of this chapter, you should be able to:</p><ul><li><p>Explain Low-Speed, Full-Speed, and High-Speed USB</p></li><li><p>Distinguish signaling rate from actual data throughput</p></li><li><p>Understand the role of D+ and D−</p></li><li><p>Explain differential signaling</p></li><li><p>Understand USB pull-up and pull-down concepts</p></li><li><p>Explain how the host detects device attachment</p></li><li><p>Understand USB bus reset</p></li><li><p>Explain how device speed is identified</p></li><li><p>Understand NRZI encoding</p></li><li><p>Explain bit stuffing</p></li><li><p>Understand the purpose of the SYNC field</p></li><li><p>Understand why USB uses a controlled bit-level representation</p></li><li><p>Explain High-Speed negotiation at a conceptual level</p></li><li><p>Understand the relationship between speed, timing, and packet transmission</p></li><li><p>Connect physical signaling to protocol-analyzer traces</p></li><li><p>Answer common USB physical-layer interview questions</p></li></ul><hr><h1>4.1 USB Has Multiple Layers</h1><p>So far, we have mainly discussed the logical USB model:</p><pre><code class="language-text">Host
 |
Pipe
 |
Endpoint
 |
Transfer
 |
Transaction
 |
Packet
</code></pre><p>But eventually all of this information has to travel over physical wires.</p><p>A useful layered mental model is:</p><pre><code class="language-text">Application
     |
     v
USB Driver
     |
     v
USB Protocol
     |
     v
Packets / Transactions
     |
     v
Encoding
     |
     v
Electrical Signaling
     |
     v
USB Cable
</code></pre><p>Therefore:</p><blockquote><p>A USB packet is a logical protocol object, but it ultimately becomes electrical transitions on the USB bus.</p></blockquote><hr><h1>4.2 USB 2.0 Speeds</h1><p>USB 2.0 defines three signaling speeds:</p>
Speed | Signaling Rate | Typical Name
-- | -- | --
Low-Speed | 1.5 Mb/s | LS
Full-Speed | 12 Mb/s | FS
High-Speed | 480 Mb/s | HS

<p>These numbers describe the signaling rate.</p><p>They should <strong>not</strong> be interpreted as guaranteed application-level throughput.</p><p>For example:</p><pre><code class="language-text">480 Mb/s
</code></pre><p>does not mean:</p><pre><code class="language-text">60 MB/s guaranteed application throughput
</code></pre><p>There is protocol overhead, scheduling, packet overhead, host-controller behavior, device limitations, and other factors.</p><hr><h1>4.3 Bits Per Second vs Bytes Per Second</h1><p>USB speeds are normally expressed in:</p><pre><code class="language-text">bits/second
</code></pre><p>not:</p><pre><code class="language-text">bytes/second
</code></pre><p>Remember:</p><pre><code class="language-text">1 Byte = 8 bits
</code></pre><p>Therefore:</p><pre><code class="language-text">480 Mb/s ÷ 8 = 60 MB/s
</code></pre><p>This is only a theoretical conversion of the raw bit rate.</p><p>It is <strong>not</strong> a statement that a USB application will achieve 60 MB/s.</p><hr><h1>4.4 Why Raw Bit Rate Is Not Throughput</h1><p>Suppose a USB bus operates at:</p><pre><code class="language-text">480 Mb/s
</code></pre><p>There are still many things consuming bus capacity:</p><pre><code class="language-text">Packet headers
Token packets
Data packets
Handshake packets
Inter-packet timing
Protocol overhead
Host scheduling
Bus sharing
Transfer type constraints
Device processing
</code></pre><p>Therefore:</p><pre><code class="language-text">Raw signaling rate
        ↓
Protocol efficiency
        ↓
Scheduling
        ↓
Device limitations
        ↓
Application throughput
</code></pre><p>This distinction is essential when discussing USB performance.</p><hr><h1>4.5 USB Uses Two Data Lines</h1><p>Traditional USB 2.0 uses two signal wires:</p><pre><code class="language-text">D+
D-
</code></pre><p>Along with:</p><pre><code class="language-text">VBUS
GND
</code></pre><p>A simplified cable view is:</p><pre><code class="language-text">+----------------------+
| USB Cable            |
|                      |
| VBUS                 |
| D+                   |
| D-                   |
| GND                  |
+----------------------+
</code></pre><p>For this chapter, the most important signals are:</p><pre><code class="language-text">D+
D-
</code></pre><p>because USB data is communicated using these signal lines.</p><hr><h1>4.6 Differential Signaling</h1><p>USB uses differential signaling on D+ and D−.</p><p>The receiver does not simply look at one wire in isolation.</p><p>Instead, it determines the state based on the relationship between the two signal lines.</p><p>Conceptually:</p><pre><code class="language-text">D+ ──────────────┐
                 │
                 │ Differential Receiver
                 │
D- ──────────────┘
</code></pre><p>The key idea is:</p><blockquote><p>Information is represented by the difference between the two signal lines.</p></blockquote><hr><h1>4.7 Why Differential Signaling?</h1><p>Differential signaling provides important advantages for communication over a cable.</p><p>Noise that affects both signal wires in a similar way can be rejected by the differential receiver.</p><p>Conceptually:</p><pre><code class="language-text">Without differential signaling:

Signal + Noise
      |
      v
    Receiver
</code></pre><p>versus:</p><pre><code class="language-text">Differential:

D+ + Noise
D- + Noise
     |
     v
Differential Receiver
     |
     v
Common noise can be rejected
</code></pre><p>This is one reason differential signaling is widely used in high-speed digital interfaces.</p><hr><h1>4.8 D+ and D− Are Not Simply "0 Wire" and "1 Wire"</h1><p>A common beginner misconception is:</p><pre><code class="language-text">D+ = bit value
D- = opposite bit value
</code></pre><p>That is too simplistic.</p><p>USB uses differential signaling and encoding.</p><p>The logical data stream is transformed into physical signaling according to the USB encoding rules.</p><p>Therefore:</p><pre><code class="language-text">Logical Data
     |
     v
USB Encoding
     |
     v
D+ / D− Signaling
</code></pre><p>This becomes particularly important when studying NRZI and bit stuffing.</p><hr><h1>4.9 USB Bus States</h1><p>At the electrical level, USB uses defined bus states based on the relationship between D+ and D−.</p><p>For USB 2.0 low/full-speed signaling, two important concepts are:</p><pre><code class="language-text">J state
K state
</code></pre><p>The meaning of J and K depends on the operating speed.</p><p>This is an important point:</p><blockquote><p>J and K are not universally equivalent to one fixed D+/D− voltage relationship regardless of speed.</p></blockquote><p>Instead, their interpretation depends on the signaling speed.</p><hr><h1>4.10 Differential State Concept</h1><p>A simplified conceptual model is:</p><pre><code class="language-text">          D+
           |
           |       +---------+
           +------&gt;|         |
                   | Receiver|
           +------&gt;|         |
           |       +---------+
          D-
</code></pre><p>The receiver determines the differential state.</p><p>At the protocol level, these states are interpreted as signaling conditions such as:</p><pre><code class="language-text">J
K
SE0
SE1
</code></pre><p>We will use these concepts extensively when discussing reset, packets, and bus state transitions.</p><hr><h1>4.11 SE0</h1><p>One important USB bus condition is:</p><pre><code class="language-text">SE0
</code></pre><p>which stands for:</p><blockquote><p>Single-Ended Zero</p></blockquote><p>Conceptually, both data lines are driven to the low state.</p><pre><code class="language-text">D+ = 0
D- = 0
</code></pre><p>SE0 has special protocol significance.</p><p>For example, USB bus reset is associated with an extended SE0 condition.</p><hr><h1>4.12 Why Reset Is Special</h1><p>When a USB host wants to reset a USB bus/device, it drives the bus into the reset signaling condition for the required duration.</p><p>Conceptually:</p><pre><code class="language-text">Normal Bus Activity
       |
       v
      SE0
       |
       | Reset interval
       v
Device Reset
       |
       v
Device enters default state
</code></pre><p>Reset is therefore not just a software flag.</p><p>It is represented by a physical bus condition.</p><hr><h1>4.13 Device Attachment Detection</h1><p>USB devices use pull-up/pull-down signaling mechanisms that allow the host to detect attachment and infer the device's initial signaling speed.</p><p>A simplified conceptual picture is:</p><pre><code class="language-text">Host
 |
 +---- D+
 |
 +---- D-
 |
Device
 |
 +---- Pull-up / signaling circuitry
</code></pre><p>The host observes the state of the bus.</p><p>The pull-up arrangement indicates whether the attached device initially presents itself as:</p><pre><code class="language-text">Low-Speed
</code></pre><p>or:</p><pre><code class="language-text">Full-Speed
</code></pre><p>High-Speed operation is negotiated later.</p><hr><h1>4.14 Pull-Up Concept</h1><p>A USB device uses a pull-up on one of the data lines to indicate its presence and initial speed class.</p><p>Conceptually:</p><pre><code class="language-text">             VBUS
              |
           Device
              |
          Pull-up
              |
        +-----+-----+
        |           |
       D+           D-
</code></pre><p>The exact line used distinguishes the initial Low-Speed vs Full-Speed signaling mode.</p><p>The important conceptual rule is:</p><pre><code class="language-text">D+ pull-up → Full-Speed indication
D- pull-up → Low-Speed indication
</code></pre><p>High-Speed devices initially attach using Full-Speed signaling characteristics and later negotiate High-Speed operation.</p><hr><h1>4.15 Host Pull-Downs</h1><p>The host side provides pull-down behavior on the data lines.</p><p>Conceptually:</p><pre><code class="language-text">Host                     Device

D+ ── pull-down ──────── D+ ── pull-up
D- ── pull-down ──────── D-
</code></pre><p>The interaction between the host pull-downs and device pull-up allows the host to detect attachment.</p><p>This is an important part of the USB physical connection model.</p><hr><h1>4.16 Why the Host Needs Attachment Detection</h1><p>USB is host controlled.</p><p>The host needs to know:</p><pre><code class="language-text">Is a device attached?
What initial signaling speed does it use?
Is the bus idle or active?
</code></pre><p>The electrical termination/pull-up arrangement provides the physical information needed to begin the process.</p><p>The host can then proceed with:</p><pre><code class="language-text">Attachment
   ↓
Detection
   ↓
Reset
   ↓
Enumeration
</code></pre><hr><h1>4.17 Initial Speed vs High-Speed Operation</h1><p>A very important USB 2.0 concept is:</p><blockquote><p>A High-Speed-capable device does not simply appear electrically as 480 Mb/s immediately after attachment.</p></blockquote><p>Instead, the device initially attaches using the appropriate lower-speed signaling behavior and High-Speed capability is established through a negotiation process.</p><p>Conceptually:</p><pre><code class="language-text">Attach
  |
  v
Initial FS signaling
  |
  v
Reset
  |
  v
High-Speed negotiation
  |
  v
High-Speed operation
</code></pre><p>This is why High-Speed USB has a specific negotiation mechanism.</p><hr><h1>4.18 High-Speed "Chirp"</h1><p>High-Speed negotiation uses a signaling sequence commonly called:</p><blockquote><p><strong>Chirp</strong></p></blockquote><p>The basic idea is:</p><pre><code class="language-text">Full-Speed signaling
       |
       v
Reset
       |
       v
Chirp signaling
       |
       v
High-Speed mode
</code></pre><p>The device and host exchange specific electrical signaling patterns during reset/negotiation.</p><p>At a conceptual level:</p><pre><code class="language-text">Device
   |
   | Chirp K/J signaling
   |
   v
Host
   |
   | Response
   |
   v
High-Speed established
</code></pre><p>The exact electrical sequence and timing will become important when studying High-Speed behavior in detail.</p><hr><h1>4.19 Why Chirp Exists</h1><p>The host needs to determine whether the attached device supports High-Speed operation.</p><p>The device needs to determine whether the host/hub supports High-Speed operation.</p><p>The negotiation therefore establishes:</p><pre><code class="language-text">Host capability
        +
Device capability
        ↓
High-Speed operation
</code></pre><p>If High-Speed negotiation does not succeed, the connection continues at the appropriate lower speed.</p><hr><h1>4.20 USB Signaling Is Not Just "Clock + Data"</h1><p>Unlike a simple synchronous digital interface, USB does not expose a dedicated clock wire.</p><p>There is no separate:</p><pre><code class="language-text">USB_CLK
</code></pre><p>wire in the USB 2.0 data pair.</p><p>Instead, timing information is recovered from the signal transitions.</p><p>This is why encoding and transition behavior matter.</p><p>Conceptually:</p><pre><code class="language-text">D+ / D-
   |
   v
Transitions
   |
   v
Clock/Data Recovery
   |
   v
Recovered bit timing
</code></pre><hr><h1>4.21 NRZI Encoding</h1><p>USB uses:</p><blockquote><p><strong>NRZI — Non-Return-to-Zero Inverted</strong></p></blockquote><p>encoding.</p><p>This is one of the most important physical-layer concepts in USB.</p><p>A simplified conceptual rule is:</p><pre><code class="language-text">Data 0 → transition
Data 1 → no transition
</code></pre><p>The important point is that the physical signal transition behavior represents the data.</p><hr><h1>4.22 Why NRZI Helps</h1><p>Consider a long sequence of <code inline="">1</code> bits.</p><p>With the simplified USB NRZI rule:</p><pre><code class="language-text">1111111111
</code></pre><p>produces:</p><pre><code class="language-text">No transition
No transition
No transition
...
</code></pre><p>That creates a long period without transitions.</p><p>But the receiver needs transitions to maintain timing synchronization.</p><p>USB therefore uses another mechanism:</p><blockquote><p><strong>Bit stuffing</strong></p></blockquote><hr><h1>4.23 Bit Stuffing</h1><p>USB inserts a stuffed bit after a defined number of consecutive <code inline="">1</code> bits in the data stream.</p><p>The purpose is to guarantee enough signal transitions for clock recovery.</p><p>Conceptually:</p><pre><code class="language-text">Original:

111111

After stuffing:

1111110
       ^
    Stuffed bit
</code></pre><p>The receiver removes the stuffed bit during decoding.</p><p>Therefore:</p><pre><code class="language-text">Transmitter
    |
    v
Bit Stuffing
    |
    v
NRZI Encoding
    |
    v
Physical Bus
</code></pre><p>And on reception:</p><pre><code class="language-text">Physical Bus
    |
    v
NRZI Decoding
    |
    v
Bit Unstuffing
    |
    v
Original Data
</code></pre><hr><h1>4.24 Why Bit Stuffing Is Necessary</h1><p>The key reason is timing recovery.</p><p>Without enough transitions:</p><pre><code class="language-text">Receiver
   |
   X
No transition information
</code></pre><p>The receiver could lose track of bit timing.</p><p>Bit stuffing forces a transition pattern into sufficiently long runs of identical logical data.</p><p>This is a classic interview question.</p><hr><h1>4.25 NRZI + Bit Stuffing Mental Model</h1><p>Think of the complete process like this:</p><pre><code class="language-text">USB Packet Data
       |
       v
Bit Stuffing
       |
       v
NRZI Encoding
       |
       v
D+ / D-
       |
       v
USB Cable
       |
       v
Receiver
       |
       v
NRZI Decoding
       |
       v
Bit Unstuffing
       |
       v
Recovered Data
</code></pre><p>This is a much more useful mental model than memorizing NRZI in isolation.</p><hr><h1>4.26 The SYNC Field</h1><p>USB packets begin with a synchronization field.</p><p>Its purpose is to help the receiver synchronize to the incoming packet stream.</p><p>Conceptually:</p><pre><code class="language-text">Packet

+-------+--------+---------+-----+
| SYNC  | Packet |  Data   | EOP |
+-------+--------+---------+-----+
</code></pre><p>The SYNC pattern provides predictable transitions that help the receiver establish timing before the rest of the packet arrives.</p><hr><h1>4.27 Why SYNC Is Important</h1><p>Imagine a receiver that has been idle.</p><p>A packet arrives.</p><p>The receiver needs to determine:</p><pre><code class="language-text">Where does the packet begin?
What is the bit timing?
When should data sampling occur?
</code></pre><p>The SYNC field helps establish this.</p><p>Therefore:</p><pre><code class="language-text">SYNC
 ↓
Synchronization
 ↓
Packet decoding
</code></pre><hr><h1>4.28 End of Packet</h1><p>USB packets also have an explicit end-of-packet condition.</p><p>Conceptually:</p><pre><code class="language-text">+-------+----------+------+
| SYNC  | Payload  | EOP  |
+-------+----------+------+
</code></pre><p>The receiver uses the bus signaling to determine that the packet has ended.</p><p>This allows the next bus state or packet/transaction to be interpreted correctly.</p><hr><h1>4.29 Packet Timing</h1><p>At a high level:</p><pre><code class="language-text">Packet
 |
 +-- SYNC
 |
 +-- Packet fields
 |
 +-- CRC / other fields as applicable
 |
 +-- EOP
</code></pre><p>Every bit occupies a defined amount of time based on the signaling speed.</p><p>Therefore:</p><pre><code class="language-text">Higher signaling rate
        ↓
Shorter bit time
        ↓
More bits transmitted per second
</code></pre><hr><h1>4.30 Bit Time</h1><p>A useful conceptual relationship is:</p><pre><code class="language-text">Bit Time = 1 / Bit Rate
</code></pre><p>For example, at Full-Speed:</p><pre><code class="language-text">12 Mb/s
</code></pre><p>the nominal bit time is approximately:</p><pre><code class="language-text">83.33 ns
</code></pre><p>At High-Speed:</p><pre><code class="language-text">480 Mb/s
</code></pre><p>the nominal bit time is approximately:</p><pre><code class="language-text">2.083 ns
</code></pre><p>This dramatic reduction in bit time is one reason High-Speed USB has substantially different physical-layer requirements.</p><hr><h1>4.31 Why High-Speed Is More Challenging</h1><p>Compare:</p><pre><code class="language-text">Full-Speed
12 Mb/s
</code></pre><p>with:</p><pre><code class="language-text">High-Speed
480 Mb/s
</code></pre><p>High-Speed has:</p><pre><code class="language-text">40× higher signaling rate
</code></pre><p>than Full-Speed.</p><p>That means much tighter requirements on:</p><ul><li><p>signal integrity</p></li><li><p>timing</p></li><li><p>receiver behavior</p></li><li><p>cable characteristics</p></li><li><p>impedance</p></li><li><p>termination</p></li><li><p>PCB routing</p></li><li><p>connector quality</p></li></ul><p>At 480 Mb/s, physical-layer effects become much more significant.</p><hr><h1>4.32 USB 2.0 High-Speed Is Not Just Faster Full-Speed</h1><p>High-Speed USB uses substantially different electrical signaling behavior from Low-/Full-Speed USB.</p><p>Therefore, it is useful to think of USB 2.0 as having:</p><pre><code class="language-text">Low/Full-Speed signaling
+
High-Speed signaling
</code></pre><p>rather than simply:</p><pre><code class="language-text">Same physical protocol × 40
</code></pre><p>High-Speed introduces different electrical requirements and negotiation behavior.</p><hr><h1>4.33 Speed and Packet Timing</h1><p>Suppose two packets contain the same number of bits.</p><p>At:</p><pre><code class="language-text">12 Mb/s
</code></pre><p>the packet takes significantly longer to transmit than at:</p><pre><code class="language-text">480 Mb/s
</code></pre><p>Conceptually:</p><pre><code class="language-text">12 Mb/s

|------------------------------|
             Packet


480 Mb/s

|------|
 Packet
</code></pre><p>This is why High-Speed allows much more data to fit within a given scheduling period.</p><p>However, actual USB throughput still depends on protocol overhead and scheduling.</p><hr><h1>4.34 USB Frame Timing</h1><p>USB uses time-based scheduling structures.</p><p>For Full-Speed and Low-Speed operation, the host schedules activity in:</p><pre><code class="language-text">1 ms frames
</code></pre><p>High-Speed introduces:</p><pre><code class="language-text">125 µs microframes
</code></pre><p>So:</p><pre><code class="language-text">Full-Speed:
1 frame = 1 ms

High-Speed:
1 microframe = 125 µs
</code></pre><p>This will become very important when we study scheduling and bandwidth.</p><hr><h1>4.35 Frame vs Microframe</h1><p>A useful conceptual diagram:</p><pre><code class="language-text">Full-Speed

|--------- 1 ms ---------|
          Frame


High-Speed

|--125µs--|--125µs--|--125µs--|--125µs--|
 Microframe  Microframe  Microframe  Microframe
</code></pre><p>There are eight 125 µs intervals in 1 ms:</p><pre><code class="language-text">1 ms / 125 µs = 8
</code></pre><p>High-Speed scheduling therefore provides much finer time granularity.</p><hr><h1>4.36 Why Timing Matters</h1><p>USB is not simply:</p><pre><code class="language-text">Send bytes whenever possible.
</code></pre><p>The host must schedule bus transactions while respecting:</p><ul><li><p>frame/microframe timing</p></li><li><p>transfer type</p></li><li><p>endpoint requirements</p></li><li><p>available bandwidth</p></li><li><p>transaction duration</p></li><li><p>bus state</p></li><li><p>device responses</p></li></ul><p>Therefore:</p><pre><code class="language-text">USB Performance
      |
      +-- Signaling rate
      +-- Packet overhead
      +-- Scheduling
      +-- Endpoint requirements
      +-- Bus availability
      +-- Device behavior
</code></pre><p>We will study scheduling in much greater detail later.</p><hr><h1>4.37 Physical Layer vs Protocol Layer</h1><p>This distinction is very important for debugging.</p><p>Suppose a USB analyzer shows:</p><pre><code class="language-text">Device Address = 5
Endpoint = 2
DATA1
ACK
</code></pre><p>Those are protocol-level concepts.</p><p>But an oscilloscope might show:</p><pre><code class="language-text">D+
D-
voltage
rise/fall behavior
transitions
signal integrity
</code></pre><p>Those are physical-layer observations.</p><p>Think:</p><pre><code class="language-text">Protocol Analyzer
      |
      v
Packets / Transactions

Oscilloscope
      |
      v
Electrical Signaling
</code></pre><p>Both are useful, but they answer different questions.</p><hr><h1>4.38 When to Use a Protocol Analyzer</h1><p>Use a protocol analyzer when you want to understand:</p><pre><code class="language-text">Which device?
Which endpoint?
Which token?
Which data?
Which handshake?
Which request?
Which descriptor?
</code></pre><p>For example:</p><pre><code class="language-text">SETUP
GET_DESCRIPTOR
DATA
ACK
</code></pre><hr><h1>4.39 When to Use an Oscilloscope</h1><p>Use an oscilloscope when you need to investigate physical problems such as:</p><pre><code class="language-text">Signal integrity
Timing
Rise/fall behavior
Noise
Reflections
Distortion
Incorrect termination
Electrical compliance
</code></pre><p>A protocol analyzer may tell you:</p><pre><code class="language-text">CRC error
</code></pre><p>An oscilloscope may help determine why the physical signal produced that error.</p><hr><h1>4.40 Debugging Example</h1><p>Suppose a device repeatedly experiences communication errors.</p><p>Protocol trace:</p><pre><code class="language-text">Host → Device
Token

Device → Host
DATA packet

Host → Device
No valid response
</code></pre><p>You might suspect:</p><pre><code class="language-text">Protocol problem
Firmware problem
Physical-layer problem
</code></pre><p>A protocol analyzer can tell you what the USB stack believes happened.</p><p>An oscilloscope can reveal whether the physical signal itself is malformed.</p><p>This is why USB debugging often requires multiple levels of observation.</p><hr><h1>4.41 Physical-to-Protocol Debugging Flow</h1><p>A useful debugging hierarchy is:</p><pre><code class="language-text">Application
    |
    v
USB Driver
    |
    v
USB Protocol
    |
    v
Packet
    |
    v
Encoding
    |
    v
Electrical Signal
</code></pre><p>When debugging, ask:</p><blockquote><p>At which layer does the failure first appear?</p></blockquote><p>This question will save a huge amount of time.</p><hr><h1>4.42 Interview Questions &amp; Answers</h1><h2>🟢 Basic Questions</h2><h3>Q1. What are the three USB 2.0 speeds?</h3><p><strong>Answer:</strong></p><pre><code class="language-text">Low-Speed   = 1.5 Mb/s
Full-Speed  = 12 Mb/s
High-Speed  = 480 Mb/s
</code></pre><p>These are signaling rates.</p><hr><h3>Q2. What are D+ and D−?</h3><p><strong>Answer:</strong></p><p>They are the two USB data signal lines used for differential communication.</p><hr><h3>Q3. Does USB 2.0 have a separate clock wire?</h3><p><strong>Answer:</strong></p><p>No.</p><p>The receiver derives timing from the USB signal transitions.</p><hr><h3>Q4. What is differential signaling?</h3><p><strong>Answer:</strong></p><p>It is a signaling method where the receiver determines the signal based on the relationship between two complementary signal lines.</p><p>USB uses D+ and D− as a differential pair.</p><hr><h3>Q5. What is NRZI?</h3><p><strong>Answer:</strong></p><p>NRZI stands for Non-Return-to-Zero Inverted.</p><p>USB uses NRZI encoding as part of its bit-level transmission scheme.</p><p>A simplified USB rule is:</p><pre><code class="language-text">0 → transition
1 → no transition
</code></pre><hr><h3>Q6. What is bit stuffing?</h3><p><strong>Answer:</strong></p><p>Bit stuffing inserts a bit into the transmitted stream after a defined run of consecutive <code inline="">1</code> bits.</p><p>Its purpose is to ensure sufficient transitions for receiver clock synchronization.</p><hr><h3>Q7. What is SE0?</h3><p><strong>Answer:</strong></p><p>SE0 means Single-Ended Zero.</p><p>It represents a bus condition in which both D+ and D− are in the low state.</p><p>It has special protocol significance, including during bus reset.</p><hr><h3>Q8. What is USB reset electrically?</h3><p><strong>Answer:</strong></p><p>USB reset is represented by a defined extended reset signaling condition on the bus, associated with SE0.</p><hr><h2>🟡 Intermediate Questions</h2><h3>Q9. Why does USB use bit stuffing?</h3><p><strong>Answer:</strong></p><p>Because the receiver needs signal transitions to maintain timing synchronization.</p><p>A long run of identical data bits could otherwise result in insufficient transitions.</p><p>Bit stuffing introduces additional transitions into the encoded signal.</p><hr><h3>Q10. What is the purpose of the SYNC field?</h3><p><strong>Answer:</strong></p><p>The SYNC field helps the receiver synchronize to the incoming packet, including establishing bit timing before the packet's main fields are decoded.</p><hr><h3>Q11. Does 480 Mb/s mean USB can always transfer 60 MB/s of application data?</h3><p><strong>Answer:</strong></p><p>No.</p><p>60 MB/s is only the mathematical conversion of the raw signaling rate.</p><p>Actual application throughput is lower because of protocol overhead, scheduling, bus sharing, device limitations, and other factors.</p><hr><h3>Q12. How does the host initially detect a USB device?</h3><p><strong>Answer:</strong></p><p>The host observes the electrical state created by the device's attachment/termination circuitry, including the pull-up arrangement that indicates the device's initial signaling speed.</p><hr><h3>Q13. How does the host initially distinguish Low-Speed from Full-Speed?</h3><p><strong>Answer:</strong></p><p>The device's pull-up is associated with one of the two data lines.</p><p>Conceptually:</p><pre><code class="language-text">D+ pull-up → Full-Speed
D- pull-up → Low-Speed
</code></pre><hr><h3>Q14. How does a High-Speed device initially attach?</h3><p><strong>Answer:</strong></p><p>A High-Speed-capable device initially presents itself using Full-Speed signaling behavior.</p><p>High-Speed operation is then established through the High-Speed negotiation process.</p><hr><h3>Q15. What is a USB chirp?</h3><p><strong>Answer:</strong></p><p>A chirp is part of the electrical signaling sequence used during USB 2.0 High-Speed negotiation.</p><p>It allows the host/device environment to establish whether High-Speed operation can be entered.</p><hr><h2>🔴 Advanced Questions</h2><h3>Q16. Why doesn't USB simply start at 480 Mb/s when a High-Speed device is connected?</h3><p><strong>Answer:</strong></p><p>Because the initial attachment and detection mechanism uses the lower-speed signaling environment.</p><p>High-Speed capability is subsequently established through a defined negotiation sequence.</p><p>This provides compatibility with hosts and hubs that do not support High-Speed operation.</p><hr><h3>Q17. Why is differential signaling useful in USB?</h3><p><strong>Answer:</strong></p><p>Because the receiver can use the difference between D+ and D−, which provides improved immunity to common-mode noise compared with relying on a single-ended signal.</p><hr><h3>Q18. Why is signal integrity more challenging at High-Speed?</h3><p><strong>Answer:</strong></p><p>The signaling rate is much higher.</p><p>At:</p><pre><code class="language-text">12 Mb/s
</code></pre><p>the nominal bit time is about:</p><pre><code class="language-text">83.3 ns
</code></pre><p>while at:</p><pre><code class="language-text">480 Mb/s
</code></pre><p>it is about:</p><pre><code class="language-text">2.08 ns
</code></pre><p>As timing becomes tighter, effects such as impedance discontinuities, reflections, noise, and waveform distortion become increasingly important.</p><hr><h3>Q19. Why does USB need an encoding scheme?</h3><p><strong>Answer:</strong></p><p>The USB physical layer needs to transmit data in a form that allows reliable receiver timing and decoding over the differential bus.</p><p>NRZI and bit stuffing help produce a signal with sufficient transitions for clock recovery.</p><hr><h3>Q20. What is the relationship between bit stuffing and NRZI?</h3><p><strong>Answer:</strong></p><p>They work together.</p><p>Conceptually:</p><pre><code class="language-text">Data
 |
 v
Bit Stuffing
 |
 v
NRZI Encoding
 |
 v
D+ / D-
</code></pre><p>The receiver reverses this process:</p><pre><code class="language-text">D+ / D-
 |
 v
NRZI Decoding
 |
 v
Bit Unstuffing
 |
 v
Data
</code></pre><hr><h1>4.43 Scenario-Based Interview Questions</h1><h2>Scenario 1 — "USB Is 480 Mb/s, So Why Is My Transfer Slower?"</h2><h3>Question</h3><p>A developer says:</p><blockquote><p>"The USB port is High-Speed, so I should always get 480 Mb/s of application data."</p></blockquote><p>What is wrong with this reasoning?</p><h3>Answer</h3><p>480 Mb/s is the raw signaling rate, not guaranteed application throughput.</p><p>Actual throughput is affected by:</p><pre><code class="language-text">Packet overhead
Scheduling
Transfer type
Bus utilization
Host controller behavior
Device implementation
Application protocol
</code></pre><p>Therefore:</p><pre><code class="language-text">Signaling Rate ≠ Application Throughput
</code></pre><hr><h1>4.44 Scenario 2 — Device Not Detected</h1><h3>Question</h3><p>A USB device is connected, but the host does not detect it.</p><p>What physical-layer areas would you investigate first?</p><h3>Answer</h3><p>A useful investigation includes:</p><pre><code class="language-text">VBUS
D+
D-
Device pull-up/termination
Cable
Connector
Signal integrity
Host port electrical behavior
</code></pre><p>Before debugging enumeration requests, verify that the electrical attachment is actually being detected.</p><hr><h1>4.45 Scenario 3 — Repeated CRC Errors</h1><h3>Question</h3><p>A protocol analyzer reports repeated CRC errors.</p><p>What broad categories of problems should you consider?</p><h3>Answer</h3><p>Possible categories include:</p><pre><code class="language-text">Physical signal integrity
Timing problems
Noise
Cable problems
Connector problems
Device hardware problems
Host hardware problems
</code></pre><p>A protocol analyzer can identify the protocol symptom, while an oscilloscope can help investigate the underlying electrical behavior.</p><hr><h1>4.46 Scenario 4 — High-Speed Device Falls Back</h1><h3>Question</h3><p>A device supports High-Speed but operates at Full-Speed.</p><p>What should you investigate?</p><h3>Answer</h3><p>One area to investigate is High-Speed negotiation.</p><p>Conceptually:</p><pre><code class="language-text">Attach
   ↓
Full-Speed initial state
   ↓
Reset
   ↓
High-Speed negotiation
   ↓
High-Speed?
</code></pre><p>If negotiation fails, the device may remain operating at Full-Speed.</p><p>Potential causes include:</p><ul><li><p>host/hub capability</p></li><li><p>device capability</p></li><li><p>signaling problems</p></li><li><p>hardware implementation problems</p></li><li><p>cable/interconnect issues</p></li><li><p>protocol/firmware behavior</p></li></ul><hr><h1>4.47 Scenario 5 — Long Run of Bits</h1><h3>Question</h3><p>An interviewer asks:</p><blockquote><p>"What happens if USB sends a long sequence of <code inline="">1</code> bits?"</p></blockquote><p>What should you answer?</p><h3>Answer</h3><p>A long sequence of <code inline="">1</code> bits can result in too few signal transitions under NRZI encoding.</p><p>USB therefore uses bit stuffing to force additional transitions and maintain receiver synchronization.</p><hr><h1>4.48 Scenario 6 — Protocol Analyzer vs Oscilloscope</h1><h3>Question</h3><p>A USB analyzer reports that a packet is malformed.</p><p>Should you immediately debug the USB driver?</p><h3>Answer</h3><p>No.</p><p>First determine where the failure occurs.</p><p>The issue could exist at:</p><pre><code class="language-text">Driver
Protocol
Packet formation
Encoding
Electrical signaling
</code></pre><p>A protocol analyzer is useful for protocol-level analysis.</p><p>An oscilloscope is useful for investigating electrical signaling.</p><hr><h1>4.49 Common Interview Traps</h1><h3>Trap 1 — "480 Mb/s means 480 MB/s."</h3><p>❌ Incorrect.</p><p>Bits and bytes are different.</p><pre><code class="language-text">8 bits = 1 byte
</code></pre><hr><h3>Trap 2 — "USB has a clock wire."</h3><p>❌ Incorrect.</p><p>USB derives timing from the encoded signal transitions.</p><hr><h3>Trap 3 — "D+ carries data and D− carries the inverse data."</h3><p>⚠️ Oversimplified.</p><p>USB uses differential signaling and encoding. Treating the lines as simply "data" and "inverted data" is not an adequate physical-layer model.</p><hr><h3>Trap 4 — "A High-Speed device immediately starts at 480 Mb/s."</h3><p>❌ Incorrect.</p><p>High-Speed operation is established through the appropriate negotiation process.</p><hr><h3>Trap 5 — "Bit stuffing is for error correction."</h3><p>❌ Incorrect.</p><p>Bit stuffing primarily supports reliable timing/synchronization by ensuring sufficient transitions.</p><p>It does not provide data-error correction.</p><hr><h3>Trap 6 — "NRZI directly represents each bit as a voltage."</h3><p>❌ Incorrect.</p><p>NRZI represents data through signal transition behavior.</p><hr><h3>Trap 7 — "SE0 means the bus is broken."</h3><p>❌ Incorrect.</p><p>SE0 is a defined USB bus state and has protocol significance, including during reset.</p><hr><h3>Trap 8 — "A protocol analyzer sees everything the oscilloscope sees."</h3><p>❌ Incorrect.</p><p>A protocol analyzer primarily interprets USB protocol activity.</p><p>An oscilloscope observes electrical waveforms.</p><hr><h1>4.50 Chapter Quick Test</h1><p>Try answering these before checking the answers.</p><h3>Question 1</h3><p>What are the three USB 2.0 signaling speeds?</p><h3>Question 2</h3><p>What are D+ and D−?</p><h3>Question 3</h3><p>What does differential signaling mean?</p><h3>Question 4</h3><p>What is NRZI?</p><h3>Question 5</h3><p>Why is bit stuffing required?</p><h3>Question 6</h3><p>What is SE0?</p><h3>Question 7</h3><p>How does the host initially detect a USB device?</p><h3>Question 8</h3><p>How does a High-Speed device initially attach?</p><h3>Question 9</h3><p>What is a High-Speed chirp?</p><h3>Question 10</h3><p>Does 480 Mb/s guarantee 60 MB/s of application throughput?</p><h3>Question 11</h3><p>What is the purpose of the SYNC field?</p><h3>Question 12</h3><p>What is the difference between a protocol analyzer and an oscilloscope?</p><hr><h2>Quick Test Answers</h2><h3>1.</h3><pre><code class="language-text">Low-Speed   = 1.5 Mb/s
Full-Speed  = 12 Mb/s
High-Speed  = 480 Mb/s
</code></pre><h3>2.</h3><p>The differential USB data signal pair.</p><h3>3.</h3><p>The receiver determines the signal based on the relationship between two signal lines.</p><h3>4.</h3><p>Non-Return-to-Zero Inverted encoding.</p><h3>5.</h3><p>To ensure sufficient signal transitions for receiver timing synchronization.</p><h3>6.</h3><p>Single-Ended Zero, where both data lines are in the low state.</p><h3>7.</h3><p>By observing the electrical attachment/termination condition on the bus.</p><h3>8.</h3><p>It initially attaches using Full-Speed signaling behavior.</p><h3>9.</h3><p>A signaling sequence used during High-Speed negotiation.</p><h3>10.</h3><p>No.</p><h3>11.</h3><p>To help the receiver synchronize to the incoming packet and establish timing.</p><h3>12.</h3><p>A protocol analyzer interprets USB packets/transactions; an oscilloscope observes electrical waveforms.</p><hr><h1>4.51 Key Takeaways</h1><p>Remember these core concepts:</p><ol><li><p><strong>USB 2.0 defines Low-Speed, Full-Speed, and High-Speed signaling rates.</strong></p></li><li><p><strong>USB uses D+ and D− as a differential data pair.</strong></p></li><li><p><strong>USB does not have a separate clock wire.</strong></p></li><li><p><strong>The receiver derives timing from signal transitions.</strong></p></li><li><p><strong>NRZI is part of USB's physical-layer encoding.</strong></p></li><li><p><strong>Bit stuffing ensures sufficient transitions for synchronization.</strong></p></li><li><p><strong>SE0 is a defined USB bus state.</strong></p></li><li><p><strong>USB reset is associated with an extended SE0 condition.</strong></p></li><li><p><strong>Device pull-up behavior helps the host detect attachment and initial speed.</strong></p></li><li><p><strong>High-Speed capability is established through a negotiation process rather than being assumed immediately at attachment.</strong></p></li><li><p><strong>480 Mb/s is a signaling rate, not guaranteed application throughput.</strong></p></li><li><p><strong>High-Speed USB has much tighter physical-layer timing and signal-integrity requirements.</strong></p></li><li><p><strong>Protocol analyzers show protocol behavior.</strong></p></li><li><p><strong>Oscilloscopes show electrical behavior.</strong></p></li></ol><hr><h1>🎯 Chapter 4 Final Mental Model</h1><p>At this point, connect the previous chapters with the physical layer:</p><pre><code class="language-text">                    APPLICATION
                         |
                         v
                    USB DRIVER
                         |
                         v
                    USB HOST STACK
                         |
                         v
                       PIPE
                         |
                         v
                     ENDPOINT
                         |
                         v
                    TRANSACTION
                         |
                         v
                       PACKET
                         |
                         v
                  BIT-LEVEL ENCODING
                         |
                    +----+----+
                    |         |
                  NRZI    Bit Stuffing
                    |         |
                    +----+----+
                         |
                         v
                   D+ / D− PAIR
                         |
                         v
                    USB CABLE
                         |
                         v
                  DEVICE RECEIVER
</code></pre><p>The complete mental model is now:</p><pre><code class="language-text">Logical USB
     |
     v
Transfer
     |
     v
Transaction
     |
     v
Packet
     |
     v
Bits
     |
     v
Encoding
     |
     v
Electrical Signaling
     |
     v
D+ / D−
</code></pre><p>And the reverse happens at the receiver:</p><pre><code class="language-text">D+ / D−
   |
   v
Electrical Signal
   |
   v
Bit Recovery
   |
   v
NRZI Decode
   |
   v
Bit Unstuffing
   |
   v
Packet
   |
   v
Transaction
   |
   v
Transfer
</code></pre><p>This is the bridge between <strong>"I understand USB terminology"</strong> and <strong>"I understand what is actually happening on the USB bus."</strong></p><hr><h2>🚀 Next Chapter</h2><h1>Chapter 5 — USB Packet Structure</h1><p>Now we will move one layer deeper and study the actual USB packets that appear on the bus.</p><p>We will cover:</p><ul><li><p>What a USB packet is</p></li><li><p>Packet structure</p></li><li><p>SYNC field</p></li><li><p>PID</p></li><li><p>PID encoding</p></li><li><p>Token packets</p></li><li><p>Data packets</p></li><li><p>Handshake packets</p></li><li><p>Special packets</p></li><li><p>Address field</p></li><li><p>Endpoint field</p></li><li><p>Frame number</p></li><li><p>Data payload</p></li><li><p>CRC5</p></li><li><p>CRC16</p></li><li><p>EOP</p></li><li><p>Packet direction</p></li><li><p>How packets combine into transactions</p></li><li><p>Reading real-looking USB packet sequences</p></li><li><p>Protocol-analyzer interpretation</p></li><li><p>Packet-level interview questions</p></li><li><p>Advanced packet decoding scenarios</p></li></ul><p>By the end of Chapter 5, you should be able to look at a USB trace such as:</p><pre><code class="language-text">SYNC
PID
ADDR
ENDP
CRC5
EOP
</code></pre><p>or:</p><pre><code class="language-text">SYNC
PID
DATA
CRC16
EOP
</code></pre><p>and explain what each field means and how it participates in a complete USB transaction.</p></body></html><!--EndFragment-->
</body>
</html>