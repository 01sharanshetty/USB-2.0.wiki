<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Chapter 3 — USB Endpoints, Pipes &amp; Communication Model</h1><blockquote><p><strong>Goal:</strong> Build a precise mental model of USB endpoints and pipes, understand how the host communicates with endpoints, and learn how endpoint configuration determines what happens on the USB bus.</p></blockquote><hr><h2>📚 Chapter Objectives</h2><p>By the end of this chapter, you should be able to:</p><ul><li><p>Explain what a USB endpoint is</p></li><li><p>Explain what a USB pipe is</p></li><li><p>Distinguish an endpoint from a pipe</p></li><li><p>Understand endpoint numbers</p></li><li><p>Understand endpoint direction</p></li><li><p>Understand endpoint addresses</p></li><li><p>Explain Endpoint 0</p></li><li><p>Understand the four endpoint/transfer types</p></li><li><p>Understand maximum packet size</p></li><li><p>Read an endpoint descriptor</p></li><li><p>Explain how interfaces and endpoints are related</p></li><li><p>Understand how the host creates logical communication paths</p></li><li><p>Read endpoint information in a USB protocol trace</p></li><li><p>Answer common endpoint and pipe interview questions</p></li></ul><hr><h1>3.1 The Most Important Concept</h1><p>One of the most important USB concepts is:</p><blockquote><p><strong>The device exposes endpoints. The host communicates with those endpoints through pipes.</strong></p></blockquote><p>Think of the relationship like this:</p><pre><code class="language-text">                 USB HOST
                    |
                    |
              Logical Pipe
                    |
                    v
             +-------------+
             |  Endpoint   |
             |  on Device  |
             +-------------+
                    |
                    |
              Device Logic
</code></pre><p>The endpoint belongs to the <strong>USB device</strong>.</p><p>The pipe is a <strong>logical communication association used by the host</strong> to communicate with that endpoint.</p><p>This distinction is extremely important in interviews.</p><hr><h1>3.2 What Is an Endpoint?</h1><p>A USB endpoint is a logical termination point for communication within a USB device.</p><p>It provides a place where data can be transferred between:</p><pre><code class="language-text">USB Host &lt;-----&gt; USB Device
</code></pre><p>More precisely, an endpoint represents a communication resource inside the device.</p><p>For example:</p><pre><code class="language-text">USB Device
│
├── Endpoint 0
│     └── Control communication
│
├── Endpoint 1 IN
│     └── Device → Host data
│
├── Endpoint 2 OUT
│     └── Host → Device data
│
└── Endpoint 3 IN
      └── Device → Host data
</code></pre><p>The device firmware may associate these endpoints with different functions.</p><p>For example, a device might have:</p><pre><code class="language-text">EP1 IN  → Sensor data
EP2 OUT → Commands
EP3 IN  → Status notifications
</code></pre><hr><h1>3.3 Endpoint Is Not the Same as a Physical Pin</h1><p>A common beginner mistake is to imagine an endpoint as a physical connection.</p><p>It is not.</p><p>The USB cable physically carries the USB bus signals.</p><p>Endpoints are <strong>logical communication endpoints inside the USB device</strong>.</p><pre><code class="language-text">Physical layer
──────────────────────────────

Host
  |
  | USB cable
  |
  v
Device
  |
  +-----------------------------+
  |                             |
  | Logical endpoints           |
  |                             |
  | EP0                         |
  | EP1                         |
  | EP2                         |
  | EP3                         |
  |                             |
  +-----------------------------+
</code></pre><p>There is not one physical USB wire for every endpoint.</p><p>All endpoints share the USB bus.</p><p>The host determines which endpoint is being addressed through USB protocol packets.</p><hr><h1>3.4 Endpoint Number</h1><p>Each endpoint has an endpoint number.</p><p>The endpoint number identifies the endpoint within the device.</p><p>Conceptually:</p><pre><code class="language-text">Endpoint Number

0
1
2
3
4
...
</code></pre><p>Endpoint 0 has special significance.</p><p>It is used for the device's default control communication.</p><p>Non-zero endpoints are normally used for application/class-specific data after the device has been configured.</p><hr><h1>3.5 Endpoint Direction</h1><p>USB endpoint direction is defined relative to the <strong>host</strong>.</p><p>This is a critical rule.</p><h2>IN</h2><pre><code class="language-text">Device → Host
</code></pre><p>An IN endpoint provides data to the host.</p><p>Example:</p><pre><code class="language-text">USB Device
    |
    | DATA
    v
