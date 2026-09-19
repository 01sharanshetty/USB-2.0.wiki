<html>
<body>
<!--StartFragment--><h1 data-section-id="cyo820" dir="auto" data-start="0" data-end="30" class="PDq2pG_selectionAnchorContainer">Chapter 2 — USB Architecture<span aria-hidden="true" class="PDq2pG_selectionAnchor"></span></h1>
<blockquote data-start="32" data-end="228">
<p dir="auto" data-start="34" data-end="228"><strong data-start="34" data-end="43">Goal:</strong> Build a precise understanding of how USB devices are organized logically, how the host sees a USB device, and how <strong data-start="158" data-end="214">Device → Configuration → Interface → Endpoint → Pipe</strong> fit together.</p>
</blockquote>
<hr data-start="230" data-end="233">
<h2 data-section-id="fg1r9j" dir="auto" data-start="235" data-end="259">📚 Chapter Objectives</h2>
<p dir="auto" data-start="261" data-end="319">By the end of this chapter, you should be able to explain:</p>
<ul data-start="321" data-end="655">
<li data-section-id="1s5pdgc" data-start="321" data-end="346">
USB system architecture
</li>
<li data-section-id="19pojjz" data-start="347" data-end="377">
Host and device relationship
</li>
<li data-section-id="evhd91" data-start="378" data-end="392">
USB topology
</li>
<li data-section-id="4kg3kw" data-start="393" data-end="403">
USB hubs
</li>
<li data-section-id="1njepkt" data-start="404" data-end="419">
USB functions
</li>
<li data-section-id="1fjrqzv" data-start="420" data-end="436">
Configurations
</li>
<li data-section-id="1oj22ke" data-start="437" data-end="449">
Interfaces
</li>
<li data-section-id="y7x9hq" data-start="450" data-end="472">
Alternate interfaces
</li>
<li data-section-id="1bwdg9k" data-start="473" data-end="484">
Endpoints
</li>
<li data-section-id="1dwvh17" data-start="485" data-end="503">
Endpoint numbers
</li>
<li data-section-id="yg00pp" data-start="504" data-end="525">
Endpoint directions
</li>
<li data-section-id="1xvkdqj" data-start="526" data-end="546">
Endpoint addresses
</li>
<li data-section-id="17524qf" data-start="547" data-end="554">
Pipes
</li>
<li data-section-id="1ko5vuw" data-start="555" data-end="577">
Default Control Pipe
</li>
<li data-section-id="1x2pzco" data-start="578" data-end="609">
Host-side vs device-side view
</li>
<li data-section-id="1mwttpa" data-start="610" data-end="655">
How all these concepts relate to each other
</li>
</ul>
<p dir="auto" data-start="657" data-end="705">The most important hierarchy in this chapter is:</p>
<pre class="overflow-visible! px-0!" data-start="707" data-end="791"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>USB Device
    ↓
Configuration
    ↓
Interface
    ↓
Endpoint
    ↓
Pipe</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<blockquote data-start="793" data-end="938">
<p dir="auto" data-start="795" data-end="938"><strong data-start="795" data-end="809">Important:</strong> A pipe is a host-side logical association with an endpoint. It is not another object physically contained inside the USB device.</p>
</blockquote>
<hr data-start="940" data-end="943">
<h1 data-section-id="17ocye7" dir="auto" data-start="945" data-end="974">2.1 USB System Architecture</h1>
<p dir="auto" data-start="976" data-end="1018">At a high level, a USB system consists of:</p>
<pre class="overflow-visible! px-0!" data-start="1020" data-end="1387"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>                    USB HOST
                       |
                Host Controller
                       |
                    USB BUS
                       |
              +--------+--------+
              |                 |
             HUB              DEVICE
              |
       +------+------+
       |      |      |
    Device Device Device</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p dir="auto" data-start="1389" data-end="1452">The USB architecture separates the system into two major sides:</p>
<pre class="overflow-visible! px-0!" data-start="1454" data-end="1663"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Host Side                  Device Side
---------                  -----------
Host Software              USB Device
Host Controller            Device Controller
USB Driver                 Endpoints</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p dir="auto" data-start="1665" data-end="1703">The physical USB bus connects the two.</p>
<hr data-start="1705" data-end="1708">
<h1 data-section-id="166hbun" dir="auto" data-start="1710" data-end="1744">2.2 Host and Device Relationship</h1>
<p dir="auto" data-start="1746" data-end="1780">The relationship is fundamentally:</p>
<pre class="overflow-visible! px-0!" data-start="1782" data-end="1903"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>                 HOST
                   |
              USB BUS
                   |
                 DEVICE</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p dir="auto" data-start="1905" data-end="1937">The host controls communication.</p>
<p dir="auto" data-start="1939" data-end="2026">The device provides functionality to the host through its USB interfaces and endpoints.</p>
<p dir="auto" data-start="2028" data-end="2040">For example:</p>
<pre class="overflow-visible! px-0!" data-start="2042" data-end="2264"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>                  PC
                   |
             USB Host Stack
                   |
             Host Controller
                   |
                USB Bus
                   |
                Keyboard</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p dir="auto" data-start="2266" data-end="2344">The keyboard does not simply expose raw application data directly to the host.</p>
<p dir="auto" data-start="2346" data-end="2446">Instead, it exposes a USB-defined structure consisting of configurations, interfaces, and endpoints.</p>
<hr data-start="2448" data-end="2451">
<h1 data-section-id="1a4zr4k" dir="auto" data-start="2453" data-end="2471">2.3 USB Topology</h1>
<p dir="auto" data-start="2473" data-end="2510">USB supports a hierarchical topology.</p>
<p dir="auto" data-start="2512" data-end="2544">A simple system might look like:</p>
<pre class="overflow-visible! px-0!" data-start="2546" data-end="2619"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Host
 |
 +---- Keyboard
 |
 +---- Mouse
 |
 +---- Flash Drive</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p dir="auto" data-start="2621" data-end="2632">With a hub:</p>
<pre class="overflow-visible! px-0!" data-start="2634" data-end="2763"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Host
 |
 +---- Hub
        |
        +---- Keyboard
        |
        +---- Mouse
        |
        +---- Flash Drive</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p dir="auto" data-start="2765" data-end="2800">A hub can also connect another hub:</p>
<pre class="overflow-visible! px-0!" data-start="2802" data-end="2986"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Host
 |
 +---- Hub 1
        |
        +---- Keyboard
        |
        +---- Hub 2
               |
               +---- Mouse
               |
               +---- Webcam</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p dir="auto" data-start="2988" data-end="3026">This creates a tree-like USB topology.</p>
<hr data-start="3028" data-end="3031">
<h1 data-section-id="7sg4b6" dir="auto" data-start="3033" data-end="3062">2.4 Upstream and Downstream</h1>
<p dir="auto" data-start="3064" data-end="3093">Hub terminology is important.</p>
<h2 data-section-id="gf0xx8" dir="auto" data-start="3095" data-end="3106">Upstream</h2>
<p dir="auto" data-start="3108" data-end="3161">The direction toward the host is called <strong data-start="3148" data-end="3160">upstream</strong>.</p>
<pre class="overflow-visible! px-0!" data-start="3163" data-end="3210"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Device
   |
   ↓
Hub
   |
   ↓
Host</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p dir="auto" data-start="3212" data-end="3274">The hub's connection toward the host is its <strong data-start="3256" data-end="3273">upstream port</strong>.</p>
<hr data-start="3276" data-end="3279">
<h2 data-section-id="qnb6az" dir="auto" data-start="3281" data-end="3294">Downstream</h2>
<p dir="auto" data-start="3296" data-end="3354">The direction away from the host is called <strong data-start="3339" data-end="3353">downstream</strong>.</p>
<pre class="overflow-visible! px-0!" data-start="3356" data-end="3403"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Host
   |
   ↓
Hub
   |
   ↓
Device</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p dir="auto" data-start="3405" data-end="3472">A hub's ports that connect toward devices are <strong data-start="3451" data-end="3471">downstream ports</strong>.</p>
<h3 data-section-id="1l4o6o1" dir="auto" data-start="3474" data-end="3486">Remember</h3>
<pre class="overflow-visible! px-0!" data-start="3488" data-end="3693"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>                 HOST
                  ↑
               Upstream
                  ↑
                 HUB
                  ↓
             Downstream
                  ↓
                DEVICE</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<hr data-start="3695" data-end="3698">
