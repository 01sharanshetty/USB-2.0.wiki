<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Chapter 5 — USB Packet Structure</h1><blockquote><p><strong>Goal:</strong> Understand exactly how USB information is organized into packets, how packets identify their purpose, how the host and device interpret them, and how token, data, handshake, and special packets combine to form USB transactions.</p></blockquote><hr><h2>📚 Chapter Objectives</h2><p>By the end of this chapter, you should be able to:</p><ul><li><p>Explain what a USB packet is</p></li><li><p>Understand USB bit and byte ordering</p></li><li><p>Explain the SYNC field</p></li><li><p>Understand the Packet Identifier (PID)</p></li><li><p>Decode the PID check bits</p></li><li><p>Identify token packets</p></li><li><p>Identify data packets</p></li><li><p>Identify handshake packets</p></li><li><p>Understand special packets</p></li><li><p>Decode device address and endpoint fields</p></li><li><p>Understand CRC5 and CRC16</p></li><li><p>Understand Start-of-Frame (SOF) packets</p></li><li><p>Distinguish packets from transactions</p></li><li><p>Build complete transaction examples from individual packets</p></li><li><p>Read packet-level USB analyzer traces</p></li><li><p>Understand packet corruption detection</p></li><li><p>Answer packet-structure interview questions</p></li><li><p>Avoid common USB packet-analysis mistakes</p></li></ul><hr><h1>5.1 Where Packets Fit in the USB Model</h1><p>In previous chapters, we built the following hierarchy:</p><pre><code class="language-text">Application
     |
     v
USB Driver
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
Electrical Signaling
</code></pre><p>This chapter focuses on the <strong>Packet</strong> level.</p><p>A USB packet is the fundamental formatted unit transmitted over the USB bus.</p><p>Transactions are built from packets.</p><p>For example, a simplified transaction can look like:</p><pre><code class="language-text">+---------+---------+-----------+
|  Token  |  Data   | Handshake |
+---------+---------+-----------+
</code></pre><p>Not every transaction contains all three packet types, but this is the basic model for many USB transactions.</p><hr><h1>5.2 What Does a USB Packet Actually Contain?</h1><p>A packet contains several fields.</p><p>At a conceptual level:</p><pre><code class="language-text">+-------+------+----------------+------+
| SYNC  | PID  | Packet Fields  | EOP  |
+-------+------+----------------+------+
</code></pre><p>The exact fields after the PID depend on the packet type.</p><p>For example:</p><h3>Token packet</h3><pre><code class="language-text">+------+----------------------+-------+
| PID  | Address + Endpoint   | CRC5  |
+------+----------------------+-------+
</code></pre><h3>Data packet</h3><pre><code class="language-text">+------+----------------+--------+
| PID  | Data           | CRC16  |
+------+----------------+--------+
</code></pre><h3>Handshake packet</h3><pre><code class="language-text">+------+
| PID  |
+------+
</code></pre><p>The USB 2.0 specification defines these packet formats in its Protocol Layer chapter.</p><hr><h1>5.3 USB Packet vs USB Transaction</h1><p>This distinction is extremely important.</p><h2>Packet</h2><p>A packet is one formatted unit transmitted on the USB bus.</p><p>Examples:</p><pre><code class="language-text">OUT
IN
SETUP
DATA0
DATA1
ACK
NAK
STALL
SOF
</code></pre><h2>Transaction</h2><p>A transaction is a sequence of packets that performs a particular bus operation.</p><p>For example:</p><pre><code class="language-text">OUT Token
    +
DATA Packet
    +
ACK
</code></pre><p>Together these packets form an OUT transaction.</p><p>Therefore:</p><pre><code class="language-text">Transaction
    |
    +-- Packet
    +-- Packet
    +-- Packet
</code></pre><p>Do not say:</p><blockquote><p>"An ACK is a transaction."</p></blockquote><p>ACK is a <strong>handshake packet</strong>.</p><hr><h1>5.4 USB Packet Categories</h1><p>The USB specification groups PIDs into four major packet categories:</p><pre><code class="language-text">+----------------+
| USB Packet     |
+----------------+
        |
        +-- Token
        |
        +-- Data
        |
        +-- Handshake
        |
        +-- Special
</code></pre><p>These categories determine the format and purpose of the packet.</p><hr><h1>5.5 USB Bit Ordering</h1><p>USB has a very important bit-ordering rule:</p><blockquote><p><strong>Bits are transmitted least-significant bit first.</strong></p></blockquote><p>Suppose a field contains:</p><pre><code class="language-text">10110010
</code></pre><p>When transmitted on the bus, the least-significant bit goes first.</p><p>Conceptually:</p><pre><code class="language-text">Logical representation:

bit7 bit6 bit5 bit4 bit3 bit2 bit1 bit0
  1    0    1    1    0    0    1    0

Transmission order:

bit0 → bit1 → bit2 → bit3 → bit4 → bit5 → bit6 → bit7
</code></pre><p>The USB 2.0 specification explicitly defines this LSb-first transmission ordering.</p><hr><h1>5.6 Byte Ordering vs Bit Ordering</h1><p>Do not confuse:</p><pre><code class="language-text">Bit ordering
</code></pre><p>with:</p><pre><code class="language-text">Multi-byte field ordering
</code></pre><p>USB transmits individual bits LSb first.</p><p>For multi-byte fields used by USB descriptors, requests, and responses, the specification uses little-endian ordering.</p><p>So there are two concepts:</p><pre><code class="language-text">Within a byte:
    LSb first

Across multi-byte fields:
    Little-endian
</code></pre><p>This distinction becomes important when decoding USB descriptors and control requests later.</p><hr><h1>5.7 SYNC Field</h1><p>Every USB packet begins with a:</p><blockquote><p><strong>SYNC field</strong></p></blockquote><p>The specification describes SYNC as a coded sequence designed to generate a high edge-transition density.</p><p>Its purpose is to help the receiver:</p><pre><code class="language-text">Align incoming data
       |
       v