USB Host
</code></pre><p>Therefore:</p><pre><code class="language-text">EP1 IN
</code></pre><p>means:</p><blockquote><p>Endpoint 1 transfers data toward the host.</p></blockquote><hr><h2>OUT</h2><pre><code class="language-text">Host → Device
</code></pre><p>An OUT endpoint receives data from the host.</p><p>Example:</p><pre><code class="language-text">USB Host
    |
    | DATA
    v
USB Device
</code></pre><p>Therefore:</p><pre><code class="language-text">EP2 OUT
</code></pre><p>means:</p><blockquote><p>Endpoint 2 transfers data toward the device.</p></blockquote><hr><h1>3.6 The Most Common Direction Mistake</h1><p>Do not interpret IN and OUT from the perspective of the device.</p><p>Always use the host as the reference.</p><pre><code class="language-text">             HOST
              |
       +------+------+
       |             |
       | OUT         | IN
       |             |
       v             ^
     DEVICE        DEVICE
</code></pre><p>From the host's perspective:</p><pre><code class="language-text">IN  = data coming IN to host
OUT = data going OUT from host
</code></pre><p>Therefore:</p>
Endpoint | Direction
-- | --
EP1 IN | Device → Host
EP1 OUT | Host → Device
EP2 IN | Device → Host
EP2 OUT | Host → Device

<p>Remember:</p><blockquote><p><strong>Transfer type describes communication behavior.</strong></p></blockquote><hr><h1>3.21 Endpoint Descriptor</h1><p>Once a device provides descriptors, the host can learn about its endpoints.</p><p>An endpoint descriptor contains information describing an endpoint.</p><p>Important fields include:</p><pre><code class="language-text">bEndpointAddress
bmAttributes
wMaxPacketSize
bInterval
</code></pre><p>Conceptually:</p><pre><code class="language-text">Endpoint Descriptor
        |
        +-- Address
        |
        +-- Transfer Type
        |
        +-- Maximum Packet Size
        |
        +-- Interval Information
</code></pre><hr><h1>3.22 bEndpointAddress</h1><p>This field identifies:</p><pre><code class="language-text">Endpoint Number
+
Direction
</code></pre><p>For example, conceptually:</p><pre><code class="language-text">bEndpointAddress
       |
       +---- IN / OUT
       |
       +---- Endpoint number
</code></pre><p>When analyzing a descriptor dump, this is one of the first fields you should inspect.</p><hr><h1>3.23 bmAttributes</h1><p>The <code inline="">bmAttributes</code> field identifies endpoint characteristics, including the transfer type.</p><p>Conceptually:</p><pre><code class="language-text">bmAttributes
      |
      +-- Control
      +-- Isochronous
      +-- Bulk
      +-- Interrupt
</code></pre><p>The exact interpretation of some bits depends on the transfer type.</p><p>We will examine this field more closely when studying descriptors.</p><hr><h1>3.24 wMaxPacketSize</h1><p><code inline="">wMaxPacketSize</code> specifies the maximum packet size for the endpoint.</p><p>For example:</p><pre><code class="language-text">Endpoint
   |
   +-- wMaxPacketSize
           |
           v
      Maximum packet
         payload
</code></pre><p>This does <strong>not</strong> mean:</p><blockquote><p>Every transaction must contain exactly this amount of data.</p></blockquote><p>It means the endpoint supports packets up to that maximum size under the applicable USB rules.</p><p>A transfer may involve:</p><pre><code class="language-text">Small packet
Maximum-sized packet
Multiple packets
Zero-length packet
</code></pre><p>depending on the transfer and protocol state.</p><hr><h1>3.25 Maximum Packet Size vs Transfer Size</h1><p>This distinction is extremely important.</p><p>Suppose an endpoint has:</p><pre><code class="language-text">Maximum Packet Size = M
</code></pre><p>and the host needs to transfer:</p><pre><code class="language-text">Large Data = 1000 bytes
</code></pre><p>The transfer does not necessarily occur as one 1000-byte USB packet.</p><p>Instead, the transfer can involve multiple packets.</p><p>Conceptually:</p><pre><code class="language-text">Transfer
   |
   +-- Packet 1
   |
   +-- Packet 2
   |
   +-- Packet 3
   |
   +-- ...