<h1 data-section-id="ud3edj" dir="auto" data-start="3700" data-end="3729">2.5 What is a USB Function?</h1>
<p dir="auto" data-start="3731" data-end="3787">A <strong data-start="3733" data-end="3745">function</strong> is a capability provided by a USB device.</p>
<p dir="auto" data-start="3789" data-end="3838">For example, a physical USB device could provide:</p>
<pre class="overflow-visible! px-0!" data-start="3840" data-end="4020"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>             USB Device
                  |
        +---------+---------+
        |                   |
    Keyboard             Audio
     Function            Function</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p dir="auto" data-start="4022" data-end="4104">The USB architecture allows a single physical device to expose multiple functions.</p>
<p dir="auto" data-start="4106" data-end="4164">This becomes particularly important for composite devices.</p>
<p dir="auto" data-start="4166" data-end="4178">For example:</p>
<pre class="overflow-visible! px-0!" data-start="4180" data-end="4410"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>              Composite USB Device
                       |
          +------------+------------+
          |            |            |
       Keyboard      Mouse        Audio
       Interface    Interface    Interface</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p dir="auto" data-start="4412" data-end="4552">The exact relationship between functions and interfaces depends on the device architecture and class definition, but the important point is:</p>
<blockquote data-start="4554" data-end="4620">
<p dir="auto" data-start="4556" data-end="4620">A physical USB device can provide multiple logical capabilities.</p>
</blockquote>
<hr data-start="4622" data-end="4625">
<h1 data-section-id="1ajkjzo" dir="auto" data-start="4627" data-end="4639">2.6 Device</h1>
<p dir="auto" data-start="4641" data-end="4695">The <strong data-start="4645" data-end="4655">device</strong> is the USB entity connected to the bus.</p>
<p dir="auto" data-start="4697" data-end="4718">A device can contain:</p>
<ul data-start="4720" data-end="4840">
<li data-section-id="7xuf9j" data-start="4720" data-end="4748">
One or more configurations
</li>
<li data-section-id="13u5ft2" data-start="4749" data-end="4796">
One or more interfaces within a configuration
</li>
<li data-section-id="1lcpxff" data-start="4797" data-end="4840">
One or more endpoints within an interface
</li>
</ul>
<p dir="auto" data-start="4842" data-end="4855">Conceptually:</p>
<pre class="overflow-visible! px-0!" data-start="4857" data-end="5187"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>USB Device
    |
    +---- Configuration
             |
             +---- Interface
             |       |
             |       +---- Endpoint
             |       +---- Endpoint
             |
             +---- Interface
                     |
                     +---- Endpoint
                     +---- Endpoint</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p dir="auto" data-start="5189" data-end="5245">This hierarchy is fundamental to USB descriptor parsing.</p>
<hr data-start="5247" data-end="5250">
<h1 data-section-id="1qcj8yl" dir="auto" data-start="5252" data-end="5271">2.7 Configuration</h1>
<p dir="auto" data-start="5273" data-end="5329">A USB device can provide one or more <strong data-start="5310" data-end="5328">configurations</strong>.</p>
<p dir="auto" data-start="5331" data-end="5409">A configuration represents a particular operating configuration of the device.</p>
<p dir="auto" data-start="5411" data-end="5424">Conceptually:</p>
<pre class="overflow-visible! px-0!" data-start="5426" data-end="5512"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>USB Device
    |
    +---- Configuration 1
    |
    +---- Configuration 2</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p dir="auto" data-start="5514" data-end="5571">The host learns about configurations through descriptors.</p>
<p dir="auto" data-start="5573" data-end="5635">The host selects a configuration using a standard USB request.</p>
<p dir="auto" data-start="5637" data-end="5653">That request is:</p>
<pre class="overflow-visible! px-0!" data-start="5655" data-end="5684"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>SET_CONFIGURATION</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p dir="auto" data-start="5686" data-end="5826">Once a configuration is selected, the interfaces and endpoints associated with that configuration become relevant to the device's operation.</p>
<hr data-start="5828" data-end="5831">
<h1 data-section-id="1gonmpz" dir="auto" data-start="5833" data-end="5885">2.8 Why Can a Device Have Multiple Configurations?</h1>
<p dir="auto" data-start="5887" data-end="5959">Different configurations can represent different operating arrangements.</p>
<p dir="auto" data-start="5961" data-end="5974">Conceptually:</p>
<pre class="overflow-visible! px-0!" data-start="5976" data-end="6226"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>USB Device
     |
     +---- Configuration 1
     |        |
     |        +---- Interface A
     |        +---- Interface B
     |
     +---- Configuration 2
              |
              +---- Interface C
              +---- Interface D</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p dir="auto" data-start="6228" data-end="6301">The host chooses the configuration appropriate for its use of the device.</p>
<p dir="auto" data-start="6303" data-end="6418">In practice, many devices expose only one configuration, but the USB architecture supports multiple configurations.</p>
<hr data-start="6420" data-end="6423">
<h1 data-section-id="o93y5i" dir="auto" data-start="6425" data-end="6440">2.9 Interface</h1>
<p dir="auto" data-start="6442" data-end="6559">An <strong data-start="6445" data-end="6458">interface</strong> represents a related group of endpoints that provides a particular capability or aspect of a device.</p>
<p dir="auto" data-start="6561" data-end="6573">For example:</p>
<pre class="overflow-visible! px-0!" data-start="6575" data-end="6802"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Configuration
     |
     +---- Interface 0
     |       |
     |       +---- Endpoint
     |       +---- Endpoint
     |
     +---- Interface 1
             |
             +---- Endpoint
             +---- Endpoint</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p dir="auto" data-start="6804" data-end="6829">A useful mental model is:</p>
<blockquote data-start="6831" data-end="6933">
<p dir="auto" data-start="6833" data-end="6933"><strong data-start="6833" data-end="6933">Interface = a logical grouping of endpoints that represents a particular function or capability.</strong></p>
</blockquote>
<p dir="auto" data-start="6935" data-end="6995">Interfaces are particularly important for USB class drivers.</p>
<hr data-start="6997" data-end="7000">
<h1 data-section-id="1ikvcyy" dir="auto" data-start="7002" data-end="7035">2.10 Example — Composite Device</h1>
<p dir="auto" data-start="7037" data-end="7069">Consider a device that combines:</p>
<ul data-start="7071" data-end="7089">
<li data-section-id="q6m4yt" data-start="7071" data-end="7081">
Keyboard
</li>
<li data-section-id="16w18yx" data-start="7082" data-end="7089">
Mouse
</li>
</ul>
<p dir="auto" data-start="7091" data-end="7137">The architecture could conceptually look like:</p>
<pre class="overflow-visible! px-0!" data-start="7139" data-end="7403"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>USB Device
    |
    +---- Configuration 1
             |
             +---- Interface 0
             |       |
             |       +---- Endpoint
             |
             +---- Interface 1
                     |
                     +---- Endpoint</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p dir="auto" data-start="7405" data-end="7410">Here:</p>
<pre class="overflow-visible! px-0!" data-start="7412" data-end="7494"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Interface 0 → Keyboard functionality
Interface 1 → Mouse functionality</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p dir="auto" data-start="7496" data-end="7576">The host can identify these interfaces and determine how they should be handled.</p>
<hr data-start="7578" data-end="7581">
<h1 data-section-id="r4c91e" dir="auto" data-start="7583" data-end="7609">2.11 Interface vs Device</h1>
<p dir="auto" data-start="7611" data-end="7636">Do not confuse these two.</p>
<h3 data-section-id="gkkov2" dir="auto" data-start="7638" data-end="7648">Device</h3>
<p dir="auto" data-start="7650" data-end="7685">Represents the complete USB device.</p>
<h3 data-section-id="197hqyr" dir="auto" data-start="7687" data-end="7700">Interface</h3>
<p dir="auto" data-start="7702" data-end="7768">Represents one logical aspect/capability of the configured device.</p>
<p dir="auto" data-start="7770" data-end="7782">For example:</p>
<pre class="overflow-visible! px-0!" data-start="7784" data-end="7992"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>                 USB Device
                     |
          +----------+----------+
          |                     |
       Interface 0           Interface 1
       Keyboard                Mouse</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p dir="auto" data-start="7994" data-end="7997">So:</p>