with local clock/timing
</code></pre><p>Conceptually:</p><pre><code class="language-text">+--------+------+----------------+
|  SYNC  | PID  | Packet Content |
+--------+------+----------------+
</code></pre><p>The SYNC field is therefore a synchronization mechanism, not application data.</p><hr><h1>5.8 SYNC Length</h1><p>For an initial transmitter, the specification defines:</p><pre><code class="language-text">Full-Speed / Low-Speed → 8 bits
High-Speed             → 32 bits
</code></pre><p>Received SYNC fields can be shorter depending on the applicable physical-layer conditions.</p><p>The final portion of SYNC serves as a marker for identifying the end of SYNC and therefore the beginning of the PID.</p><hr><h1>5.9 SYNC Is Not Normally Shown in Packet Diagrams</h1><p>When USB packet diagrams are shown at the protocol level, SYNC is often omitted for readability.</p><p>For example:</p><pre><code class="language-text">PID | ADDR | ENDP | CRC5
</code></pre><p>does not mean SYNC does not exist.</p><p>It means the diagram is focusing on the packet fields following SYNC.</p><p>Similarly:</p><pre><code class="language-text">PID | DATA | CRC16
</code></pre><p>still has SYNC physically preceding the PID.</p><hr><h1>5.10 Start-of-Packet</h1><p>The USB specification treats the Start-of-Packet delimiter as part of the SYNC field.</p><p>Conceptually:</p><pre><code class="language-text">SYNC
 |
 +-- synchronization
 |
 +-- start-of-packet indication
</code></pre><p>So when examining physical bus waveforms, SYNC and packet-start behavior are closely related.</p><hr><h1>5.11 Packet Identifier — PID</h1><p>Immediately following SYNC is the:</p><blockquote><p><strong>Packet Identifier — PID</strong></p></blockquote><p>The PID tells the receiver what kind of packet follows.</p><p>Conceptually:</p><pre><code class="language-text">+------+--------------------+
| PID  | Rest of Packet     |
+------+--------------------+
   |
   +---- What packet is this?
</code></pre><p>The receiver uses the PID to determine:</p><ul><li><p>packet category</p></li><li><p>packet format</p></li><li><p>expected fields</p></li><li><p>appropriate error checking</p></li><li><p>how the packet should be processed</p></li></ul><p>The specification states that every USB packet has a PID immediately following SYNC.</p><hr><h1>5.12 PID Structure</h1><p>A PID is 8 bits total.</p><p>It contains:</p><pre><code class="language-text">4-bit packet type
+
4-bit check field
</code></pre><p>Conceptually:</p><pre><code class="language-text">+----------------+----------------+
| Packet Type    | PID Check      |
|    4 bits      |    4 bits      |
+----------------+----------------+
</code></pre><p>The check field is the one's complement of the packet type field.</p><p>Therefore:</p><pre><code class="language-text">PID[7:4] = complement of PID[3:0]
</code></pre><p>Conceptually:</p><pre><code class="language-text">PID Type = 1010

PID Check = 0101
</code></pre><p>The exact bit ordering seen in a trace depends on the representation being used, because USB transmits bits LSb first.</p><hr><h1>5.13 Why Does PID Have a Check Field?</h1><p>The PID identifies how the rest of the packet should be interpreted.</p><p>If the PID itself is corrupted, the receiver could interpret the remainder of the packet incorrectly.</p><p>For example:</p><pre><code class="language-text">Actual:

OUT
ADDR
ENDP
CRC5
</code></pre><p>could become:</p><pre><code class="language-text">Corrupted PID → DATA interpretation
</code></pre><p>That would cause the receiver to interpret the remaining bits incorrectly.</p><p>The PID check field therefore provides a simple mechanism for detecting PID corruption.</p><hr><h1>5.14 PID Validation</h1><p>The receiver checks whether the PID's check bits are the complement of the PID type bits.</p><p>If they are not:</p><pre><code class="language-text">PID Error
</code></pre><p>The USB specification says the corrupted PID and remainder of the packet are ignored.</p><p>Similarly, if the PID decodes to a non-defined value, it is treated as corrupted.</p><hr><h1>5.15 PID Categories</h1><p>The USB 2.0 specification defines four PID coding groups:</p><pre><code class="language-text">Token
Data
Handshake
Special
</code></pre><p>The first two PID bits identify the PID group.</p><p>A useful conceptual table is:</p>
Category | Purpose
-- | --
Token | Identifies transaction type, direction, address, endpoint, or frame
Data | Carries payload data
Handshake | Reports transaction status
Special | Special protocol functions

<p>The exact use of DATA2, MDATA, NYET, PRE, ERR, SPLIT, and PING will be covered later.</p><hr><h1>5.37 PID Encoding</h1><p>The PID type occupies four bits.</p><p>The other four bits are its complement.</p><p>Conceptually:</p><pre><code class="language-text">PID Type:
P3 P2 P1 P0

PID Check:
~P3 ~P2 ~P1 ~P0
</code></pre><p>Therefore:</p><pre><code class="language-text">P3 XOR Check3 = 1
P2 XOR Check2 = 1
P1 XOR Check1 = 1
P0 XOR Check0 = 1
</code></pre><p>This gives a simple consistency check.</p><hr><h1>5.38 Why PID Has Redundancy</h1><p>Suppose the PID type says:</p><pre><code class="language-text">DATA1
</code></pre><p>but one of the check bits is corrupted.</p><p>The receiver can detect:</p><pre><code class="language-text">PID type
     ≠
complement check
</code></pre><p>and reject the packet.</p><p>This prevents the receiver from attempting to parse the rest of the packet using an incorrect packet format.</p><hr><h1>5.39 Packet Error Detection</h1><p>USB uses different mechanisms for different packet fields.</p><p>Conceptually:</p><pre><code class="language-text">PID
 |
 +-- PID complement check

Token fields
 |
 +-- CRC5