</code></pre><p>Therefore:</p><pre><code class="language-text">Transfer size != Packet size
</code></pre><p>This distinction becomes critical when reading USB traces.</p><hr><h1>3.26 bInterval</h1><p>The endpoint descriptor also contains:</p><pre><code class="language-text">bInterval
</code></pre><p>Its interpretation depends on the endpoint type and operating speed.</p><p>For interrupt and isochronous endpoints, it is associated with the endpoint's service interval requirements.</p><p>Do not blindly interpret the raw number as:</p><blockquote><p>"The host must send exactly one transaction every N milliseconds."</p></blockquote><p>The precise meaning depends on USB speed and transfer type.</p><p>This is an important interview trap.</p><hr><h1>3.27 Interface and Endpoint Relationship</h1><p>The descriptor hierarchy introduced in Chapter 2 can now be made more precise.</p><p>Conceptually:</p><pre><code class="language-text">Device
  |
  +-- Configuration
        |
        +-- Interface
              |
              +-- Endpoint
              |
              +-- Endpoint
</code></pre><p>For example:</p><pre><code class="language-text">Configuration 1
│
├── Interface 0
│     ├── EP1 IN
│     └── EP2 OUT
│
└── Interface 1
      ├── EP3 IN
      └── EP4 OUT
</code></pre><p>This allows one USB device to expose multiple logical interfaces.</p><hr><h1>3.28 Endpoint 0 and the Descriptor Tree</h1><p>Endpoint 0 deserves special treatment.</p><p>The descriptor tree commonly encountered during enumeration looks like:</p><pre><code class="language-text">Device Descriptor
      |
      v
Configuration Descriptor
      |
      +---- Interface Descriptor
      |         |
      |         +---- Endpoint Descriptor
      |         |
      |         +---- Endpoint Descriptor
      |
      +---- Interface Descriptor
                |
                +---- Endpoint Descriptor
</code></pre><p>Endpoint 0 is the default control endpoint used for USB control communication and is not simply another non-zero endpoint listed under an interface in the same way.</p><p>This distinction helps prevent a common misconception:</p><blockquote><p><strong>Endpoint 0 is not merely "the first endpoint listed under Interface 0."</strong></p></blockquote><hr><h1>3.29 Multiple Endpoints</h1><p>A device can have multiple endpoints.</p><p>For example:</p><pre><code class="language-text">USB Device
│
├── EP0
│
├── EP1 IN
│
├── EP2 OUT
│
├── EP3 IN
│
└── EP4 OUT
</code></pre><p>Each endpoint can have different characteristics.</p><p>For example:</p><pre><code class="language-text">EP1 IN → Interrupt
EP2 OUT → Bulk
EP3 IN → Bulk
EP4 OUT → Bulk
</code></pre><p>The host learns these characteristics from descriptors.</p><hr><h1>3.30 Same Endpoint Number, Different Direction</h1><p>This is worth emphasizing.</p><p>A device can have:</p><pre><code class="language-text">EP1 IN
EP1 OUT
</code></pre><p>These are different endpoint addresses.</p><p>Think of them as two logical directions:</p><pre><code class="language-text">             Device
              |
       +------+------+
       |             |
   EP1 OUT         EP1 IN
       |             |
       v             ^
      Host          Host
</code></pre><p>Therefore:</p><blockquote><p>Endpoint number alone does not fully identify an endpoint address.</p></blockquote><p>You need:</p><pre><code class="language-text">Endpoint Number + Direction
</code></pre><hr><h1>3.31 Host View of Endpoints</h1><p>The host's software stack needs to know things such as:</p><pre><code class="language-text">Which endpoint?
Direction?
Transfer type?
Maximum packet size?
Polling/service information?
</code></pre><p>The host obtains this information from descriptors and uses it when scheduling transfers.</p><p>Conceptually:</p><pre><code class="language-text">Descriptors
     |
     v
Host USB Stack
     |
     v
Endpoint/Pipe Information
     |
     v
USB Host Controller
     |
     v
USB Bus
</code></pre><p>This is where the logical endpoint model connects to actual bus activity.</p><hr><h1>3.32 What Actually Appears on the USB Bus?</h1><p>The bus does not transmit a packet saying:</p><pre><code class="language-text">"Use Pipe 7"
</code></pre><p>The pipe is a host-side logical concept.</p><p>Instead, USB bus transactions contain protocol information such as:</p><pre><code class="language-text">Token
Data
Handshake
</code></pre><p>The token identifies the target device and endpoint.</p><p>Conceptually:</p><pre><code class="language-text">Host
 |
 | Token
 | Device Address + Endpoint
 v
Device
 |
 | Data / Handshake
 v
Host
</code></pre><p>This is an important distinction when analyzing protocol traces.</p><hr><h1>3.33 Pipe → Endpoint → Bus Transaction</h1><p>Let's connect everything together.</p><p>Suppose software wants to read data from:</p><pre><code class="language-text">EP3 IN
</code></pre><p>The conceptual flow is:</p><pre><code class="language-text">Application
    |
    v