<blockquote data-start="7999" data-end="8048">
<p dir="auto" data-start="8001" data-end="8048"><strong data-start="8001" data-end="8048">One device can contain multiple interfaces.</strong></p>
</blockquote>
<hr data-start="8050" data-end="8053">
<h1 data-section-id="1s09hbu" dir="auto" data-start="8055" data-end="8083">2.12 Interface vs Endpoint</h1>
<p dir="auto" data-start="8085" data-end="8119">Another common interview question.</p>
<p dir="auto" data-start="8121" data-end="8160">An interface is a <strong data-start="8139" data-end="8159">logical grouping</strong>.</p>
<p dir="auto" data-start="8162" data-end="8206">An endpoint is a <strong data-start="8179" data-end="8205">communication endpoint</strong>.</p>
<pre class="overflow-visible! px-0!" data-start="8208" data-end="8310"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Interface
    |
    +---- Endpoint 1
    |
    +---- Endpoint 2
    |
    +---- Endpoint 3</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p dir="auto" data-start="8312" data-end="8315">So:</p>
<blockquote data-start="8317" data-end="8363">
<p dir="auto" data-start="8319" data-end="8363">An interface can contain multiple endpoints.</p>
</blockquote>
<p dir="auto" data-start="8365" data-end="8482">The interface describes the functionality, while endpoints provide the communication channels used by that interface.</p>
<hr data-start="8484" data-end="8487">
<h1 data-section-id="1h1ig8e" dir="auto" data-start="8489" data-end="8517">2.13 Endpoint Architecture</h1>
<p dir="auto" data-start="8519" data-end="8611">An endpoint belongs to a USB device and provides a communication endpoint for data transfer.</p>
<p dir="auto" data-start="8613" data-end="8626">Conceptually:</p>
<pre class="overflow-visible! px-0!" data-start="8628" data-end="8781"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>USB Device
    |
    +---- Interface
             |
             +---- Endpoint 0
             +---- Endpoint 1
             +---- Endpoint 2</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p dir="auto" data-start="8783" data-end="8824">Endpoints have characteristics including:</p>
<ul data-start="8826" data-end="8930">
<li data-section-id="xsrvyg" data-start="8826" data-end="8843">
Endpoint number
</li>
<li data-section-id="1083or1" data-start="8844" data-end="8855">
Direction
</li>
<li data-section-id="11boenv" data-start="8856" data-end="8871">
Transfer type
</li>
<li data-section-id="gwjkj1" data-start="8872" data-end="8893">
Maximum packet size
</li>
<li data-section-id="1i3639p" data-start="8894" data-end="8930">
Other endpoint-specific attributes
</li>
</ul>
<p dir="auto" data-start="8932" data-end="8995">These characteristics are described using endpoint descriptors.</p>
<hr data-start="8997" data-end="9000">
<h1 data-section-id="1cj2073" dir="auto" data-start="9002" data-end="9024">2.14 Endpoint Number</h1>
<p dir="auto" data-start="9026" data-end="9061">An endpoint has an endpoint number.</p>
<p dir="auto" data-start="9063" data-end="9075">For example:</p>
<pre class="overflow-visible! px-0!" data-start="9077" data-end="9132"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Endpoint 0
Endpoint 1
Endpoint 2
Endpoint 3</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p dir="auto" data-start="9134" data-end="9213">Endpoint 0 has special significance because it is the default control endpoint.</p>
<p dir="auto" data-start="9215" data-end="9273">Other endpoint numbers can be used for data communication.</p>
<hr data-start="9275" data-end="9278">
<h1 data-section-id="1bljq0" dir="auto" data-start="9280" data-end="9305">2.15 Endpoint Direction</h1>
<p dir="auto" data-start="9307" data-end="9359">Endpoints can have a direction relative to the host.</p>
<p dir="auto" data-start="9361" data-end="9386">There are two directions:</p>
<pre class="overflow-visible! px-0!" data-start="9388" data-end="9406"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>IN
OUT</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p dir="auto" data-start="9408" data-end="9417">Remember:</p>
<pre class="overflow-visible! px-0!" data-start="9419" data-end="9471"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>IN  = Device → Host

OUT = Host → Device</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p dir="auto" data-start="9473" data-end="9485">For example:</p>
<pre class="overflow-visible! px-0!" data-start="9487" data-end="9545"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Endpoint 1 IN

Device
   |
   | Data
   ↓
Host</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p dir="auto" data-start="9547" data-end="9551">and:</p>
<pre class="overflow-visible! px-0!" data-start="9553" data-end="9612"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Endpoint 2 OUT

Host
   |
   | Data
   ↓
Device</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<hr data-start="9614" data-end="9617">
<h1 data-section-id="1r2rvu0" dir="auto" data-start="9619" data-end="9642">2.16 Endpoint Address</h1>
<p dir="auto" data-start="9644" data-end="9715">USB combines the endpoint number and direction to identify an endpoint.</p>
<p dir="auto" data-start="9717" data-end="9730">Conceptually:</p>
<pre class="overflow-visible! px-0!" data-start="9732" data-end="9830"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Endpoint Address
       |
       +---- Direction
       |
       +---- Endpoint Number</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p dir="auto" data-start="9832" data-end="9881">For example, an endpoint could be represented as:</p>
<pre class="overflow-visible! px-0!" data-start="9883" data-end="9908"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Endpoint 1 IN</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p dir="auto" data-start="9910" data-end="9913">or:</p>
<pre class="overflow-visible! px-0!" data-start="9915" data-end="9941"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Endpoint 2 OUT</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p dir="auto" data-start="9943" data-end="10030">The direction is therefore an important part of identifying the communication endpoint.</p>
<hr data-start="10032" data-end="10035">
<h1 data-section-id="fuf0jq" dir="auto" data-start="10037" data-end="10070">2.17 Why Does Direction Matter?</h1>
<p dir="auto" data-start="10072" data-end="10093">Suppose a device has:</p>
<pre class="overflow-visible! px-0!" data-start="10095" data-end="10135"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Endpoint 1 IN
Endpoint 1 OUT</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p dir="auto" data-start="10137" data-end="10188">These represent different communication directions.</p>
<pre class="overflow-visible! px-0!" data-start="10190" data-end="10229"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Endpoint 1 IN
Device → Host</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<pre class="overflow-visible! px-0!" data-start="10231" data-end="10271"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Endpoint 1 OUT
Host → Device</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p dir="auto" data-start="10273" data-end="10359">Therefore, endpoint number alone is not enough to describe the communication endpoint.</p>
<p dir="auto" data-start="10361" data-end="10379">Direction matters.</p>
<hr data-start="10381" data-end="10384">
<h1 data-section-id="1o3cg80" dir="auto" data-start="10386" data-end="10403">2.18 Endpoint 0</h1>
<p dir="auto" data-start="10405" data-end="10427">Endpoint 0 is special.</p>
<p dir="auto" data-start="10429" data-end="10512">Every USB device has a default control endpoint used for USB control communication.</p>
<p dir="auto" data-start="10514" data-end="10551">It is involved in operations such as:</p>
<ul data-start="10553" data-end="10645">
<li data-section-id="12v3v5d" data-start="10553" data-end="10566">
Enumeration
</li>
<li data-section-id="1kaye1l" data-start="10567" data-end="10588">
Descriptor requests
</li>
<li data-section-id="1rzlx9p" data-start="10589" data-end="10609">
Address assignment
</li>
<li data-section-id="1jdfwuw" data-start="10610" data-end="10625">
Configuration
</li>
<li data-section-id="4bh51t" data-start="10626" data-end="10645">
Standard requests
</li>
</ul>
<p dir="auto" data-start="10647" data-end="10660">Conceptually:</p>
<pre class="overflow-visible! px-0!" data-start="10662" data-end="10725"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Host
 |
 | Control Transfer
 |
Endpoint 0
 |