Data payload
 |
 +-- CRC16
</code></pre><p>This gives multiple layers of packet integrity checking.</p><hr><h1>5.40 CRC5 vs CRC16</h1><p>Remember:</p><pre><code class="language-text">CRC5
</code></pre><p>is used with token information such as:</p><pre><code class="language-text">Address
Endpoint
</code></pre><p>while:</p><pre><code class="language-text">CRC16
</code></pre><p>is used for:</p><pre><code class="language-text">Data payload
</code></pre><p>A useful mental model:</p><pre><code class="language-text">Token:
PID + Address + Endpoint + CRC5

Data:
PID + Data + CRC16
</code></pre><hr><h1>5.41 CRC Is Error Detection, Not Correction</h1><p>A CRC does not tell the receiver:</p><blockquote><p>"Here is the corrected data."</p></blockquote><p>Instead, it tells the receiver whether the received protected information is consistent with the expected CRC.</p><p>Conceptually:</p><pre><code class="language-text">Transmit:
Data + CRC

Receive:
Data + CRC
    |
    v
CRC Check
    |
 +--+--+
 |     |
OK    ERROR
</code></pre><p>If an error is detected, USB's protocol-level mechanisms can determine how the transaction should be handled.</p><hr><h1>5.42 Start-of-Frame Packet Structure</h1><p>The SOF packet has the following conceptual structure:</p><pre><code class="language-text">+------+--------------+-------+
| PID  | Frame Number | CRC5  |
+------+--------------+-------+
  8          11          5
 bits       bits       bits
</code></pre><p>The frame number is 11 bits.</p><p>The SOF packet is a token-only transaction.</p><p>It does not cause a receiving function to return a packet.</p><hr><h1>5.43 SOF Timing</h1><p>The USB 2.0 specification defines:</p><pre><code class="language-text">Full-Speed:
SOF every 1 ms

High-Speed:
microframe every 125 µs
</code></pre><p>High-Speed operation therefore provides:</p><pre><code class="language-text">8 microframes
</code></pre><p>within each 1 ms period.</p><p>The SOF frame number behavior is important for synchronization and time-sensitive USB functions.</p><hr><h1>5.44 Low-Speed Preamble</h1><p>Low-Speed operation has an additional packet-related concept:</p><blockquote><p><strong>PRE — Preamble</strong></p></blockquote><p>When downstream traffic is being sent to a Low-Speed device within a Full-/Low-Speed signaling environment, a preamble is used.</p><p>Conceptually:</p><pre><code class="language-text">Full-Speed signaling
      |
      v
PRE PID
      |
      v
Low-Speed packet
</code></pre><p>The preamble is sent at Full-Speed signaling before the Low-Speed traffic.</p><p>Hubs use this information to manage the Low-Speed downstream path.</p><p>This is an advanced topic that we will revisit when studying hubs and split/preamble behavior.</p><hr><h1>5.45 Packet Examples</h1><p>Now let's build actual conceptual packets.</p><h2>Example 1 — OUT Token</h2><pre><code class="language-text">+------+----------+----------+-------+
| OUT  | Address  | Endpoint | CRC5  |
+------+----------+----------+-------+
</code></pre><p>Meaning:</p><blockquote><p>Host is initiating an OUT transaction to a specific device endpoint.</p></blockquote><hr><h2>Example 2 — IN Token</h2><pre><code class="language-text">+------+----------+----------+-------+
| IN   | Address  | Endpoint | CRC5  |
+------+----------+----------+-------+
</code></pre><p>Meaning:</p><blockquote><p>Host is requesting data from a specific device endpoint.</p></blockquote><hr><h2>Example 3 — DATA0</h2><pre><code class="language-text">+--------+----------------+--------+
| DATA0  | Payload        | CRC16  |
+--------+----------------+--------+
</code></pre><hr><h2>Example 4 — ACK</h2><pre><code class="language-text">+------+
| ACK  |
+------+
</code></pre><p>No address.</p><p>No endpoint.</p><p>No data.</p><p>No CRC5.</p><p>No CRC16.</p><p>It is simply a handshake PID packet.</p><hr><h1>5.46 Building an OUT Transaction</h1><p>Suppose the host wants to send data to:</p><pre><code class="language-text">Device Address = 5
Endpoint       = 2 OUT
</code></pre><p>A simplified transaction is:</p><pre><code class="language-text">Host
 |
 | OUT
 | Addr=5
 | EP=2
 |
 | DATA0
 | Payload
 |
Device
 |
 | ACK
 v
Host
</code></pre><p>Packet sequence:</p><pre><code class="language-text">OUT → DATA0 → ACK
</code></pre><p>Three packets form the transaction.</p><hr><h1>5.47 Building an IN Transaction</h1><p>Now suppose the host wants to receive data from:</p><pre><code class="language-text">Device Address = 5
Endpoint       = 3 IN
</code></pre><p>The host first sends the token:</p><pre><code class="language-text">Host
 |
 | IN
 | Addr=5
 | EP=3
 v
Device
</code></pre><p>The device may respond:</p><pre><code class="language-text">DATA1
</code></pre><p>and the host can respond with:</p><pre><code class="language-text">ACK
</code></pre><p>Conceptually:</p><pre><code class="language-text">IN → DATA1 → ACK
</code></pre><p>This is the basic pattern for a successful IN transaction.</p><hr><h1>5.48 What if the Device Has No Data?</h1><p>Suppose the host sends:</p><pre><code class="language-text">IN
</code></pre><p>but the device has no data available.</p><p>The device may respond:</p><pre><code class="language-text">NAK
</code></pre><p>Conceptually:</p><pre><code class="language-text">Host
 |
 | IN
 v
Device
 |
 | NAK
 v
Host
</code></pre><p>This is not necessarily an error.</p><p>NAK can simply mean:</p><blockquote><p>"I cannot provide data right now."</p></blockquote><hr><h1>5.49 What if the Endpoint Is Halted?</h1><p>The device may respond:</p><pre><code class="language-text">STALL
</code></pre><p>Conceptually:</p><pre><code class="language-text">Host
 |
 | Request
 v
