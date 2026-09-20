# USB 2.0 — Course Agenda

> **A structured, protocol-level deep dive into USB 2.0 — from electrical signaling and packets to enumeration, transfers, high-speed operation, debugging, and interview preparation.**

---

## 📚 Course Overview

This course is designed to build a **deep understanding of the USB 2.0 protocol**, starting from the fundamentals and progressively moving toward protocol analysis, debugging, and advanced interview-level concepts.

The learning path follows the USB communication hierarchy:

```text
Application
    ↓
Transfer
    ↓
Transaction
    ↓
Packet
    ↓
Bits
    ↓
Electrical Signaling
```

Each chapter will combine:

* 📖 Protocol concepts
* 🧠 Mental models
* 📐 Architecture diagrams
* 🔍 Packet and transaction analysis
* 🚌 Bus-level examples
* 🛠️ Debugging techniques
* 💡 Common misconceptions
* 🎯 Interview questions
* ✅ Interview answers
* 📝 Knowledge checks
* 🔬 Practical exercises

---

# 🗺️ Learning Roadmap

```text
┌───────────────────────────────────────────────┐
│              USB 2.0 FUNDAMENTALS             │
│                                               │
│  Architecture → Endpoints → Transfers         │
└───────────────────────┬───────────────────────┘
                        ↓
┌───────────────────────────────────────────────┐
│              USB PROTOCOL LAYER               │
│                                               │
│  Signaling → Packets → Transactions           │
│  Frames → Timing → Transfer Types             │
└───────────────────────┬───────────────────────┘
                        ↓
┌───────────────────────────────────────────────┐
│             DEVICE COMMUNICATION              │
│                                               │
│  Enumeration → Descriptors → Requests         │
│  Data Toggle → Error Handling                 │
└───────────────────────┬───────────────────────┘
                        ↓
┌───────────────────────────────────────────────┐
│              USB 2.0 ADVANCED                 │
│                                               │
│  High-Speed → Split Transactions → Hubs       │
│  Scheduling → Bandwidth → Isochronous         │
└───────────────────────┬───────────────────────┘
                        ↓
┌───────────────────────────────────────────────┐
│          PROTOCOL ANALYSIS & DEBUGGING        │
│                                               │
│  USB Traces → Failures → Root Cause           │
│  Debugging → Interview Preparation            │
└───────────────────────────────────────────────┘
```

---

# 📑 Course Chapters

## Part I — USB Fundamentals

### Chapter 1 — USB Mental Model & Protocol Fundamentals

**Topics**

* What is USB?
* USB architecture overview
* Host-centric architecture
* USB host
* USB device
* USB function
* USB hub
* Endpoint
* Pipe
* Transfer
* Transaction
* Packet
* USB 2.0 speeds
* IN vs OUT
* USB transfer types
* Introduction to enumeration

**Interview Focus**

* Host-controlled architecture
* Endpoint vs pipe
* Transfer vs transaction vs packet
* IN vs OUT
* USB speed definitions
* USB transfer types
* Why USB is host-centric

---

### Chapter 2 — USB Architecture

**Topics**

* USB system architecture
* Host and device relationship
* USB bus
* Hub topology
* Device hierarchy
* Functions
* Interfaces
* Endpoints
* Pipes
* Logical vs physical architecture
* Host software view vs device view

**Interview Focus**

* Device vs function
* Interface vs endpoint
* Endpoint vs pipe
* Hub architecture
* USB topology

---

### Chapter 3 — USB Endpoints, Pipes & Communication Model

**Topics**

* Endpoint addressing
* Endpoint numbers
* Endpoint direction
* Endpoint 0
* Control endpoints
* Data endpoints
* Endpoint characteristics
* Pipes
* Default control pipe
* Host-to-endpoint communication

**Interview Focus**

* Why Endpoint 0 is special
* Endpoint direction
* Endpoint address
* Endpoint vs pipe
* Number of endpoints
* Control pipe

---

# Part II — USB Physical & Protocol Fundamentals

### Chapter 4 — USB Speeds, Timing & Electrical Signaling

**Topics**

* Low-Speed
* Full-Speed
* High-Speed
* D+ and D−
* Differential signaling
* USB line states
* J and K states
* SE0
* EOP
* NRZI encoding
* Bit stuffing
* SYNC
* Timing concepts

**Interview Focus**

* USB 2.0 speeds
* Why differential signaling is used
* NRZI
* Bit stuffing
* SE0
* J/K states
* EOP

---

### Chapter 5 — USB Packet Structure