Device</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p dir="auto" data-start="10727" data-end="10770">During enumeration, Endpoint 0 is critical.</p>
<p dir="auto" data-start="10772" data-end="10880">The host uses it to communicate with the device before normal application-specific endpoints are configured.</p>
<hr data-start="10882" data-end="10885">
<h1 data-section-id="14wkzf6" dir="auto" data-start="10887" data-end="10914">2.19 Default Control Pipe</h1>
<p dir="auto" data-start="10916" data-end="10991">The host communicates with Endpoint 0 through the <strong data-start="10966" data-end="10990">Default Control Pipe</strong>.</p>
<p dir="auto" data-start="10993" data-end="11006">Conceptually:</p>
<pre class="overflow-visible! px-0!" data-start="11008" data-end="11079"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Host
 |
 | Default Control Pipe
 |
Endpoint 0
 |
USB Device</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p dir="auto" data-start="11081" data-end="11128">This is one of the most important pipes in USB.</p>
<p dir="auto" data-start="11130" data-end="11236">It exists for the device's default control communication and is used during enumeration and configuration.</p>
<hr data-start="11238" data-end="11241">
<h1 data-section-id="12wdd6c" dir="auto" data-start="11243" data-end="11254">2.20 Pipe</h1>
<p dir="auto" data-start="11256" data-end="11316">Now we can make the endpoint/pipe relationship more precise.</p>
<p dir="auto" data-start="11318" data-end="11351">An endpoint exists on the device:</p>
<pre class="overflow-visible! px-0!" data-start="11353" data-end="11400"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>USB Device
    |
    +---- Endpoint</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p dir="auto" data-start="11402" data-end="11479">The host creates/uses a logical communication association with that endpoint:</p>
<pre class="overflow-visible! px-0!" data-start="11481" data-end="11530"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Host
 |
 | Pipe
 |
Endpoint
 |
Device</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p dir="auto" data-start="11532" data-end="11542">Therefore:</p>
<pre class="overflow-visible! px-0!" data-start="11544" data-end="11702"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Physical USB Bus
       |
       +---- Logical communication
                  |
                 Pipe
                  |
               Endpoint</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p dir="auto" data-start="11704" data-end="11735">A pipe is not a physical cable.</p>
<hr data-start="11737" data-end="11740">
<h1 data-section-id="726c90" dir="auto" data-start="11742" data-end="11773">2.21 Host View vs Device View</h1>
<p dir="auto" data-start="11775" data-end="11832">This distinction is useful when working with USB drivers.</p>
<h3 data-section-id="1g3zz77" dir="auto" data-start="11834" data-end="11849">Device View</h3>
<p dir="auto" data-start="11851" data-end="11881">The device thinks in terms of:</p>
<pre class="overflow-visible! px-0!" data-start="11883" data-end="11949"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Device
   |
Configuration
   |
Interface
   |
Endpoint</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<h3 data-section-id="1w0z5rf" dir="auto" data-start="11951" data-end="11964">Host View</h3>
<p dir="auto" data-start="11966" data-end="11995">The host software works with:</p>
<pre class="overflow-visible! px-0!" data-start="11997" data-end="12073"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Device
   |
Configuration
   |
Interface
   |
Pipe
   |
Transfer</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p dir="auto" data-start="12075" data-end="12148">The pipe represents the host's logical communication path to an endpoint.</p>
<hr data-start="12150" data-end="12153">
<h1 data-section-id="dznrnk" dir="auto" data-start="12155" data-end="12198">2.22 Putting Device Architecture Together</h1>
<p dir="auto" data-start="12200" data-end="12252">The complete logical hierarchy can be visualized as:</p>
<pre class="overflow-visible! px-0!" data-start="12254" data-end="12700"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>USB Device
    |
    +---- Configuration 1
    |         |
    |         +---- Interface 0
    |         |       |
    |         |       +---- Endpoint 0
    |         |       +---- Endpoint 1 IN
    |         |
    |         +---- Interface 1
    |                 |
    |                 +---- Endpoint 2 IN
    |                 +---- Endpoint 3 OUT
    |
    +---- Configuration 2
              |
              +---- Interface ...</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p dir="auto" data-start="12702" data-end="12753">The host learns this structure through descriptors.</p>
<hr data-start="12755" data-end="12758">
<h1 data-section-id="awk8xe" dir="auto" data-start="12760" data-end="12806">2.23 From Device Architecture to USB Traffic</h1>
<p dir="auto" data-start="12808" data-end="12863">Let's connect the architecture to actual communication.</p>
<p dir="auto" data-start="12865" data-end="12881">Suppose we have:</p>
<pre class="overflow-visible! px-0!" data-start="12883" data-end="12981"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>USB Device
    |
    +---- Interface 0
             |
             +---- Endpoint 1 IN</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p dir="auto" data-start="12983" data-end="13045">The host can communicate with Endpoint 1 using a logical pipe.</p>
<p dir="auto" data-start="13047" data-end="13065">At a higher level:</p>
<pre class="overflow-visible! px-0!" data-start="13067" data-end="13208"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Host Application
       |
       ↓
USB Driver
       |
       ↓
Pipe
       |
       ↓
Endpoint 1 IN
       |
       ↓
USB Device</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p dir="auto" data-start="13210" data-end="13319">When communication actually occurs on the bus, the transfer is broken down into USB transactions and packets.</p>
<p dir="auto" data-start="13321" data-end="13331">Therefore:</p>
<pre class="overflow-visible! px-0!" data-start="13333" data-end="13442"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Application
    ↓
Transfer
    ↓
Pipe
    ↓
Endpoint
    ↓
Transaction
    ↓
Packet
    ↓
USB Bus</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p dir="auto" data-start="13444" data-end="13565">The exact host software architecture can vary by operating system, but this is the important protocol-level mental model.</p>
<hr data-start="13567" data-end="13570">
<h1 data-section-id="1fe2hug" dir="auto" data-start="13572" data-end="13610">2.24 Example — Keyboard Architecture</h1>
<p dir="auto" data-start="13612" data-end="13636">Consider a USB keyboard.</p>
<p dir="auto" data-start="13638" data-end="13685">A simplified logical structure might look like:</p>
<pre class="overflow-visible! px-0!" data-start="13687" data-end="13934"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>USB Keyboard
     |
     +---- Configuration 1
              |
              +---- Interface 0
                       |
                       +---- Endpoint 0
                       |
                       +---- Interrupt IN Endpoint</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p dir="auto" data-start="13936" data-end="14010">The keyboard's input data travels toward the host through the IN endpoint.</p>
<p dir="auto" data-start="14012" data-end="14025">Conceptually:</p>
<pre class="overflow-visible! px-0!" data-start="14027" data-end="14230"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Keyboard
   |
   +---- Interface
            |
            +---- Interrupt IN Endpoint
                       |
                    USB Bus
                       |
                      Host</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p dir="auto" data-start="14232" data-end="14297">The host periodically schedules communication with that endpoint.</p>
<hr data-start="14299" data-end="14302">
<h1 data-section-id="khrrns" dir="auto" data-start="14304" data-end="14341">2.25 Example — Composite USB Device</h1>
<p dir="auto" data-start="14343" data-end="14412">Now consider a device that provides keyboard and mouse functionality.</p>
<pre class="overflow-visible! px-0!" data-start="14414" data-end="14743"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Composite USB Device
        |
        +---- Configuration 1
                 |
                 +---- Interface 0
                 |       |
                 |       +---- Keyboard Endpoint
                 |
                 +---- Interface 1
                         |
                         +---- Mouse Endpoint</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p dir="auto" data-start="14745" data-end="14793">The host can identify the interfaces separately.</p>
<p dir="auto" data-start="14795" data-end="14884">This allows different USB class functionality to coexist within the same physical device.</p>
<hr data-start="14886" data-end="14889">
<h1 data-section-id="nufhno" dir="auto" data-start="14891" data-end="14930">2.26 USB Architecture and Descriptors</h1>
<p dir="auto" data-start="14932" data-end="15000">The host does not magically know the device's internal organization.</p>
<p dir="auto" data-start="15002" data-end="15060">The device communicates its structure through descriptors.</p>
<p dir="auto" data-start="15062" data-end="15075">Conceptually:</p>
<pre class="overflow-visible! px-0!" data-start="15077" data-end="15226"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Device Descriptor
       |
       ↓
Configuration Descriptor
       |
       ↓
Interface Descriptor
       |
       ↓
Endpoint Descriptor</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p dir="auto" data-start="15228" data-end="15301">These descriptors allow the host to build an understanding of the device.</p>
<p dir="auto" data-start="15303" data-end="15315">For example:</p>
<pre class="overflow-visible! px-0!" data-start="15317" data-end="15526"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Host learns:

Device
  └── Configuration 1
        ├── Interface 0
        │     └── Endpoint 1 IN
        │
        └── Interface 1
              ├── Endpoint 2 IN
              └── Endpoint 3 OUT</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p dir="auto" data-start="15528" data-end="15586">Descriptor parsing will be covered in depth in Chapter 10.</p>
<hr data-start="15588" data-end="15591">
<h1 data-section-id="s7bg6b" dir="auto" data-start="15593" data-end="15640">2.27 USB Architecture — Complete Mental Model</h1>
<p dir="auto" data-start="15642" data-end="15683">At this point, we can combine everything:</p>
<pre class="overflow-visible! px-0!" data-start="15685" data-end="17120"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>                              USB HOST
                                 |
                         Host Software
                                 |
                         Host Controller
                                 |
                              USB BUS
                                 |
                +----------------+----------------+
                |                                 |
               HUB                              DEVICE
                |                                 |
       +--------+--------+                 Configuration
       |        |        |                       |
    Device   Device   Device                 Interface
                                                 |
                                      +----------+----------+
                                      |                     |
                                  Endpoint IN          Endpoint OUT
                                      |                     |
                                    Pipe                  Pipe
                                      |                     |
                                  Transfers             Transfers
                                      |                     |
                                 Transactions          Transactions
                                      |                     |
                                    Packets              Packets</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p dir="auto" data-start="17122" data-end="17180">This diagram is the foundation for the rest of the course.</p>
<hr data-start="17182" data-end="17185">
<h1 data-section-id="12knbvl" dir="auto" data-start="17187" data-end="17223">2.28 Important Terminology Summary</h1>
<div dir="auto" class="group TyagGW_tableContainer TyagGW_tableContainerWithTableOfContents"><div tabindex="-1" class="TyagGW_tableWrapper flex flex-col-reverse w-fit">
Term | Meaning
-- | --
Host | Controls communication on the USB bus
Device | USB peripheral connected to the host
Hub | Connects multiple USB devices/segments
Function | Capability provided by a USB device
Configuration | A particular operating configuration of a device
Interface | Logical grouping of endpoints
Endpoint | Logical communication endpoint inside a device
Pipe | Logical communication association between host and endpoint
Endpoint 0 | Default control endpoint
IN | Device → Host
OUT | Host → Device

</div></div>
<hr data-start="17835" data-end="17838">
<h1 data-section-id="wfkx3g" dir="auto" data-start="17840" data-end="17876">2.29 Interview Questions &amp; Answers</h1>
<h2 data-section-id="d2300f" dir="auto" data-start="17878" data-end="17930">Q1. What are the main components of a USB system?</h2>
<h3 data-section-id="igj9sq" dir="auto" data-start="17932" data-end="17942">Answer</h3>
<p dir="auto" data-start="17944" data-end="17986">At a high level, a USB system consists of:</p>
<ul data-start="17988" data-end="18021">
<li data-section-id="1j3rn54" data-start="17988" data-end="17994">
Host
</li>
<li data-section-id="lnvbag" data-start="17995" data-end="18004">
USB bus
</li>
<li data-section-id="1nu3j7n" data-start="18005" data-end="18014">
Devices
</li>
<li data-section-id="1j3rv44" data-start="18015" data-end="18021">
Hubs
</li>
</ul>
<p dir="auto" data-start="18023" data-end="18096">The host controls communication, while devices provide USB functionality.</p>
<hr data-start="18098" data-end="18101">
<h2 data-section-id="rgq57" dir="auto" data-start="18103" data-end="18133">Q2. What is a USB topology?</h2>
<h3 data-section-id="igj9sq" dir="auto" data-start="18135" data-end="18145">Answer</h3>
<p dir="auto" data-start="18147" data-end="18241">USB topology describes how the host, hubs, and devices are physically and logically connected.</p>
<p dir="auto" data-start="18243" data-end="18255">For example:</p>
<pre class="overflow-visible! px-0!" data-start="18257" data-end="18339"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Host
 |
 +---- Hub
        |
        +---- Device
        +---- Device</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p dir="auto" data-start="18341" data-end="18388">USB therefore supports a hierarchical topology.</p>
<hr data-start="18390" data-end="18393">
<h2 data-section-id="1ymyxsu" dir="auto" data-start="18395" data-end="18457">Q3. What is the difference between upstream and downstream?</h2>
<h3 data-section-id="igj9sq" dir="auto" data-start="18459" data-end="18469">Answer</h3>
<p dir="auto" data-start="18471" data-end="18485">For a USB hub:</p>
<p dir="auto" data-start="18487" data-end="18540"><strong data-start="18487" data-end="18499">Upstream</strong> refers to the direction toward the host.</p>
<p dir="auto" data-start="18542" data-end="18625"><strong data-start="18542" data-end="18556">Downstream</strong> refers to the direction away from the host toward connected devices.</p>
<pre class="overflow-visible! px-0!" data-start="18627" data-end="18686"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Host
 ↑
Upstream
 ↑
Hub
 ↓
Downstream
 ↓
Device</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<hr data-start="18688" data-end="18691">
<h2 data-section-id="19yiwiu" dir="auto" data-start="18693" data-end="18723">Q4. What is a USB function?</h2>
<h3 data-section-id="igj9sq" dir="auto" data-start="18725" data-end="18735">Answer</h3>
<p dir="auto" data-start="18737" data-end="18801">A USB function represents a capability provided by a USB device.</p>
<p dir="auto" data-start="18803" data-end="18883">A single physical device can provide multiple functions or logical capabilities.</p>
<hr data-start="18885" data-end="18888">
<h2 data-section-id="11gyewi" dir="auto" data-start="18890" data-end="18944">Q5. Can one USB device contain multiple interfaces?</h2>
<h3 data-section-id="igj9sq" dir="auto" data-start="18946" data-end="18956">Answer</h3>
<p dir="auto" data-start="18958" data-end="18962">Yes.</p>
<p dir="auto" data-start="18964" data-end="19023">A USB device configuration can contain multiple interfaces.</p>
<p dir="auto" data-start="19025" data-end="19037">For example:</p>
<pre class="overflow-visible! px-0!" data-start="19039" data-end="19123"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Device
  |
Configuration
  |
  +---- Interface 0
  |
  +---- Interface 1</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p dir="auto" data-start="19125" data-end="19168">This is commonly seen in composite devices.</p>
<hr data-start="19170" data-end="19173">
<h2 data-section-id="vez3mf" dir="auto" data-start="19175" data-end="19246">Q6. What is the difference between a configuration and an interface?</h2>
<h3 data-section-id="igj9sq" dir="auto" data-start="19248" data-end="19258">Answer</h3>
<p dir="auto" data-start="19260" data-end="19342">A <strong data-start="19262" data-end="19279">configuration</strong> represents a particular operating configuration of the device.</p>
<p dir="auto" data-start="19344" data-end="19422">An <strong data-start="19347" data-end="19360">interface</strong> is a logical grouping of endpoints within that configuration.</p>
<p dir="auto" data-start="19424" data-end="19437">Conceptually:</p>
<pre class="overflow-visible! px-0!" data-start="19439" data-end="19502"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Device
  |
Configuration
  |
Interface
  |
Endpoint</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<hr data-start="19504" data-end="19507">
<h2 data-section-id="1rohj2w" dir="auto" data-start="19509" data-end="19578">Q7. What is the relationship between an interface and an endpoint?</h2>
<h3 data-section-id="igj9sq" dir="auto" data-start="19580" data-end="19590">Answer</h3>
<p dir="auto" data-start="19592" data-end="19690">An interface groups one or more endpoints that are associated with that interface's functionality.</p>
<pre class="overflow-visible! px-0!" data-start="19692" data-end="19772"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Interface
   |
   +---- Endpoint
   +---- Endpoint
   +---- Endpoint</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<hr data-start="19774" data-end="19777">