Device
 |
 | STALL
 v
Host
</code></pre><p>STALL represents a different condition from NAK.</p><p>This distinction becomes very important in USB debugging.</p><hr><h1>5.50 Packet Direction</h1><p>A useful rule:</p><h3>Token packets</h3><p>Usually sent by:</p><pre><code class="language-text">Host → Device
</code></pre><h3>Data packets</h3><p>Direction depends on the transaction:</p><pre><code class="language-text">OUT transaction:
Host → Device

IN transaction:
Device → Host
</code></pre><h3>Handshake packets</h3><p>Sent by the appropriate receiver/status source.</p><p>Therefore, do not assume:</p><blockquote><p>"All USB packets are sent by the host."</p></blockquote><p>That is false.</p><p>The host initiates bus transactions, but devices transmit response data and handshakes.</p><hr><h1>5.51 Host-Controlled Bus</h1><p>The USB specification describes USB as a polled bus in which the Host Controller initiates data transfers.</p><p>This gives us an important distinction:</p><pre><code class="language-text">Host controls:
    When a transaction begins

Device controls:
    What response it provides
    according to protocol rules
</code></pre><p>For example:</p><pre><code class="language-text">HOST
 |
 | IN Token
 v
DEVICE
 |
 | DATA
 v
HOST
</code></pre><p>The device did not simply start transmitting whenever it wanted.</p><p>The host first initiated the transaction.</p><hr><h1>5.52 Packet vs Transaction vs Transfer</h1><p>This is one of the most important concepts in the entire course.</p><h2>Packet</h2><p>Smallest protocol transmission unit.</p><pre><code class="language-text">DATA1
</code></pre><h2>Transaction</h2><p>One bus operation composed of one or more packets.</p><pre><code class="language-text">IN → DATA → ACK
</code></pre><h2>Transfer</h2><p>Higher-level movement of information using one or more transactions.</p><p>For example:</p><pre><code class="language-text">Control Transfer
    |
    +-- Setup Transaction
    +-- Data Transaction(s)
    +-- Status Transaction
</code></pre><p>So:</p><pre><code class="language-text">Transfer
   |
   +-- Transaction
         |
         +-- Packet
</code></pre><hr><h1>5.53 Packet-Level Mental Model</h1><p>Whenever you see a USB trace, think:</p><pre><code class="language-text">What packet is this?
        |
        v
What does its PID mean?
        |
        v
What fields follow the PID?
        |
        v
What CRC protects those fields?
        |
        v
What transaction does this packet belong to?
        |
        v
What larger transfer does that transaction belong to?
</code></pre><p>This is the correct direction of analysis.</p><hr><h1>5.54 Reading a USB Analyzer Trace</h1><p>Suppose you see:</p><pre><code class="language-text">OUT
ADDR=5
EP=2
CRC5=OK

DATA0
LEN=64
CRC16=OK

ACK
</code></pre><p>Interpret it as:</p><pre><code class="language-text">1. Host selected device 5, endpoint 2.
2. Host indicated an OUT transaction.
3. Host sent a DATA0 packet containing 64 bytes.
4. Receiver accepted the data.
5. ACK confirmed successful reception.
</code></pre><p>Therefore:</p><pre><code class="language-text">OUT → DATA0 → ACK
</code></pre><p>is a successful OUT transaction.</p><hr><h1>5.55 Another Trace</h1><p>Suppose you see:</p><pre><code class="language-text">IN
ADDR=5
EP=3

DATA1
LEN=32
CRC16=OK

ACK
</code></pre><p>Interpret it as:</p><pre><code class="language-text">1. Host requested data from device 5, endpoint 3.
2. Device returned DATA1 containing 32 bytes.
3. CRC16 validated the payload.
4. Host acknowledged successful reception.
</code></pre><p>This is a successful IN transaction.</p><hr><h1>5.56 Trace With NAK</h1><p>Suppose you see:</p><pre><code class="language-text">IN
ADDR=5
EP=3

NAK
</code></pre><p>Interpretation:</p><pre><code class="language-text">Host requested data.
Device currently cannot provide it.
</code></pre><p>This is not equivalent to:</p><pre><code class="language-text">CRC error
</code></pre><p>or:</p><pre><code class="language-text">STALL
</code></pre><p>Each condition has different protocol meaning.</p><hr><h1>5.57 Trace With STALL</h1><p>Suppose:</p><pre><code class="language-text">SETUP
DATA0

STALL
</code></pre><p>The endpoint/control pipe is indicating a halted or unsupported condition according to the applicable control-transfer rules.</p><p>The software may then need to take additional action.</p><hr><h1>5.58 Packet Parsing Strategy</h1><p>When reading an unknown USB packet, use this order:</p><pre><code class="language-text">Step 1
  |
  v
Identify SYNC
  |
  v
Step 2
  |
  v
Decode PID
  |
  v
Step 3
  |
  v
Determine packet category
  |
  v
Step 4
  |
  v
Parse fields based on PID
  |
  v
Step 5
  |
  v
Validate CRC/check fields
  |
  v
Step 6
  |
  v
Associate packet with transaction
</code></pre><p>This method works much better than trying to memorize packet diagrams independently.</p><hr><h1>5.59 Why PID Must Be Decoded First</h1><p>Suppose you receive:</p><pre><code class="language-text">PID
followed by
some bits
</code></pre><p>You cannot correctly interpret those following bits until you know what kind of packet you have.</p><p>For example:</p><pre><code class="language-text">OUT
</code></pre><p>means:</p><pre><code class="language-text">Address + Endpoint + CRC5
</code></pre><p>whereas:</p><pre><code class="language-text">DATA0
</code></pre><p>means:</p><pre><code class="language-text">Data + CRC16
</code></pre><p>and:</p><pre><code class="language-text">ACK
</code></pre><p>means:</p><pre><code class="language-text">Nothing else
</code></pre><p>Therefore:</p><blockquote><p><strong>PID determines how the rest of the packet is parsed.</strong></p></blockquote><hr><h1>5.60 Packet Corruption Example</h1><p>Suppose a device receives:</p><pre><code class="language-text">PID
Address
Endpoint
CRC5
</code></pre><p>but the PID check field is invalid.</p><p>The device should not attempt to interpret the remaining bits as though the packet were valid.</p><p>Conceptually:</p><pre><code class="language-text">PID
 |
 +-- Check
      |
      X
   Invalid
      |
      v