USB Driver
    |
    v
Host USB Stack
    |
    v
Pipe associated with EP3 IN
    |
    v
Host Controller
    |
    v
USB Token
    |
    v
Device EP3
    |
    v
DATA packet
    |
    v
Host
</code></pre><p>The pipe helps the host organize communication.</p><p>The endpoint is what exists in the device.</p><p>The actual bus operation is performed using USB packets and transactions.</p><hr><h1>3.34 A Complete Mental Model</h1><p>You should now be able to visualize USB like this:</p><pre><code class="language-text">                    USB HOST
                       |
               +-------+-------+
               |               |
             Pipe            Pipe
               |               |
               v               v
          EP1 IN           EP2 OUT
               |               |
               +-------+-------+
                       |
                 USB DEVICE
</code></pre><p>And the communication model is:</p><pre><code class="language-text">Application
     |
     v
USB Driver
     |
     v
USB Host Stack
     |
     v
Pipe
     |
     v
Endpoint
     |
     v
Transaction
     |
     v
Packet
     |
     v
USB Bus
</code></pre><p>This hierarchy is one of the most important mental models in USB.</p><hr><h1>3.35 Practical Example — USB Mouse</h1><p>Consider a USB mouse.</p><p>It may expose an interrupt IN endpoint for mouse reports.</p><p>Conceptually:</p><pre><code class="language-text">Mouse
│
├── EP0
│    └── Control
│
└── EP1 IN
     └── Interrupt
          |
          +-- Mouse reports
</code></pre><p>The host establishes communication with EP1 IN.</p><p>The host periodically schedules IN transactions.</p><p>The device can return a report such as:</p><pre><code class="language-text">Button state
X movement
Y movement
Wheel movement
</code></pre><p>The important point is:</p><blockquote><p>The device does not spontaneously transmit an interrupt packet whenever it wants.</p></blockquote><p>The host controls bus access.</p><hr><h1>3.36 Practical Example — USB Storage</h1><p>A USB storage device may expose bulk endpoints.</p><p>Conceptually:</p><pre><code class="language-text">Storage Device
│
├── EP0
│    └── Control
│
├── EP1 OUT
│    └── Bulk
│
└── EP1 IN
     └── Bulk
</code></pre><p>The host can use:</p><pre><code class="language-text">EP1 OUT
</code></pre><p>to send data/commands toward the device and:</p><pre><code class="language-text">EP1 IN
</code></pre><p>to receive data from the device.</p><p>The exact class protocol layered above USB determines what those bulk payloads mean.</p><hr><h1>3.37 Practical Example — Composite Device</h1><p>Consider a composite device containing:</p><pre><code class="language-text">Keyboard
+
Mouse
</code></pre><p>A simplified descriptor structure could look like:</p><pre><code class="language-text">Device
 |
 +-- Configuration
       |
       +-- Interface 0
       |     |
       |     +-- Interrupt IN
       |
       +-- Interface 1
             |
             +-- Interrupt IN
</code></pre><p>Both interfaces belong to the same physical USB device.</p><p>Each interface can have its own endpoints and class-specific behavior.</p><p>This is one reason understanding the hierarchy is essential.</p><hr><h1>3.38 Endpoint Lifecycle</h1><p>A useful way to think about endpoints is:</p><pre><code class="language-text">Device connected
      |
      v
EP0 available
      |
      v
Enumeration
      |
      v
Descriptors reveal endpoints
      |
      v
Host configures device
      |
      v
Non-zero endpoints become usable
      |
      v
Normal data transfers
</code></pre><p>The endpoint configuration therefore connects enumeration to normal operation.</p><hr><h1>3.39 Endpoint State and Transfer Context</h1><p>An endpoint is not simply:</p><pre><code class="language-text">Address + packet size
</code></pre><p>USB transfers also involve protocol state.</p><p>For example, control and data transfers can involve:</p><ul><li><p>transfer direction</p></li><li><p>data sequencing</p></li><li><p>handshakes</p></li><li><p>retries</p></li><li><p>synchronization</p></li><li><p>endpoint state</p></li></ul><p>Later chapters will introduce:</p><pre><code class="language-text">DATA0
DATA1
ACK
NAK
STALL
Timeout
CRC
</code></pre><p>These mechanisms allow the USB protocol to provide reliable communication for the transfer types that require it.</p><hr><h1>3.40 Interview Questions &amp; Answers</h1><h2>🟢 Basic Questions</h2><h3>Q1. What is a USB endpoint?</h3><p><strong>Answer:</strong></p><p>A USB endpoint is a logical communication endpoint within a USB device. It is a source or destination for data transfers between the host and the device.</p><hr><h3>Q2. What is a USB pipe?</h3><p><strong>Answer:</strong></p><p>A pipe is a logical communication association used by the host to communicate with a particular endpoint on a USB device.</p><hr><h3>Q3. What is the difference between an endpoint and a pipe?</h3><p><strong>Answer:</strong></p><p>The endpoint exists within the USB device, while the pipe represents the host-side logical communication path/association to that endpoint.</p><p>A useful mental model is:</p><pre><code class="language-text">Host
 |
 Pipe
 |
 Endpoint
 |