<h2 data-section-id="ysv1lq" dir="auto" data-start="19779" data-end="19805">Q8. What is Endpoint 0?</h2>
<h3 data-section-id="igj9sq" dir="auto" data-start="19807" data-end="19817">Answer</h3>
<p dir="auto" data-start="19819" data-end="19862">Endpoint 0 is the default control endpoint.</p>
<p dir="auto" data-start="19864" data-end="19926">It is used for important USB control communication, including:</p>
<ul data-start="19928" data-end="20020">
<li data-section-id="12v3v5d" data-start="19928" data-end="19941">
Enumeration
</li>
<li data-section-id="1kaye1l" data-start="19942" data-end="19963">
Descriptor requests
</li>
<li data-section-id="1rzlx9p" data-start="19964" data-end="19984">
Address assignment
</li>
<li data-section-id="1jdfwuw" data-start="19985" data-end="20000">
Configuration
</li>
<li data-section-id="4bh51t" data-start="20001" data-end="20020">
Standard requests
</li>
</ul>
<hr data-start="20022" data-end="20025">
<h2 data-section-id="1txpbth" dir="auto" data-start="20027" data-end="20067">Q9. What is the Default Control Pipe?</h2>
<h3 data-section-id="igj9sq" dir="auto" data-start="20069" data-end="20079">Answer</h3>
<p dir="auto" data-start="20081" data-end="20227">The Default Control Pipe is the logical communication path used by the host to communicate with the device's default control endpoint, Endpoint 0.</p>
<p dir="auto" data-start="20229" data-end="20289">It is essential during enumeration and device configuration.</p>
<hr data-start="20291" data-end="20294">
<h2 data-section-id="1k0upqr" dir="auto" data-start="20296" data-end="20348">Q10. Can Endpoint 0 be used for normal bulk data?</h2>
<h3 data-section-id="igj9sq" dir="auto" data-start="20350" data-end="20360">Answer</h3>
<p dir="auto" data-start="20362" data-end="20439">Endpoint 0 is associated with control transfers and the default control pipe.</p>
<p dir="auto" data-start="20441" data-end="20514">It is not used as a normal bulk, interrupt, or isochronous data endpoint.</p>
<hr data-start="20516" data-end="20519">
<h1 data-section-id="1gp5i2k" dir="auto" data-start="20521" data-end="20560">2.30 Intermediate Interview Questions</h1>
<h2 data-section-id="37pvi5" dir="auto" data-start="20562" data-end="20616">Q11. Can a USB device have multiple configurations?</h2>
<h3 data-section-id="igj9sq" dir="auto" data-start="20618" data-end="20628">Answer</h3>
<p dir="auto" data-start="20630" data-end="20634">Yes.</p>
<p dir="auto" data-start="20636" data-end="20690">The USB architecture supports multiple configurations.</p>
<p dir="auto" data-start="20692" data-end="20763">The host selects the configuration that the device should operate with.</p>
<p dir="auto" data-start="20765" data-end="20871">The selected configuration determines the interfaces and endpoints that are active for that configuration.</p>
<hr data-start="20873" data-end="20876">
<h2 data-section-id="1avyr2j" dir="auto" data-start="20878" data-end="20928">Q12. Can a USB device have multiple interfaces?</h2>
<h3 data-section-id="igj9sq" dir="auto" data-start="20930" data-end="20940">Answer</h3>
<p dir="auto" data-start="20942" data-end="20946">Yes.</p>
<p dir="auto" data-start="20948" data-end="20996">A configuration can contain multiple interfaces.</p>
<p dir="auto" data-start="20998" data-end="21097">This is particularly important for devices that provide multiple logical functions or capabilities.</p>
<hr data-start="21099" data-end="21102">
<h2 data-section-id="1m5guor" dir="auto" data-start="21104" data-end="21153">Q13. Can an interface have multiple endpoints?</h2>
<h3 data-section-id="igj9sq" dir="auto" data-start="21155" data-end="21165">Answer</h3>
<p dir="auto" data-start="21167" data-end="21171">Yes.</p>
<p dir="auto" data-start="21173" data-end="21217">An interface can contain multiple endpoints.</p>
<p dir="auto" data-start="21219" data-end="21231">For example:</p>
<pre class="overflow-visible! px-0!" data-start="21233" data-end="21329"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Interface
   |
   +---- Endpoint 1 IN
   +---- Endpoint 2 OUT
   +---- Endpoint 3 IN</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p dir="auto" data-start="21331" data-end="21386">The exact endpoint configuration depends on the device.</p>
<hr data-start="21388" data-end="21391">
<h2 data-section-id="199cfvg" dir="auto" data-start="21393" data-end="21437">Q14. Why is endpoint direction important?</h2>
<h3 data-section-id="igj9sq" dir="auto" data-start="21439" data-end="21449">Answer</h3>
<p dir="auto" data-start="21451" data-end="21513">USB endpoint communication has direction relative to the host.</p>
<pre class="overflow-visible! px-0!" data-start="21515" data-end="21566"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>IN  = Device → Host
OUT = Host → Device</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p dir="auto" data-start="21568" data-end="21658">Therefore, endpoint number alone does not completely describe the communication direction.</p>
<hr data-start="21660" data-end="21663">
<h2 data-section-id="1pbue8k" dir="auto" data-start="21665" data-end="21705">Q15. Is a pipe a physical connection?</h2>
<h3 data-section-id="igj9sq" dir="auto" data-start="21707" data-end="21717">Answer</h3>
<p dir="auto" data-start="21719" data-end="21722">No.</p>
<p dir="auto" data-start="21724" data-end="21809">A pipe is a logical communication abstraction between the host and a device endpoint.</p>
<p dir="auto" data-start="21811" data-end="21867">The physical communication takes place over the USB bus.</p>
<hr data-start="21869" data-end="21872">
<h2 data-section-id="9ncxbm" dir="auto" data-start="21874" data-end="21933">Q16. How does the host know what endpoints a device has?</h2>
<h3 data-section-id="igj9sq" dir="auto" data-start="21935" data-end="21945">Answer</h3>
<p dir="auto" data-start="21947" data-end="22029">The host obtains information about the device's configuration through descriptors.</p>
<p dir="auto" data-start="22031" data-end="22083">The descriptor hierarchy provides information about:</p>
<pre class="overflow-visible! px-0!" data-start="22085" data-end="22151"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Device
   ↓
Configuration
   ↓
Interface
   ↓
Endpoint</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p dir="auto" data-start="22153" data-end="22234">The host can use this information to understand the device's available endpoints.</p>
<hr data-start="22236" data-end="22239">
<h1 data-section-id="1crwn02" dir="auto" data-start="22241" data-end="22276">2.31 Advanced Interview Questions</h1>
<h2 data-section-id="1p7hkb" dir="auto" data-start="22278" data-end="22366">Q17. Explain the relationship between Device, Configuration, Interface, and Endpoint.</h2>
<h3 data-section-id="igj9sq" dir="auto" data-start="22368" data-end="22378">Answer</h3>
<p dir="auto" data-start="22380" data-end="22432">A USB device can contain one or more configurations.</p>
<p dir="auto" data-start="22434" data-end="22482">A configuration contains one or more interfaces.</p>
<p dir="auto" data-start="22484" data-end="22528">An interface contains one or more endpoints.</p>
<p dir="auto" data-start="22530" data-end="22540">Therefore:</p>
<pre class="overflow-visible! px-0!" data-start="22542" data-end="22608"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Device
   ↓
Configuration
   ↓
Interface
   ↓
Endpoint</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p dir="auto" data-start="22610" data-end="22698">This hierarchy is fundamental to understanding USB descriptors and device configuration.</p>
<hr data-start="22700" data-end="22703">
<h2 data-section-id="1d7t32w" dir="auto" data-start="22705" data-end="22807">Q18. Why does USB use interfaces instead of simply putting all endpoints directly under the device?</h2>
<h3 data-section-id="igj9sq" dir="auto" data-start="22809" data-end="22819">Answer</h3>
<p dir="auto" data-start="22821" data-end="22872">Interfaces provide a logical grouping of endpoints.</p>
<p dir="auto" data-start="22874" data-end="23011">This allows a device to expose multiple related capabilities and allows the host to identify and handle those capabilities independently.</p>
<p dir="auto" data-start="23013" data-end="23025">For example:</p>
<pre class="overflow-visible! px-0!" data-start="23027" data-end="23196"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Device
  |
Configuration
  |
  +---- Keyboard Interface
  |       |
  |       +---- Endpoint
  |
  +---- Mouse Interface
          |
          +---- Endpoint</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<hr data-start="23198" data-end="23201">