Ignore packet
</code></pre><p>This prevents corrupted packet types from causing incorrect interpretation.</p><hr><h1>5.61 CRC Error Example</h1><p>Suppose:</p><pre><code class="language-text">DATA1
Payload = 64 bytes
CRC16 = invalid
</code></pre><p>The receiver detects that the payload failed the CRC check.</p><p>Conceptually:</p><pre><code class="language-text">DATA1
   |
Payload
   |
CRC16
   |
   X
 CRC failure
</code></pre><p>The packet is not treated as valid data.</p><p>USB's higher-level protocol mechanisms then determine the appropriate recovery behavior.</p><hr><h1>5.62 Why USB Has Both PID Checks and CRCs</h1><p>They protect different things.</p><h3>PID check</h3><p>Protects:</p><pre><code class="language-text">Packet type interpretation
</code></pre><h3>CRC5</h3><p>Protects:</p><pre><code class="language-text">Token address/endpoint information
</code></pre><h3>CRC16</h3><p>Protects:</p><pre><code class="language-text">Data payload
</code></pre><p>So:</p><pre><code class="language-text">+-----------------------+
| Packet Integrity      |
+-----------------------+
| PID complement check  |
| CRC5                   |
| CRC16                  |
+-----------------------+
</code></pre><p>This layered protection is part of USB's robustness.</p><hr><h1>5.63 Interview Questions &amp; Answers</h1><h2>🟢 Basic Questions</h2><h3>Q1. What is a USB packet?</h3><p><strong>Answer:</strong></p><p>A USB packet is a formatted unit of information transmitted over the USB bus. It begins with SYNC and PID information and has packet-type-specific fields followed by the end-of-packet signaling.</p><hr><h3>Q2. What are the four major USB packet categories?</h3><p><strong>Answer:</strong></p><pre><code class="language-text">Token
Data
Handshake
Special
</code></pre><hr><h3>Q3. What is PID?</h3><p><strong>Answer:</strong></p><p>PID stands for Packet Identifier. It identifies the packet type and therefore determines how the remainder of the packet should be interpreted.</p><hr><h3>Q4. How large is a USB PID?</h3><p><strong>Answer:</strong></p><p>A PID is 8 bits:</p><pre><code class="language-text">4 bits packet type
+
4 bits check
</code></pre><p>The check field is the one's complement of the packet type.</p><hr><h3>Q5. Why does a PID have check bits?</h3><p><strong>Answer:</strong></p><p>To detect corruption of the packet identifier so that the receiver does not incorrectly interpret the remainder of the packet.</p><hr><h3>Q6. What is the difference between CRC5 and CRC16?</h3><p><strong>Answer:</strong></p><p>CRC5 is used in token packet protection, while CRC16 protects the data field of a data packet.</p><hr><h3>Q7. What are the four main data PIDs?</h3><p><strong>Answer:</strong></p><pre><code class="language-text">DATA0
DATA1
DATA2
MDATA
</code></pre><hr><h3>Q8. What are the common handshake PIDs?</h3><p><strong>Answer:</strong></p><pre><code class="language-text">ACK
NAK
STALL
NYET
</code></pre><hr><h3>Q9. What are the main token PIDs?</h3><p><strong>Answer:</strong></p><pre><code class="language-text">OUT
IN
SOF
SETUP
</code></pre><hr><h3>Q10. What does an ACK mean?</h3><p><strong>Answer:</strong></p><p>It indicates successful acceptance of an error-free packet under the applicable transaction rules.</p><hr><h2>🟡 Intermediate Questions</h2><h3>Q11. What is the structure of a token packet?</h3><p><strong>Answer:</strong></p><p>Conceptually:</p><pre><code class="language-text">PID
+
Device Address
+
Endpoint
+
CRC5
</code></pre><hr><h3>Q12. What is the structure of a data packet?</h3><p><strong>Answer:</strong></p><pre><code class="language-text">PID
+
Data
+
CRC16
</code></pre><hr><h3>Q13. What is the structure of a handshake packet?</h3><p><strong>Answer:</strong></p><p>A handshake packet contains only a PID.</p><pre><code class="language-text">PID
</code></pre><hr><h3>Q14. What is the purpose of SYNC?</h3><p><strong>Answer:</strong></p><p>SYNC provides a coded sequence with high transition density that allows the receiver to align incoming data with its local timing.</p><hr><h3>Q15. Does SYNC contain application data?</h3><p><strong>Answer:</strong></p><p>No.</p><p>SYNC is a synchronization mechanism for the receiver.</p><hr><h3>Q16. Which direction is an OUT transaction?</h3><p><strong>Answer:</strong></p><p>Host to device.</p><pre><code class="language-text">Host → Device
</code></pre><hr><h3>Q17. Which direction is an IN transaction?</h3><p><strong>Answer:</strong></p><p>Device to host.</p><pre><code class="language-text">Device → Host
</code></pre><p>The host still sends the IN token first.</p><hr><h3>Q18. Does the device send the IN token?</h3><p><strong>Answer:</strong></p><p>No.</p><p>The host sends the IN token to request data.</p><p>The device then responds according to the endpoint state.</p><hr><h3>Q19. What does NAK mean?</h3><p><strong>Answer:</strong></p><p>NAK indicates that the endpoint currently cannot accept the requested data or cannot provide the requested data, depending on the transaction direction/context.</p><p>It is a flow-control/status response and is not necessarily a hardware failure.</p><hr><h3>Q20. What does STALL mean?</h3><p><strong>Answer:</strong></p><p>STALL indicates a halted endpoint or an unsupported control-pipe request under the applicable USB protocol rules.</p><hr><h2>🔴 Advanced Questions</h2><h3>Q21. Why must the PID be decoded before parsing the rest of the packet?</h3><p><strong>Answer:</strong></p><p>Because the PID determines the packet format.</p><p>For example:</p><pre><code class="language-text">OUT  → Address + Endpoint + CRC5
DATA → Payload + CRC16
ACK  → No additional fields
</code></pre><p>Without knowing the PID, the receiver cannot correctly interpret the remaining bits.</p><hr><h3>Q22. Why are PID check bits a complement rather than another CRC?</h3><p><strong>Answer:</strong></p><p>The PID only contains four bits of packet-type information, so the USB specification uses a simple complementary check to provide efficient error detection for the PID itself.</p><p>The more extensive CRC mechanisms are applied to token and data fields.</p><hr><h3>Q23. Why does a token use CRC5 instead of CRC16?</h3><p><strong>Answer:</strong></p><p>The token contains a relatively small amount of protected information — primarily address and endpoint information.</p><p>USB defines a CRC5 specifically for this token information.</p><hr><h3>Q24. Why does a data packet use CRC16?</h3><p><strong>Answer:</strong></p><p>Data packets can contain substantially more information than token packets, so USB uses CRC16 to provide stronger error-detection coverage over the data field.</p><hr><h3>Q25. Is CRC calculated over the PID?</h3><p><strong>Answer:</strong></p><p>No.</p><p>The PID has its own four-bit complement check.</p><p>For a data packet, CRC16 is calculated over the data field.</p><hr><h3>Q26. Is an ACK a transaction?</h3><p><strong>Answer:</strong></p><p>No.</p><p>ACK is a handshake packet.</p><p>For example:</p><pre><code class="language-text">OUT Token
DATA0
ACK
</code></pre><p>is a transaction composed of three packets.</p><hr><h3>Q27. Is an IN token the data?</h3><p><strong>Answer:</strong></p><p>No.</p><p>The IN token is a request from the host asking the device to provide data.</p><p>The device's subsequent DATA packet contains the actual payload.</p><hr><h3>Q28. Why does USB transmit bits LSb first?</h3><p><strong>Answer:</strong></p><p>It is part of the USB protocol's defined bit-ordering convention.</p><p>When analyzing raw USB data, the order in which bits are transmitted must therefore be distinguished from how multi-bit values are normally written in documentation.</p><hr><h3>Q29. What is the difference between bit order and byte order?</h3><p><strong>Answer:</strong></p><p>Bit order specifies how individual bits within a field are transmitted.</p><p>USB transmits bits LSb first.</p><p>Byte order concerns how multi-byte values are represented/transmitted, with USB using little-endian ordering for standard multi-byte descriptors, requests, and responses.</p><hr><h3>Q30. What is an SOF packet?</h3><p><strong>Answer:</strong></p><p>An SOF packet is a Start-of-Frame packet generated by the host at the defined frame/microframe timing.</p><p>It contains:</p><pre><code class="language-text">PID
+
11-bit Frame Number
+
CRC5
</code></pre><hr><h1>5.64 Scenario-Based Interview Questions</h1><h2>Scenario 1 — Decode a Packet</h2><h3>Question</h3><p>You see:</p><pre><code class="language-text">PID = OUT
Address = 7
Endpoint = 3
CRC5 = Valid
</code></pre><p>What does this mean?</p><h3>Answer</h3><p>The host is initiating an OUT transaction targeting:</p><pre><code class="language-text">Device Address = 7
Endpoint       = 3
</code></pre><p>The OUT direction means the subsequent data transfer is:</p><pre><code class="language-text">Host → Device
</code></pre><hr><h1>5.65 Scenario 2 — DATA Packet With CRC Error</h1><h3>Question</h3><p>A trace shows:</p><pre><code class="language-text">DATA1
64 bytes
CRC16 ERROR
</code></pre><p>What should you conclude?</p><h3>Answer</h3><p>The data packet was received with an invalid CRC16.</p><p>Therefore the payload cannot be treated as valid data.</p><p>The higher-level USB protocol determines the appropriate recovery behavior.</p><hr><h1>5.66 Scenario 3 — PID Corruption</h1><h3>Question</h3><p>A packet's four PID check bits are not the complement of the four PID type bits.</p><p>What happened?</p><h3>Answer</h3><p>The PID is corrupted.</p><p>The receiver should treat the PID as invalid and ignore the packet rather than attempting to interpret the remainder using an invalid packet type.</p><hr><h1>5.67 Scenario 4 — IN Transaction</h1><h3>Question</h3><p>You see:</p><pre><code class="language-text">IN
DATA1
ACK
</code></pre><p>Who sent each packet?</p><h3>Answer</h3><p>Conceptually:</p><pre><code class="language-text">IN   → Host → Device
DATA1 → Device → Host
ACK   → Host → Device
</code></pre><p>So the host initiates the transaction, the device returns data, and the host acknowledges the successful reception.</p><hr><h1>5.68 Scenario 5 — NAK</h1><h3>Question</h3><p>You see:</p><pre><code class="language-text">IN
NAK
</code></pre><p>Does this mean the USB cable is broken?</p><h3>Answer</h3><p>No.</p><p>NAK is a defined USB handshake indicating that the endpoint cannot currently provide data.</p><p>It is not, by itself, evidence of a physical-layer failure.</p><hr><h1>5.69 Scenario 6 — Packet vs Transaction</h1><h3>Question</h3><p>An engineer says:</p><blockquote><p>"The USB transaction contains one ACK packet."</p></blockquote><p>Is that a complete description?</p><h3>Answer</h3><p>No.</p><p>A transaction is normally composed of the packets needed to perform the bus operation.</p><p>For example:</p><pre><code class="language-text">OUT
DATA0
ACK
</code></pre><p>The ACK is only one packet within the transaction.</p><hr><h1>5.70 Scenario 7 — Why PID Matters</h1><h3>Question</h3><p>A protocol analyzer sees:</p><pre><code class="language-text">PID
then 16 bits
</code></pre><p>Can it immediately assume those 16 bits are CRC16?</p><h3>Answer</h3><p>No.</p><p>It must first decode the PID.</p><p>If the PID identifies a token packet, the following fields have a different interpretation.</p><p>If it identifies a data packet, the fields are interpreted as data followed by CRC16.</p><p>The PID determines the packet format.</p><hr><h1>5.71 Scenario 8 — SOF</h1><h3>Question</h3><p>A Full-Speed analyzer shows an SOF packet approximately every 1 ms.</p><p>Is that expected?</p><h3>Answer</h3><p>Yes.</p><p>Full-Speed USB uses a nominal 1 ms frame period, with SOF marking the frame timing.</p><p>High-Speed USB instead operates with 125 µs microframes.</p><hr><h1>5.72 Scenario 9 — DATA0 vs DATA1</h1><h3>Question</h3><p>You see:</p><pre><code class="language-text">OUT
DATA0
ACK

