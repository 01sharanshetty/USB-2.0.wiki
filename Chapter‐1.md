# Chapter 1 — USB Mental Model & Protocol Fundamentals

> **Goal:** Build a strong mental model of USB 2.0 before going into packets, transactions, enumeration, descriptors, and debugging.

---

## 📚 Chapter Objectives

By the end of this chapter, you should be able to explain:

* What USB is and why it was designed
* USB host, device, hub, and function
* How USB communication is organized
* What an endpoint is
* What a pipe is
* The difference between **transfer, transaction, and packet**
* Why USB is **host-controlled**
* How data moves between host and device
* The basic USB 2.0 speeds
* The four USB transfer types
* The basic idea of USB enumeration
* How to approach a USB protocol trace

The most important mental model from this chapter is:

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

---

# 1.1 What is USB?

**USB = Universal Serial Bus.**

USB is a standardized communication system used to connect a **host** to one or more peripheral devices.

Examples include:

* Keyboard
* Mouse
* USB Flash Drive
* Webcam
* Printer
* Audio Device
* Wi-Fi Adapter
* Bluetooth Adapter
* USB-to-UART Converter
* USB-to-Ethernet Adapter

USB provides much more than simple data communication.

It defines mechanisms for:

1. Device discovery
2. Device identification
3. Device configuration
4. Data transfer
5. Error handling
6. Power-related behavior
7. Device states
8. Communication protocols
9. Electrical signaling

Therefore, when we talk about the **USB protocol**, we are dealing with multiple layers of behavior rather than simply sending bytes from one device to another.

---

# 1.2 The Most Important USB Concept — Host-Centric Architecture

One of the first concepts to understand is:

> **USB communication is host controlled.**

A USB device generally does not simply decide:

> "I have data, so I will transmit it whenever I want."

Instead, the **host controls when communication takes place**.

For example, consider a USB keyboard.

The keyboard may have a key press ready.

A simplified communication model is:

```text
Host
  |
  | "Do you have data?"
  |-------------------->
  |
  | "Here is the keyboard data"
  |<--------------------
  |
Host
```

The host initiates the communication.

This host-centric architecture is fundamental to understanding:

* IN transactions
* OUT transactions
* Polling
* Interrupt transfers
* USB scheduling
* Host controller behavior
* Bandwidth allocation

---

# 1.3 USB Host

The **USB host** controls the USB bus.

Examples of USB hosts include:

* PC
* Laptop
* Smartphone
* Embedded processor operating as a USB host
* USB host controller

The host is responsible for activities such as:

* Detecting devices
* Resetting devices
* Assigning device addresses
* Requesting descriptors
* Configuring devices
* Scheduling transfers
* Initiating transactions
* Handling errors

A simplified architecture looks like this:

```text
                USB HOST
                   |
          +------------------+
          | Host Controller  |
          +------------------+
                   |
                USB Bus
                   |
        +----------+----------+
        |          |          |
      Device     Hub       Device
```

The exact implementation can vary, but conceptually the host controls the bus.

---

# 1.4 USB Device

A **USB device** is a peripheral connected to the USB host.

Examples:

```text
PC
 |
 +---- Keyboard
 |
 +---- Mouse
 |
 +---- USB Flash Drive
 |
 +---- Webcam
```

A USB device contains USB-defined structures such as:

* Device
* Configuration
* Interface
* Endpoint

These structures are described using **descriptors**, which will be studied in detail in later chapters.

---

# 1.5 What is a USB Function?

A **function** represents a capability provided by a USB device.

For example, imagine a USB device that provides:

* Keyboard functionality
* Mouse functionality

One physical USB device can contain multiple functions/interfaces.

Conceptually:

```text
             USB Device
                 |
        +--------+--------+
        |                 |
     Keyboard           Mouse
     Function           Function
```

Later we will study the relationship between:

```text
Device
   ↓
Configuration
   ↓
Interface
   ↓
Endpoint
```

This hierarchy is one of the most important USB concepts to understand.

---

# 1.6 What is a USB Hub?

A **USB hub** allows multiple USB devices to connect to a USB host.

For example:

```text
                 Host
                   |
                  Hub
          +--------+--------+
          |        |        |
       Keyboard  Mouse    Flash Drive
```

A hub has:

* An **upstream connection** toward the host
* **Downstream ports** toward devices or other hubs

USB therefore supports a hierarchical topology.

For example:

```text
Host
 |
 +---- Hub 1
        |
        +---- Keyboard
        |
        +---- Hub 2
               |
               +---- Mouse
               |
               +---- Webcam
```

Hubs will be studied in much greater detail in a later chapter.

---

# 1.7 What is a USB Endpoint?

An **endpoint** is a logical communication endpoint inside a USB device.

You can think of an endpoint as a logical communication channel associated with a particular direction and type of data transfer.

For example:

```text
USB Device
    |
    +---- Endpoint 0
    |
    +---- Endpoint 1
    |
    +---- Endpoint 2
    |
    +---- Endpoint 3
```

**Endpoint 0** is particularly important.

Every USB device has a default control endpoint, Endpoint 0, which is used for control communication such as:

* Enumeration
* Device requests
* Configuration
* Descriptor requests

Endpoints will be studied in detail in a dedicated chapter.

---

# 1.8 What is a Pipe?

A **pipe** is the logical communication association between