<h2 data-section-id="v7v604" dir="auto" data-start="23203" data-end="23278">Q19. What is the difference between an endpoint and an endpoint address?</h2>
<h3 data-section-id="igj9sq" dir="auto" data-start="23280" data-end="23290">Answer</h3>
<p dir="auto" data-start="23292" data-end="23342">An endpoint is the logical communication endpoint.</p>
<p dir="auto" data-start="23344" data-end="23429">The endpoint address identifies the endpoint using its endpoint number and direction.</p>
<p dir="auto" data-start="23431" data-end="23444">Conceptually:</p>
<pre class="overflow-visible! px-0!" data-start="23446" data-end="23544"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Endpoint Address
       |
       +---- Endpoint Number
       |
       +---- Direction</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<hr data-start="23546" data-end="23549">
<h2 data-section-id="js54k5" dir="auto" data-start="23551" data-end="23625">Q20. Why is Endpoint 0 available before the device is fully configured?</h2>
<h3 data-section-id="igj9sq" dir="auto" data-start="23627" data-end="23637">Answer</h3>
<p dir="auto" data-start="23639" data-end="23745">Endpoint 0 is the default control endpoint used for the initial communication between the host and device.</p>
<p dir="auto" data-start="23747" data-end="23867">The host needs a way to communicate with a newly attached device before normal device-specific endpoints are configured.</p>
<p dir="auto" data-start="23869" data-end="23933">Therefore, Endpoint 0 is fundamental to the enumeration process.</p>
<hr data-start="23935" data-end="23938">
<h2 data-section-id="1f2afh" dir="auto" data-start="23940" data-end="24018">Q21. What happens conceptually after the host reads the device descriptors?</h2>
<h3 data-section-id="igj9sq" dir="auto" data-start="24020" data-end="24030">Answer</h3>
<p dir="auto" data-start="24032" data-end="24102">The host learns the device's configuration, interfaces, and endpoints.</p>
<p dir="auto" data-start="24104" data-end="24226">It can then select an appropriate configuration and establish the logical communication paths needed for normal operation.</p>
<p dir="auto" data-start="24228" data-end="24249">A simplified flow is:</p>
<pre class="overflow-visible! px-0!" data-start="24251" data-end="24411"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Device
   ↓
Descriptors
   ↓
Host learns configuration
   ↓
Host selects configuration
   ↓
Interfaces/endpoints become usable
   ↓
Normal transfers</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<hr data-start="24413" data-end="24416">
<h1 data-section-id="nqd15p" dir="auto" data-start="24418" data-end="24459">2.32 Scenario-Based Interview Questions</h1>
<h2 data-section-id="5wta6o" dir="auto" data-start="24461" data-end="24558">Q22. A USB device has two interfaces. Does that mean it must have two physical USB connectors?</h2>
<h3 data-section-id="igj9sq" dir="auto" data-start="24560" data-end="24570">Answer</h3>
<p dir="auto" data-start="24572" data-end="24575">No.</p>
<p dir="auto" data-start="24577" data-end="24615">Interfaces are logical USB structures.</p>
<p dir="auto" data-start="24617" data-end="24715">A single physical USB device and a single physical USB connection can contain multiple interfaces.</p>
<p dir="auto" data-start="24717" data-end="24729">For example:</p>
<pre class="overflow-visible! px-0!" data-start="24731" data-end="24838"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>One Physical USB Device
        |
        +---- Interface 0
        |
        +---- Interface 1</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<hr data-start="24840" data-end="24843">
<h2 data-section-id="1y06xo7" dir="auto" data-start="24845" data-end="24921">Q23. A device has Endpoint 2 IN. Can the host send data to that endpoint?</h2>
<h3 data-section-id="igj9sq" dir="auto" data-start="24923" data-end="24933">Answer</h3>
<p dir="auto" data-start="24935" data-end="24987">The endpoint's direction is IN relative to the host.</p>
<p dir="auto" data-start="24989" data-end="24999">Therefore:</p>
<pre class="overflow-visible! px-0!" data-start="25001" data-end="25041"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Endpoint 2 IN

Device → Host</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p dir="auto" data-start="25043" data-end="25110">The host uses an IN transaction to request data from that endpoint.</p>
<p dir="auto" data-start="25112" data-end="25166">An OUT endpoint would be used for host-to-device data.</p>
<hr data-start="25168" data-end="25171">
<h2 data-section-id="tmmze4" dir="auto" data-start="25173" data-end="25237">Q24. A device has Endpoint 3 OUT. What is the data direction?</h2>
<h3 data-section-id="igj9sq" dir="auto" data-start="25239" data-end="25249">Answer</h3>
<p dir="auto" data-start="25251" data-end="25291">OUT means data moves away from the host.</p>
<p dir="auto" data-start="25293" data-end="25303">Therefore:</p>
<pre class="overflow-visible! px-0!" data-start="25305" data-end="25330"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Host → Device</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p dir="auto" data-start="25332" data-end="25366">The host sends data to Endpoint 3.</p>
<hr data-start="25368" data-end="25371">
<h2 data-section-id="f9h4sn" dir="auto" data-start="25373" data-end="25440">Q25. During enumeration, which endpoint is especially important?</h2>
<h3 data-section-id="igj9sq" dir="auto" data-start="25442" data-end="25452">Answer</h3>
<p dir="auto" data-start="25454" data-end="25469"><strong data-start="25454" data-end="25468">Endpoint 0</strong>.</p>
<p dir="auto" data-start="25471" data-end="25625">The default control endpoint is used for the control communication required during enumeration, including descriptor requests and other standard requests.</p>
<hr data-start="25627" data-end="25630">
<h1 data-section-id="ve7bne" dir="auto" data-start="25632" data-end="25661">2.33 Common Interview Traps</h1>
<h3 data-section-id="1rpid9e" dir="auto" data-start="25663" data-end="25715">❌ Trap 1 — "A USB device has only one endpoint."</h3>
<p dir="auto" data-start="25717" data-end="25727">Incorrect.</p>
<p dir="auto" data-start="25729" data-end="25772">A USB device can expose multiple endpoints.</p>
<hr data-start="25774" data-end="25777">
<h3 data-section-id="7oxrko" dir="auto" data-start="25779" data-end="25836">❌ Trap 2 — "An interface is the same as an endpoint."</h3>
<p dir="auto" data-start="25838" data-end="25848">Incorrect.</p>
<p dir="auto" data-start="25850" data-end="25898">An interface is a logical grouping of endpoints.</p>
<pre class="overflow-visible! px-0!" data-start="25900" data-end="25962"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Interface
   |
   +---- Endpoint
   +---- Endpoint</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<hr data-start="25964" data-end="25967">