OUT
DATA1
ACK
</code></pre><p>Why did the DATA PID change?</p><h3>Answer</h3><p>DATA0 and DATA1 are used for data-toggle synchronization.</p><p>The alternating sequence allows the receiver to distinguish a new data packet from a retransmission of a previously accepted packet.</p><p>The detailed synchronization rules will be covered in Chapter 12.</p><hr><h1>5.73 Common Interview Traps</h1><h2>Trap 1 — "PID is just four bits."</h2><p>❌ Incorrect.</p><p>PID is 8 bits total:</p><pre><code class="language-text">4-bit PID type
+
4-bit complement/check
</code></pre><hr><h2>Trap 2 — "CRC protects the PID."</h2><p>❌ Not exactly.</p><p>The PID has its own complement check.</p><p>CRC5 protects token information, while CRC16 protects the data field.</p><hr><h2>Trap 3 — "ACK contains a CRC."</h2><p>❌ Incorrect.</p><p>A handshake packet consists only of a PID.</p><hr><h2>Trap 4 — "IN means the device sends the IN token."</h2><p>❌ Incorrect.</p><p>The host sends the IN token.</p><p>The device responds with data or an appropriate handshake.</p><hr><h2>Trap 5 — "NAK means communication failed."</h2><p>❌ Too broad.</p><p>NAK is a normal USB flow-control/status response indicating that the endpoint cannot currently accept/provide data as applicable.</p><hr><h2>Trap 6 — "SOF carries application data."</h2><p>❌ Incorrect.</p><p>SOF communicates frame timing information.</p><hr><h2>Trap 7 — "CRC corrects corrupted data."</h2><p>❌ Incorrect.</p><p>CRC detects errors.</p><p>It does not itself correct the corrupted data.</p><hr><h2>Trap 8 — "Packet and transaction are interchangeable terms."</h2><p>❌ Incorrect.</p><pre><code class="language-text">Transaction
    |
    +-- Packet
    +-- Packet
    +-- Packet