**Topics**

* USB packet concept
* Packet fields
* SYNC
* PID
* Token packets
* Data packets
* Handshake packets
* Special packets
* Address fields
* Endpoint fields
* Frame number
* CRC
* EOP

**Interview Focus**

* Packet types
* PID structure
* Token vs data vs handshake
* CRC5 vs CRC16
* Packet identification
* Packet decoding

---

### Chapter 6 — USB Transactions

**Topics**

* What is a transaction?
* Token packet
* Data packet
* Handshake packet
* OUT transaction
* IN transaction
* SETUP transaction
* Transaction flow
* Transaction sequencing

**Examples**

```text
OUT Transaction

OUT → DATA → ACK
```

```text
IN Transaction

IN → DATA → ACK
```

```text
SETUP Transaction

SETUP → DATA → ACK
```

**Interview Focus**

* Transaction vs packet
* Transaction types
* Token/data/handshake relationship
* IN transaction flow
* OUT transaction flow
* SETUP transaction flow

---

### Chapter 7 — USB Transfer Types

**Topics**

* Control transfers
* Bulk transfers
* Interrupt transfers
* Isochronous transfers
* Transfer characteristics
* Reliability
* Timing
* Bandwidth
* Latency
* Typical applications

**Interview Focus**

* Control vs bulk
* Bulk vs interrupt
* Interrupt transfer misconceptions
* Isochronous reliability model
* Choosing a transfer type

---

### Chapter 8 — Frames, Microframes & USB Timing

**Topics**

* USB frames
* USB microframes
* SOF
* Frame timing
* High-Speed microframes
* Scheduling concepts
* Timing relationships
* Periodic transfers

**Interview Focus**

* Frame vs microframe
* SOF
* Why microframes exist
* High-Speed scheduling
* Timing-sensitive transfers

---

# Part III — Device Discovery & Configuration

### Chapter 9 — USB Enumeration

**Topics**

* Device attachment
* Device detection
* Bus reset
* Default state
* Default address
* Descriptor requests
* Address assignment
* Configuration
* Configured state
* Enumeration sequence

**Core Flow**

```text
Device Attach
      ↓
Detection
      ↓
Reset
      ↓
Default State
      ↓
Descriptor Requests
      ↓
Set Address
      ↓
Configuration
      ↓
Configured Device
```

**Interview Focus**

* What is enumeration?
* Why is reset required?
* When is the device address assigned?
* Why is Endpoint 0 used during enumeration?
* Enumeration failure debugging

---

### Chapter 10 — USB Descriptors

**Topics**

* Descriptor concept
* Device Descriptor
* Configuration Descriptor
* Interface Descriptor
* Endpoint Descriptor
* String Descriptor
* Device Qualifier
* Other-Speed Configuration
* Descriptor hierarchy
* Descriptor relationships

**Interview Focus**

* Descriptor hierarchy
* Device vs configuration descriptor
* Interface vs endpoint descriptor
* Endpoint attributes
* Parsing descriptor data

---

### Chapter 11 — USB Standard Requests

**Topics**

* USB control requests
* Setup packet
* `bmRequestType`
* `bRequest`
* `wValue`
* `wIndex`
* `wLength`
* Standard requests
* Request direction
* Request type
* Recipient

**Important Requests**

* GET_STATUS
* CLEAR_FEATURE
* SET_FEATURE
* SET_ADDRESS
* GET_DESCRIPTOR
* SET_DESCRIPTOR
* GET_CONFIGURATION
* SET_CONFIGURATION
* GET_INTERFACE
* SET_INTERFACE
* SYNCH_FRAME

**Interview Focus**

* Setup packet fields
* Standard USB requests
* GET_DESCRIPTOR
* SET_ADDRESS
* SET_CONFIGURATION
* Request direction/type/recipient

---

# Part IV — Data Reliability & Error Handling

### Chapter 12 — DATA0/DATA1 Data Toggle & Reliable Transfers

**Topics**

* DATA0
* DATA1
* Data toggle mechanism
* Synchronization
* Duplicate detection
* Lost ACK
* Retransmission
* Toggle sequencing
* Control transfer data toggles

**Interview Focus**

* Why DATA0/DATA1 exist
* Lost ACK scenario
* Duplicate packet detection
* Data toggle synchronization
* Host/device toggle state

---

### Chapter 13 — USB Error Handling

**Topics**

* CRC errors
* PID errors
* Bit-stuffing errors
* Timeout
* Babble
* Data errors
* Handshake responses
* Retry mechanisms
* NAK
* STALL
* Error recovery