<h3 data-section-id="1wv2gqt" dir="auto" data-start="25969" data-end="26022">❌ Trap 3 — "A pipe is a physical USB connection."</h3>
<p dir="auto" data-start="26024" data-end="26034">Incorrect.</p>
<p dir="auto" data-start="26036" data-end="26082">A pipe is a logical communication abstraction.</p>
<hr data-start="26084" data-end="26087">
<h3 data-section-id="1ngyl2e" dir="auto" data-start="26089" data-end="26135">❌ Trap 4 — "IN means the host sends data."</h3>
<p dir="auto" data-start="26137" data-end="26147">Incorrect.</p>
<p dir="auto" data-start="26149" data-end="26195">USB direction is defined relative to the host:</p>
<pre class="overflow-visible! px-0!" data-start="26197" data-end="26248"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>IN  = Device → Host
OUT = Host → Device</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<hr data-start="26250" data-end="26253">
<h3 data-section-id="1chol7f" dir="auto" data-start="26255" data-end="26313">❌ Trap 5 — "Endpoint 0 is just another data endpoint."</h3>
<p dir="auto" data-start="26315" data-end="26325">Incorrect.</p>
<p dir="auto" data-start="26327" data-end="26436">Endpoint 0 is the default control endpoint and plays a critical role in enumeration and device configuration.</p>
<hr data-start="26438" data-end="26441">
<h3 data-section-id="8htsgv" dir="auto" data-start="26443" data-end="26512">❌ Trap 6 — "One physical USB device can have only one interface."</h3>
<p dir="auto" data-start="26514" data-end="26524">Incorrect.</p>
<p dir="auto" data-start="26526" data-end="26585">A USB device configuration can contain multiple interfaces.</p>
<p dir="auto" data-start="26587" data-end="26638">This is especially important for composite devices.</p>
<hr data-start="26640" data-end="26643">
<h1 data-section-id="1ahke79" dir="auto" data-start="26645" data-end="26672">2.34 Chapter 2 Quick Test</h1>
<p dir="auto" data-start="26674" data-end="26715">Try answering these without looking back.</p>
<ol data-start="26717" data-end="27317">
<li data-section-id="iyxzs8" data-start="26717" data-end="26741">
What is USB topology?
</li>
<li data-section-id="1d3vpf2" data-start="26742" data-end="26800">
What is the difference between upstream and downstream?
</li>
<li data-section-id="1ccpea8" data-start="26801" data-end="26827">
What is a USB function?
</li>
<li data-section-id="17jnhmp" data-start="26828" data-end="26855">
What is a configuration?
</li>
<li data-section-id="1hknbtn" data-start="26856" data-end="26880">
What is an interface?
</li>
<li data-section-id="12q3q72" data-start="26881" data-end="26904">
What is an endpoint?
</li>
<li data-section-id="18sxg7y" data-start="26905" data-end="26953">
Can one interface contain multiple endpoints?
</li>
<li data-section-id="1jklyoa" data-start="26954" data-end="27000">
Can one device contain multiple interfaces?
</li>
<li data-section-id="1ezgxda" data-start="27001" data-end="27023">
What is Endpoint 0?
</li>
<li data-section-id="p1shvg" data-start="27024" data-end="27061">
What is the Default Control Pipe?
</li>
<li data-section-id="1hxsqwz" data-start="27062" data-end="27084">
What does IN mean?
</li>
<li data-section-id="1vip6i1" data-start="27085" data-end="27108">
What does OUT mean?
</li>
<li data-section-id="1s7ftss" data-start="27109" data-end="27141">
What is an endpoint address?
</li>
<li data-section-id="n74ki4" data-start="27142" data-end="27161">
What is a pipe?
</li>
<li data-section-id="wr02to" data-start="27162" data-end="27196">
Is a pipe physical or logical?
</li>
<li data-section-id="1it4q77" data-start="27197" data-end="27252">
How does the host learn about a device's endpoints?
</li>
<li data-section-id="1bdk4e9" data-start="27253" data-end="27304">
Why is Endpoint 0 important during enumeration?
</li>
<li data-section-id="yksgv3" data-start="27305" data-end="27317">
Explain:
</li>
</ol>
<pre class="overflow-visible! px-0!" data-start="27319" data-end="27376"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Device → Configuration → Interface → Endpoint</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<ol start="19" data-start="27378" data-end="27390">
<li data-section-id="ks8rku" data-start="27378" data-end="27390">
Explain:
</li>
</ol>
<pre class="overflow-visible! px-0!" data-start="27392" data-end="27426"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Host → Pipe → Endpoint</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<ol start="20" data-start="27428" data-end="27492">
<li data-section-id="10pqf0p" data-start="27428" data-end="27492">
Explain the difference between an interface and an endpoint.
</li>
</ol>
<hr data-start="27494" data-end="27497">
<h1 data-section-id="egomj6" dir="auto" data-start="27499" data-end="27531">2.35 Chapter 2 — Key Takeaways</h1>
<p dir="auto" data-start="27533" data-end="27580">The most important architecture to remember is:</p>
<pre class="overflow-visible! px-0!" data-start="27582" data-end="27739"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>USB Device
    |
    +---- Configuration
             |
             +---- Interface
                      |
                      +---- Endpoint</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p dir="auto" data-start="27741" data-end="27778">The host-side communication model is:</p>
<pre class="overflow-visible! px-0!" data-start="27780" data-end="27830"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Host
  |
 Pipe
  |
Endpoint
  |
Device</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p dir="auto" data-start="27832" data-end="27855">Remember the direction:</p>
<pre class="overflow-visible! px-0!" data-start="27857" data-end="27908"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>IN  = Device → Host
OUT = Host → Device</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p dir="auto" data-start="27910" data-end="27950">Remember the special role of Endpoint 0:</p>
<pre class="overflow-visible! px-0!" data-start="27952" data-end="28149"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Endpoint 0
     |
     +---- Default Control Pipe
     |
     +---- Enumeration
     |
     +---- Descriptor Requests
     |
     +---- Standard Requests
     |
     +---- Configuration</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p dir="auto" data-start="28151" data-end="28189">And remember the overall relationship:</p>
<pre class="overflow-visible! px-0!" data-start="28191" data-end="28510"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>                    USB DEVICE
                        |
                  CONFIGURATION
                        |
                    INTERFACE
                        |
                    ENDPOINT
                        ↑
                       PIPE
                        ↑
                       HOST</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<hr data-start="28512" data-end="28515">
<h1 data-section-id="v9onfm" dir="auto" data-start="28517" data-end="28550">🎯 Chapter 2 Final Mental Model</h1>
<p dir="auto" data-start="28552" data-end="28645">If you can explain this diagram in your own words, you have understood the core architecture:</p>
<pre class="overflow-visible! px-0!" data-start="28647" data-end="30100"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>                              USB HOST
                                 |
                         Host Software
                                 |
                              Pipes
                                 |
                         Host Controller
                                 |
                              USB BUS
                                 |
                 +---------------+---------------+
                 |                               |
                HUB                            DEVICE
                 |                               |
        +--------+--------+              Configuration
        |        |        |                     |
     Device   Device   Device               Interface
                                               |
                                      +--------+--------+
                                      |                 |
                                  Endpoint IN      Endpoint OUT
                                      |                 |
                                    Pipe              Pipe
                                      |                 |
                                  Transfers         Transfers
                                      |                 |
                                 Transactions      Transactions
                                      |                 |
                                    Packets           Packets</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<blockquote data-start="30102" data-end="30387">
<p dir="auto" data-start="30104" data-end="30387"><strong data-start="30104" data-end="30118">Core idea:</strong> The USB device exposes its functionality through <strong data-start="30168" data-end="30213">configurations, interfaces, and endpoints</strong>. The host communicates with those endpoints through <strong data-start="30266" data-end="30283">logical pipes</strong>, while the actual communication occurs on the USB bus through <strong data-start="30346" data-end="30386">transfers, transactions, and packets</strong>.</p>
</blockquote>
<hr data-start="30389" data-end="30392">
<h2 data-section-id="1rbz4va" dir="auto" data-start="30394" data-end="30412">🚀 Next Chapter</h2>
<p dir="auto" data-start="30414" data-end="30472"><strong data-start="30414" data-end="30472">Chapter 3 — USB Endpoints, Pipes &amp; Communication Model</strong></p>
<p dir="auto" data-start="30474" data-end="30497">We will go deeper into:</p>
<ul data-start="30499" data-end="30829" data-is-only-node="">
<li data-section-id="1dwvh17" data-start="30499" data-end="30517">
Endpoint numbers
</li>
<li data-section-id="1xvkdqj" data-start="30518" data-end="30538">
Endpoint addresses
</li>
<li data-section-id="em8i7c" data-start="30539" data-end="30566">
IN/OUT endpoint direction
</li>
<li data-section-id="vq18lc" data-start="30567" data-end="30583">
Endpoint types
</li>
<li data-section-id="1oew49r" data-start="30584" data-end="30603">
Control endpoints
</li>
<li data-section-id="1vxrb54" data-start="30604" data-end="30620">
Bulk endpoints
</li>
<li data-section-id="1qlpscf" data-start="30621" data-end="30642">
Interrupt endpoints
</li>
<li data-section-id="1dckq9o" data-start="30643" data-end="30666">
Isochronous endpoints
</li>
<li data-section-id="gwjkj1" data-start="30667" data-end="30688">
Maximum packet size
</li>
<li data-section-id="13eo297" data-start="30689" data-end="30711">
Endpoint descriptors
</li>
<li data-section-id="1ko5vuw" data-start="30712" data-end="30734">
Default Control Pipe
</li>
<li data-section-id="getjhj" data-start="30735" data-end="30754">
Endpoint behavior
</li>
<li data-section-id="17qik31" data-start="30755" data-end="30789">
Endpoint-related protocol traces
</li>
<li data-section-id="1b410f5" data-start="30790" data-end="30829">
Advanced endpoint interview scenarios</li></ul><!--EndFragment-->
</body>
</html>