</code></pre><p>A transaction is composed of one or more packets.</p><hr><h2>Trap 9 — "Every USB packet has a data payload."</h2><p>❌ Incorrect.</p><p>Handshake packets contain only a PID.</p><p>Token packets carry addressing/control information.</p><hr><h2>Trap 10 — "The packet format can be understood without decoding the PID."</h2><p>❌ Incorrect.</p><p>The PID determines how the rest of the packet should be interpreted.</p><hr><h1>5.74 Packet Decoding Cheat Sheet</h1><p>When you see a USB packet:</p><pre><code class="language-text">             PACKET
                |
                v
              SYNC
                |
                v
               PID
                |
       +--------+--------+
       |        |        |
       v        v        v
     TOKEN     DATA   HANDSHAKE
       |        |        |
       v        v        v
   Addr/EP    Data      None
       |        |
       v        v
      CRC5    CRC16
</code></pre><p>For special packets:</p><pre><code class="language-text">PID
 |
 +-- Special interpretation
</code></pre><hr><h1>5.75 Transaction Cheat Sheet</h1><h3>OUT</h3><pre><code class="language-text">OUT Token
   ↓
DATAx
   ↓
ACK
</code></pre><p>Direction:</p><pre><code class="language-text">Host → Device
</code></pre><hr><h3>IN</h3><pre><code class="language-text">IN Token
   ↓
DATAx
   ↓
ACK
</code></pre><p>Direction of payload:</p><pre><code class="language-text">Device → Host
</code></pre><hr><h3>Control SETUP</h3><pre><code class="language-text">SETUP Token
   ↓
DATA0
   ↓
ACK
</code></pre><p>This is the beginning of a control transfer.</p><hr><h3>SOF</h3><pre><code class="language-text">SOF
</code></pre><p>SOF is a token-only transaction.</p><hr><h1>5.76 Packet Parsing Exercise</h1><p>Consider this trace:</p><pre><code class="language-text">OUT
ADDR=12
EP=4
CRC5=OK

DATA0
LEN=32
CRC16=OK

ACK
</code></pre><p>Let's decode it.</p><h3>Step 1 — OUT</h3><p>The host is initiating a host-to-device transaction.</p><h3>Step 2 — Address</h3><p>The target device is:</p><pre><code class="language-text">Address = 12
</code></pre><h3>Step 3 — Endpoint</h3><p>The target endpoint is:</p><pre><code class="language-text">EP4
</code></pre><h3>Step 4 — DATA0</h3><p>The host sends a DATA0 packet containing:</p><pre><code class="language-text">32 bytes
</code></pre><h3>Step 5 — CRC16</h3><p>The data integrity check passes.</p><h3>Step 6 — ACK</h3><p>The receiver accepts the data.</p><p>Therefore:</p><pre><code class="language-text">Successful OUT Transaction
</code></pre><hr><h1>5.77 Another Parsing Exercise</h1><p>Consider:</p><pre><code class="language-text">IN
ADDR=12
EP=3
CRC5=OK