Device
</code></pre><hr><h3>Q4. What does USB IN mean?</h3><p><strong>Answer:</strong></p><p>IN means data moving from the device toward the host.</p><pre><code class="language-text">Device → Host
</code></pre><hr><h3>Q5. What does USB OUT mean?</h3><p><strong>Answer:</strong></p><p>OUT means data moving from the host toward the device.</p><pre><code class="language-text">Host → Device
</code></pre><hr><h3>Q6. Is IN/OUT relative to the device?</h3><p><strong>Answer:</strong></p><p>No.</p><p>USB endpoint direction is defined relative to the host.</p><pre><code class="language-text">IN  = Device → Host
OUT = Host → Device
</code></pre><hr><h3>Q7. What is Endpoint 0?</h3><p><strong>Answer:</strong></p><p>Endpoint 0 is the default control endpoint used for USB control communication. It is essential during enumeration and is used for standard, class-specific, and vendor-specific control requests.</p><hr><h3>Q8. What are the four USB transfer types?</h3><p><strong>Answer:</strong></p><p>They are:</p><ol><li><p>Control</p></li><li><p>Bulk</p></li><li><p>Interrupt</p></li><li><p>Isochronous</p></li></ol><hr><h2>🟡 Intermediate Questions</h2><h3>Q9. Can a device have EP1 IN and EP1 OUT?</h3><p><strong>Answer:</strong></p><p>Yes.</p><p>They are different endpoint addresses because direction is part of the endpoint address.</p><pre><code class="language-text">EP1 IN
EP1 OUT
</code></pre><p>are distinct.</p><hr><h3>Q10. Does endpoint number alone identify an endpoint?</h3><p><strong>Answer:</strong></p><p>No.</p><p>The endpoint address includes both:</p><pre><code class="language-text">Endpoint Number
+
Direction
</code></pre><hr><h3>Q11. What is <code inline="">bEndpointAddress</code>?</h3><p><strong>Answer:</strong></p><p><code inline="">bEndpointAddress</code> identifies the endpoint number and direction.</p><p>It allows the host to determine which endpoint the descriptor describes and whether the endpoint is IN or OUT.</p><hr><h3>Q12. What does <code inline="">wMaxPacketSize</code> mean?</h3><p><strong>Answer:</strong></p><p>It specifies the maximum packet size supported by the endpoint under the applicable USB rules.</p><p>It does not mean that every packet must contain exactly that many bytes.</p><hr><h3>Q13. Is a 1024-byte transfer necessarily one USB packet?</h3><p><strong>Answer:</strong></p><p>No.</p><p>A transfer may consist of multiple USB packets depending on the endpoint's maximum packet size and the transfer type/protocol.</p><pre><code class="language-text">Large Transfer
      |
      +-- Packet
      +-- Packet
      +-- Packet
      +-- ...