**Interview Focus**

* CRC failure
* Timeout
* NAK vs STALL
* Retry behavior
* Device not responding
* Protocol error analysis

---

# Part V — USB 2.0 High-Speed & Advanced Architecture

### Chapter 14 — High-Speed USB

**Topics**

* High-Speed negotiation
* 480 Mb/s operation
* High-Speed signaling
* Microframes
* High-bandwidth endpoints
* DATA2
* MDATA
* PING
* NYET
* High-Speed scheduling

**Interview Focus**

* Full-Speed vs High-Speed
* High-Speed negotiation
* Microframes
* DATA2
* MDATA
* PING
* NYET
* High-bandwidth endpoints

---

### Chapter 15 — Split Transactions

**Topics**

* Why split transactions are required
* High-Speed host
* Full-/Low-Speed devices
* Transaction Translator
* SSPLIT
* CSPLIT
* Start-split
* Complete-split
* Split transaction timing

**Interview Focus**

* Why split transactions exist
* Transaction Translator
* SSPLIT vs CSPLIT
* High-Speed hub behavior
* Full-/Low-Speed device behind a High-Speed hub

---

### Chapter 16 — USB Hub Architecture

**Topics**

* Hub architecture
* Upstream port
* Downstream ports
* Hub descriptors
* Port states
* Port status
* Port reset
* Port power
* Hub events
* Transaction Translator

**Interview Focus**

* Upstream vs downstream
* Hub enumeration
* Port reset
* Hub status
* Transaction Translator

---

# Part VI — Host Controller, Power & Device States

### Chapter 17 — USB Host Controller & Software Architecture

**Topics**

* USB host stack
* Host Controller
* Host Controller Driver
* USB Driver
* Device Driver
* Transfer submission
* Hardware/software boundary
* Host scheduling
* Controller interaction

**Interview Focus**

* USB stack
* Host controller
* HCD
* Device driver
* Transfer submission
* Software-to-hardware flow

---

### Chapter 18 — USB Power Management

**Topics**

* USB bus power
* Device power
* Current requirements
* Self-powered devices
* Bus-powered devices
* Power-related descriptors
* Power states
* Power management considerations

**Interview Focus**

* Bus-powered vs self-powered
* USB power limits
* Configuration power information
* Power-related enumeration behavior

---

### Chapter 19 — USB Device States

**Topics**

* Attached
* Powered
* Default
* Address
* Configured
* Suspended
* Reset
* Resume
* Remote wakeup

**Interview Focus**

* USB device state machine
* Default vs Address state
* Address vs Configured
* Suspend/resume
* Remote wakeup
* Reset behavior

---

# Part VII — Protocol Analysis & Performance

### Chapter 20 — Reading USB Protocol Traces

**Topics**

* USB analyzer traces
* Packet identification
* PID decoding
* Token decoding
* Data packets
* Handshake packets
* Transactions
* Transfers
* Enumeration traces
* Control transfer traces
* Error traces

**Practical Analysis**

```text
Attach
  ↓
Reset
  ↓
GET_DESCRIPTOR
  ↓
SET_ADDRESS
  ↓
GET_DESCRIPTOR
  ↓
SET_CONFIGURATION
  ↓
Normal Traffic
```

**Interview Focus**

* Reading traces
* Identifying transactions
* Identifying transfer types
* Finding failed transactions
* Debugging enumeration

---

### Chapter 21 — USB Scheduling & Bandwidth

**Topics**

* USB bus scheduling
* Bandwidth allocation
* Periodic transfers
* Non-periodic transfers
* Frame scheduling
* Microframe scheduling
* Host-controlled scheduling
* Bandwidth limitations
* Transfer latency

**Interview Focus**

* Why USB needs scheduling
* Periodic vs non-periodic traffic
* Bandwidth allocation
* Host scheduling
* High-Speed scheduling

---

### Chapter 22 — Isochronous Transfers

**Topics**

* Isochronous communication
* Time-sensitive data
* Audio
* Video
* Bandwidth reservation
* Latency
* Error characteristics
* Real-time streaming

**Interview Focus**

* Why isochronous transfers are used
* Reliability vs timing
* Audio/video applications
* Packet loss implications
* Bandwidth reservation

---

# Part VIII — Debugging & Interview Preparation

### Chapter 23 — USB Debugging Methodology

**Topics**