DATA1
LEN=64
CRC16=OK

ACK
</code></pre><p>Interpretation:</p><pre><code class="language-text">Host
 |
 | IN request
 v
Device 12, EP3
 |
 | DATA1, 64 bytes
 v
Host
 |
 | ACK
 v
</code></pre><p>Therefore:</p><pre><code class="language-text">Successful IN Transaction
</code></pre><hr><h1>5.78 The Complete Packet Mental Model</h1><p>At this point, your mental model should be:</p><pre><code class="language-text">USB PACKET
│
├── SYNC
│     └── Receiver synchronization
│
├── PID
│     ├── Packet type
│     └── PID check
│
├── Packet-specific fields
│     ├── Address
│     ├── Endpoint
│     ├── Frame number
│     └── Data
│
├── CRC
│     ├── CRC5
│     └── CRC16
│
└── EOP
      └── End of packet
</code></pre><p>The exact packet-specific fields depend on the PID.</p><hr><h1>5.79 From Bits to Transactions</h1><p>Let's connect Chapters 4 and 5.</p><h3>Physical Layer</h3><pre><code class="language-text">D+
D-
</code></pre><p>↓</p><h3>Encoding</h3><pre><code class="language-text">NRZI
Bit Stuffing
</code></pre><p>↓</p><h3>Packet</h3><pre><code class="language-text">SYNC
PID
Fields
CRC
EOP
</code></pre><p>↓</p><h3>Transaction</h3><pre><code class="language-text">Token
+
Data
+
Handshake
</code></pre><p>↓</p><h3>Transfer</h3><pre><code class="language-text">Control
Bulk
Interrupt
Isochronous
</code></pre><p>This is the layered USB model you should keep in your head.</p><hr><h1>5.80 Key Takeaways</h1><p>Remember these points:</p><ol><li><p><strong>A USB packet is a formatted unit transmitted on the bus.</strong></p></li><li><p><strong>A transaction is built from one or more packets.</strong></p></li><li><p><strong>A transfer consists of one or more transactions.</strong></p></li><li><p><strong>Every USB packet begins with SYNC followed by PID.</strong></p></li><li><p><strong>PID identifies the packet type.</strong></p></li><li><p><strong>PID contains a four-bit type field and four-bit complementary check field.</strong></p></li><li><p><strong>USB transmits bits LSb first.</strong></p></li><li><p><strong>Token packets contain addressing information and CRC5.</strong></p></li><li><p><strong>Data packets contain payload data and CRC16.</strong></p></li><li><p><strong>Handshake packets contain only a PID.</strong></p></li><li><p><strong>The major packet categories are Token, Data, Handshake, and Special.</strong></p></li><li><p><strong>OUT means host-to-device.</strong></p></li><li><p><strong>IN means device-to-host, but the host sends the IN token first.</strong></p></li><li><p><strong>DATA0 and DATA1 support data-toggle synchronization.</strong></p></li><li><p><strong>SOF packets provide frame/microframe timing information.</strong></p></li><li><p><strong>CRC detects transmission errors; it does not correct them.</strong></p></li><li><p><strong>PID validation happens before the remainder of the packet is interpreted.</strong></p></li></ol><hr><h1>🎯 Chapter 5 Final Mental Model</h1><p>When you see a USB packet, think:</p><pre><code class="language-text">                 USB PACKET
                      |
                      v
                    SYNC
                      |
                      v
                     PID
                      |
          +-----------+-----------+
          |           |           |
          v           v           v
        TOKEN        DATA      HANDSHAKE
          |           |           |
          v           v           v
      ADDR/EP       DATA         None
          |           |
          v           v
        CRC5        CRC16
          |           |
          +-----+-----+
                |
                v
               EOP
</code></pre><p>Then ask:</p><pre><code class="language-text">What packet is this?
        |
        v
What does the PID mean?
        |
        v
Who transmitted it?
        |
        v
Who should receive it?
        |
        v
What fields follow?
        |
        v
What CRC/check protects them?
        |
        v
Which transaction does it belong to?
        |
        v
Which transfer does that transaction belong to?
</code></pre><p>That is the packet-analysis mindset you will use throughout the rest of the course.</p><hr><h2>🚀 Next Chapter</h2><h1>Chapter 6 — USB Transactions</h1><p>Now that we understand individual packets, we can combine them into actual USB bus operations.</p><p>We will study:</p><ul><li><p>What exactly is a USB transaction?</p></li><li><p>Token → Data → Handshake</p></li><li><p>OUT transactions</p></li><li><p>IN transactions</p></li><li><p>SETUP transactions</p></li><li><p>Successful transactions</p></li><li><p>NAK transactions</p></li><li><p>STALL transactions</p></li><li><p>Transaction timing</p></li><li><p>Host-controlled bus operation</p></li><li><p>Data direction</p></li><li><p>Bus turnaround</p></li><li><p>ACK generation</p></li><li><p>Transaction retries</p></li><li><p>Transaction-level errors</p></li><li><p>Control transaction structure</p></li><li><p>How transactions form transfers</p></li><li><p>Real protocol-trace examples</p></li><li><p>Advanced transaction interview questions</p></li><li><p>Debugging transaction failures</p></li></ul><p>The key progression will be:</p><pre><code class="language-text">Packet
   ↓
Transaction
   ↓
Transfer
   ↓
USB Communication
</code></pre><p>Chapter 6 is where the packet fields from this chapter start becoming <strong>actual USB operations on the bus</strong>.</p></body></html><!--EndFragment-->
</body>
</html>