</code></pre><hr><h3>Q14. Why is Endpoint 0 important during enumeration?</h3><p><strong>Answer:</strong></p><p>The host needs a communication mechanism before the device is fully configured.</p><p>Endpoint 0 provides the default control communication path used to obtain descriptors, assign an address, configure the device, and perform other control requests.</p><hr><h3>Q15. Does a USB device have one pipe for the entire device?</h3><p><strong>Answer:</strong></p><p>No.</p><p>The host can have logical communication associations for different endpoints.</p><p>For example:</p><pre><code class="language-text">Pipe → EP1 IN
Pipe → EP2 OUT
Pipe → EP3 IN
</code></pre><p>The exact host software representation depends on the USB stack.</p><hr><h3>Q16. Does the USB bus carry pipe information?</h3><p><strong>Answer:</strong></p><p>Not directly.</p><p>A pipe is a logical host-side concept.</p><p>The USB bus carries protocol packets and transactions that address the device and endpoint.</p><hr><h2>🔴 Advanced Questions</h2><h3>Q17. Why can endpoint 1 have both IN and OUT directions?</h3><p><strong>Answer:</strong></p><p>Because endpoint direction is part of the endpoint address.</p><p>Therefore:</p><pre><code class="language-text">EP1 IN
</code></pre><p>and</p><pre><code class="language-text">EP1 OUT
</code></pre><p>represent different endpoint addresses even though they use the same endpoint number.</p><hr><h3>Q18. What information does an endpoint descriptor provide?</h3><p><strong>Answer:</strong></p><p>Important endpoint descriptor information includes:</p><ul><li><p>Endpoint address</p></li><li><p>Transfer type</p></li><li><p>Maximum packet size</p></li><li><p>Interval information</p></li></ul><p>These are represented by fields such as:</p><pre><code class="language-text">bEndpointAddress
bmAttributes
wMaxPacketSize
bInterval
</code></pre><hr><h3>Q19. Why doesn't an interrupt endpoint literally interrupt the host CPU?</h3><p><strong>Answer:</strong></p><p>Because USB is host controlled.</p><p>The host schedules transactions to service the interrupt endpoint. For an interrupt IN endpoint, the host periodically polls the endpoint for data.</p><p>Therefore:</p><pre><code class="language-text">Interrupt endpoint
≠
Device spontaneously interrupting the CPU
</code></pre><hr><h3>Q20. Why are pipes important to the host software?</h3><p><strong>Answer:</strong></p><p>Pipes provide a logical abstraction for communicating with endpoints.</p><p>The host software can associate communication operations with a specific endpoint's:</p><ul><li><p>address</p></li><li><p>direction</p></li><li><p>transfer type</p></li><li><p>maximum packet size</p></li><li><p>service interval requirements</p></li></ul><p>This allows the host controller to schedule the appropriate bus transactions.</p><hr><h3>Q21. Can an interface have multiple endpoints?</h3><p><strong>Answer:</strong></p><p>Yes.</p><p>An interface can have multiple non-zero endpoints.</p><p>For example:</p><pre><code class="language-text">Interface
 |
 +-- EP1 IN
 |
 +-- EP2 OUT
 |
 +-- EP3 IN
</code></pre><p>The exact endpoints depend on the device's configuration and function.</p><hr><h3>Q22. Does every interface require at least one non-zero endpoint?</h3><p><strong>Answer:</strong></p><p>No.</p><p>An interface can have zero or more non-zero endpoints.</p><p>Endpoint 0 is separately associated with the device's default control communication.</p><hr><h3>Q23. Why is <code inline="">wMaxPacketSize</code> important when debugging a USB trace?</h3><p><strong>Answer:</strong></p><p>It helps determine whether observed packet sizes are consistent with the endpoint's capabilities.</p><p>For example, if an endpoint's maximum packet size is known, it becomes easier to understand:</p><pre><code class="language-text">Why a transfer was split
Why multiple packets were required
Whether a packet size is expected
</code></pre><p>It is one of the first endpoint properties to check when analyzing traffic.</p><hr><h3>Q24. Is an endpoint the same thing as an interface?</h3><p><strong>Answer:</strong></p><p>No.</p><p>An interface represents a logical portion of a USB device's functionality.</p><p>An endpoint represents a communication endpoint used by that interface/device.</p><p>A simplified hierarchy is:</p><pre><code class="language-text">Device
 |
 +-- Configuration
      |
      +-- Interface
           |
           +-- Endpoint