* Debugging USB enumeration
* Debugging descriptor problems
* Debugging control transfers
* Debugging endpoint communication
* Debugging NAK/STALL
* CRC errors
* Timeout analysis
* Reset issues
* Suspend/resume problems
* High-Speed negotiation failures
* Hub-related problems

**Debugging Method**

```text
Observe
   ↓
Identify
   ↓
Classify
   ↓
Trace
   ↓
Correlate
   ↓
Find Failure
   ↓
Determine Root Cause
   ↓
Verify Fix
```

---

### Chapter 24 — USB 2.0 Interview Masterclass

**Topics**

* Fundamental questions
* Architecture questions
* Packet questions
* Transaction questions
* Transfer questions
* Enumeration questions
* Descriptor questions
* Control transfer questions
* Error handling questions
* High-Speed questions
* Hub questions
* Debugging questions
* Protocol trace questions
* Scenario-based questions

### Interview Question Levels

Each chapter will contain:

```text
Level 1 → Basic
Level 2 → Intermediate
Level 3 → Advanced
Level 4 → Scenario-Based
Level 5 → Debugging / Protocol Analysis
```

Each question will include:

* ❓ Interview Question
* ✅ Expected Answer
* 🧠 Explanation
* ⚠️ Common Trap
* 🔍 Follow-up Question

---

# 🧪 Practical Learning Track

Throughout the course, practical exercises will be introduced progressively.

### Phase 1 — Understand

* Identify USB components
* Draw USB architecture
* Identify endpoints
* Identify transfer types

### Phase 2 — Decode

* Decode USB packets
* Identify PIDs
* Decode transactions
* Interpret CRC
* Identify handshakes

### Phase 3 — Analyze

* Analyze enumeration
* Decode descriptors
* Follow control transfers
* Track DATA0/DATA1
* Analyze retries

### Phase 4 — Debug

* Find enumeration failures
* Identify descriptor problems
* Analyze NAK/STALL
* Identify timeout conditions
* Analyze high-speed problems

### Phase 5 — Master

* Read complete USB traces
* Explain protocol behavior from bus traffic
* Perform root-cause analysis
* Answer advanced USB interview scenarios

---

# 🎯 Final Learning Objectives

By the end of this course, you should be able to:

* Explain the complete USB 2.0 architecture
* Understand host/device communication
* Explain hubs and USB topology
* Understand endpoints and pipes
* Decode USB packets
* Understand USB transactions
* Understand all four transfer types
* Explain frames and microframes
* Understand USB signaling
* Explain NRZI and bit stuffing
* Understand USB CRC mechanisms
* Explain the complete enumeration process
* Parse USB descriptors
* Understand standard control requests
* Explain DATA0/DATA1 synchronization
* Understand USB error handling
* Explain High-Speed USB
* Understand split transactions
* Explain Transaction Translators
* Understand USB scheduling
* Analyze USB bandwidth
* Understand isochronous communication
* Read USB protocol traces
* Debug common USB problems
* Answer USB 2.0 interview questions confidently

---

# 🧭 Recommended Learning Order

```text
Chapter 1
   ↓
Chapter 2
   ↓
Chapter 3
   ↓
Chapter 4
   ↓
Chapter 5
   ↓
Chapter 6
   ↓
Chapter 7
   ↓
Chapter 8
   ↓
Chapter 9
   ↓
Chapter 10
   ↓
Chapter 11
   ↓
Chapter 12
   ↓
Chapter 13
   ↓
Chapter 14
   ↓
Chapter 15
   ↓
Chapter 16
   ↓
Chapter 17
   ↓
Chapter 18
   ↓
Chapter 19
   ↓
Chapter 20
   ↓
Chapter 21
   ↓
Chapter 22
   ↓
Chapter 23
   ↓
Chapter 24
```

> **Goal:** Don't just memorize USB terminology.
> **Understand what happens on the bus, why it happens, how the host and device respond, and how to diagnose it when something goes wrong.**

---

## ⭐ Core USB Mental Model

Keep this model throughout the entire course:

```text
                 USB SYSTEM
                     │
          ┌──────────┴──────────┐
          │                     │
         HOST                 DEVICE
          │                     │
   Host Controller        Configuration
          │                     │
          │                 Interface
          │                     │
          │                  Endpoint
          │                     │
          └─────── PIPE ────────┘
                    │
                 TRANSFER
                    │
               TRANSACTION
                    │
                  PACKET
                    │
                   BITS
                    │
           ELECTRICAL SIGNAL
```

**USB 2.0 Deep Dive → Understand → Decode → Analyze → Debug → Master**