</code></pre><hr><h1>3.41 Scenario-Based Interview Questions</h1><h2>Scenario 1 — IN/OUT Confusion</h2><h3>Question</h3><p>You see:</p><pre><code class="language-text">EP2 IN
</code></pre><p>A developer says:</p><blockquote><p>"The host sends data into EP2 because it is an IN endpoint."</p></blockquote><p>Is that correct?</p><h3>Answer</h3><p>No.</p><p>IN is relative to the host.</p><p>Therefore:</p><pre><code class="language-text">EP2 IN
</code></pre><p>means:</p><pre><code class="language-text">Device → Host
</code></pre><p>The host performs an IN transaction to obtain data from the device.</p><hr><h1>3.42 Scenario 2 — Same Endpoint Number</h1><h3>Question</h3><p>A descriptor set contains:</p><pre><code class="language-text">EP1 IN
EP1 OUT
</code></pre><p>Is this invalid because endpoint 1 appears twice?</p><h3>Answer</h3><p>No.</p><p>They are different endpoint addresses because their directions differ.</p><pre><code class="language-text">EP1 IN
EP1 OUT
</code></pre><p>are distinct endpoints.</p><hr><h1>3.43 Scenario 3 — Interrupt Misconception</h1><h3>Question</h3><p>A keyboard has an interrupt IN endpoint.</p><p>The engineer says:</p><blockquote><p>"Whenever a key is pressed, the keyboard interrupts the USB host."</p></blockquote><p>Is that an accurate description?</p><h3>Answer</h3><p>Not at the USB bus level.</p><p>The host controls bus access and schedules transactions to the interrupt endpoint.</p><p>The keyboard provides data when the host performs the appropriate transaction.</p><hr><h1>3.44 Scenario 4 — Large Transfer</h1><h3>Question</h3><p>A bulk endpoint has a maximum packet size smaller than the total amount of application data being transferred.</p><p>Can the application still transfer the larger amount?</p><h3>Answer</h3><p>Yes.</p><p>The larger transfer can be carried across multiple USB packets/transactions as required.</p><p>Conceptually:</p><pre><code class="language-text">Application Transfer
        |
        +-- USB Packet
        +-- USB Packet
        +-- USB Packet
        +-- ...
</code></pre><p>The application-level transfer size and USB packet size are different concepts.</p><hr><h1>3.45 Scenario 5 — Endpoint 0</h1><h3>Question</h3><p>A newly attached USB device has not yet been configured.</p><p>Which endpoint provides the initial control communication mechanism?</p><h3>Answer</h3><p>Endpoint 0 through the default control pipe.</p><p>This is fundamental to enumeration.</p><hr><h1>3.46 Scenario 6 — Protocol Trace</h1><h3>Question</h3><p>You see a host transaction targeting:</p><pre><code class="language-text">Device Address = 5
Endpoint = 3
Direction = IN
</code></pre><p>What does this tell you?</p><h3>Answer</h3><p>The host is attempting to obtain data from:</p><pre><code class="language-text">Device address 5
Endpoint 3 IN
</code></pre><p>The endpoint's descriptor information can then be used to determine properties such as its transfer type and maximum packet size.</p><hr><h1>3.47 Common Interview Traps</h1><h3>Trap 1 — "IN means device receives data."</h3><p>❌ Incorrect.</p><p>Correct:</p><pre><code class="language-text">IN  = Device → Host
OUT = Host → Device
</code></pre><hr><h3>Trap 2 — "A pipe is a physical USB connection."</h3><p>❌ Incorrect.</p><p>A pipe is a logical communication abstraction.</p><hr><h3>Trap 3 — "Endpoint and pipe mean the same thing."</h3><p>❌ Incorrect.</p><pre><code class="language-text">Endpoint → Device side
Pipe     → Host-side logical communication association
</code></pre><hr><h3>Trap 4 — "Interrupt endpoint means hardware interrupt."</h3><p>❌ Incorrect.</p><p>USB interrupt transfers are host scheduled.</p><hr><h3>Trap 5 — "Maximum packet size is the transfer size."</h3><p>❌ Incorrect.</p><pre><code class="language-text">Packet size ≠ Transfer size
</code></pre><p>A transfer may require multiple packets.</p><hr><h3>Trap 6 — "Endpoint 0 is just endpoint number zero like all others."</h3><p>❌ Misleading.</p><p>Endpoint 0 has special status as the default control endpoint and is fundamental to enumeration and control transfers.</p><hr><h3>Trap 7 — "The endpoint number uniquely identifies an endpoint."</h3><p>❌ Incorrect.</p><p>Direction is also part of the endpoint address.</p><hr><h3>Trap 8 — "Every interface must have a non-zero endpoint."</h3><p>❌ Incorrect.</p><p>An interface can have zero or more non-zero endpoints.</p><hr><h1>3.48 Chapter Quick Test</h1><p>Try answering these without looking above.</p><h3>Question 1</h3><p>What is the difference between an endpoint and a pipe?</p><h3>Question 2</h3><p>What does EP3 IN mean?</p><h3>Question 3</h3><p>What does EP3 OUT mean?</p><h3>Question 4</h3><p>Can EP3 IN and EP3 OUT both exist?</p><h3>Question 5</h3><p>What is Endpoint 0 used for?</p><h3>Question 6</h3><p>What are the four USB transfer types?</p><h3>Question 7</h3><p>What field contains the endpoint address?</p><h3>Question 8</h3><p>What does <code inline="">wMaxPacketSize</code> describe?</p><h3>Question 9</h3><p>Does an interrupt endpoint allow a device to spontaneously transmit whenever it wants?</p><h3>Question 10</h3><p>Can a large application transfer require multiple USB packets?</p><hr><h2>Quick Test Answers</h2><h3>1.</h3><p>Endpoint = communication endpoint inside the device.</p><p>Pipe = host-side logical communication association to that endpoint.</p><h3>2.</h3><p>Endpoint 3, device-to-host direction.</p><h3>3.</h3><p>Endpoint 3, host-to-device direction.</p><h3>4.</h3><p>Yes.</p><h3>5.</h3><p>Default control communication, especially enumeration and control requests.</p><h3>6.</h3><p>Control, Bulk, Interrupt, Isochronous.</p><h3>7.</h3><p><code inline="">bEndpointAddress</code>.</p><h3>8.</h3><p>The endpoint's maximum packet size.</p><h3>9.</h3><p>No. USB bus access is host controlled.</p><h3>10.</h3><p>Yes.</p><hr><h1>3.49 Key Takeaways</h1><p>If you remember only these points from this chapter, remember these:</p><ol><li><p><strong>Endpoint = logical communication endpoint inside the device.</strong></p></li><li><p><strong>Pipe = host-side logical communication association with an endpoint.</strong></p></li><li><p><strong>IN means Device → Host.</strong></p></li><li><p><strong>OUT means Host → Device.</strong></p></li><li><p><strong>Endpoint address includes endpoint number and direction.</strong></p></li><li><p><strong>Endpoint 0 is the default control endpoint.</strong></p></li><li><p><strong>The four transfer types are Control, Bulk, Interrupt, and Isochronous.</strong></p></li><li><p><strong>Maximum packet size is not the same as transfer size.</strong></p></li><li><p><strong>Interrupt transfers are host scheduled; they are not spontaneous device interrupts.</strong></p></li><li><p><strong>Descriptors tell the host about endpoint properties.</strong></p></li><li><p><strong>The USB bus carries packets and transactions; a pipe is a logical abstraction rather than a bus packet.</strong></p></li><li><p><strong>The basic communication hierarchy is:</strong></p></li></ol><pre><code class="language-text">Host Software
     |
    Pipe
     |
 Endpoint
     |
Transaction
     |
 Packet
     |
 USB Bus
</code></pre><hr><h1>🎯 Chapter 3 Final Mental Model</h1><p>You should now be able to visualize USB communication like this:</p><pre><code class="language-text">                    APPLICATION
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
                 DEVICE ENDPOINT
                         |
                         v
                    TRANSACTION
                         |
                         v
                       PACKET
                         |
                         v
                     USB BUS
                         |
                         v
                     USB DEVICE
</code></pre><p>And inside the device:</p><pre><code class="language-text">USB DEVICE
│
├── Endpoint 0
│     └── Control
│
├── Endpoint 1 IN
│     └── Device → Host
│
├── Endpoint 1 OUT
│     └── Host → Device
│
├── Endpoint 2 IN
│     └── Device → Host
│
└── ...
</code></pre><p>The critical relationship is:</p><pre><code class="language-text">              HOST
                |
              Pipe
                |
                v
        +---------------+
        |   Endpoint    |
        |    Device     |
        +---------------+
                |
                v
             Transfer
                |
                v
            Transaction
                |
                v
              Packet
</code></pre><p>Once this model is clear, the next major step is understanding <strong>how USB packets actually look on the wire</strong>.</p><hr><h2>🚀 Next Chapter</h2><h3>Chapter 4 — USB Speeds, Timing &amp; Electrical Signaling</h3><p>We will move from the logical communication model down toward the physical USB bus and study:</p><ul><li><p>Low-Speed</p></li><li><p>Full-Speed</p></li><li><p>High-Speed</p></li><li><p>USB signaling</p></li><li><p>D+ and D−</p></li><li><p>Differential signaling</p></li><li><p>Pull-up and pull-down concepts</p></li><li><p>Device speed detection</p></li><li><p>Bus reset</p></li><li><p>Bit timing</p></li><li><p>Bit stuffing</p></li><li><p>NRZI</p></li><li><p>SYNC fields</p></li><li><p>Packet transmission timing</p></li><li><p>Why USB 2.0 High-Speed is 480 Mb/s</p></li><li><p>Speed negotiation and chirp signaling</p></li><li><p>Practical protocol analyzer observations</p></li><li><p>Advanced timing and signaling interview questions</p></li></ul><p>This chapter will begin connecting the <strong>logical USB protocol</strong> you have learned so far to what is physically happening on the USB wires.</p></body></html><!--EndFragment-->
</body>
</html>