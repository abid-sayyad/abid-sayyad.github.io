---
layout: category-post
title:  "Building Nia (W.I.P)"
date:   2026-06-20
categories: writing
---
# Building Nia

## Hey there Wanderer

<img src="{{ site.baseurl }}/assets/nia/nia_at_ossi.jpeg" width="400" class="block mx-auto">

I’ve finally wrapped up the first prototype (well, okay, not the first technically) for the Nia pendant, and I demoed it at Open Source Summit India in Mumbai this week.

This was a first for me and it was pretty fun. I used to watch all these videos on YouTube from BitLuni and everyone, of them making badges for conferences and summits. I wanted to do something of that sorts myself and I finally got to do it.
Honestly, building a hardware badge from scratch and talking to people who genuinely connected with it was something special. I feel like we need more badge-hacking and maker energy at conferences like these, especially in India.

Let’s get into the build 🤘.

## The inspiration
A year ago, I came across a video by mitxela showcasing his fluid simulation pendant. It immediately caught my attention, and I knew I wanted to build something similar of my own, from scratch.

I started with the physics. To get a solid grasp on the mechanics, specifically, understanding what moves and what stays static within the simulation frame. This process was immensely helped by the Euler motion videos from the 10 Minutes Physics YouTube channel, which I definitely recommend checking out.

<img src="{{ site.baseurl }}/assets/nia/nia.jpg" class="block mx-auto">

Next up was choosing the hardware. I had been using pi pico alot and had a couple of them lying around, hence I chose RP2354. While pi pico is all powerful and comfy, I feel like STM MCUs would be a nicer fit. I might switch to STM in a later version.

To support it, I built around the BMA400 accelerometer, a TPS3839A09DQNR supply voltage supervisor, a TPS7A0215PDQNR low-dropout (LDO) regulator, and an MCP73832-2-MC to handle the rechargeable cell. The I used is LiR2450. One can switch to CR2450 too (the non rechargable version), but then it needs cell replacemented often.

Now that the hardware lineup was sorted, I looked for fluid dynamics resources that would guided my research. 10 Minute Physics was a huge help; his videos on Euler fluid simulation and FLIP simulations are self-explanatory and more than enough to get your bearings. Even so, I also took some time to dig into Robert Bridson’s classic work on fluid simulation.

I definitely recommend going through 10 Minutes Physics tutorials and JavaScript code while trying your hand at it. He’s done an incredible job with both.

## Getting started or are we?

<span style="color: #e61313; opacity: 0.6;">**BEFORE MOVING AHEAD DECIDE ON A KiCAD VERSION IF YOU HAVEN'T ALREADY!!**</span>

Now that all the parts were handy it was time to dive into the schematics. I needed to figure out how to pull off the charlieplexing and build a prototype to have a look at it in action. While Googling hepled with surface level knowledge, I found mitxela's video more than sufficient for getting a better understanding. Once you understand how Charliplexing works, it feels like a superpower.

Charliplexing, cleverly uses the high, low and tristate states of the GPIO for operating the LEDs. Along with this having the LEDs arranged in a specifc order give you control over $$n(n-1)$$ LEDs (where $$n$$ = num(GPIO)). Having introed to charliplexing I started wiring a simple matrix. Which I later soldered into a prototype to test out the idea with pi pico.

I ordered a batch of LEDs to test things out. While the initial assembly wasn't too tricky, making a proper schematic before permanently soldering anything to the board was an absolute lifesaver (and a non-negotiable step). I say this as routing the charliplexed matrix can be a little overwhelming if you are trying it for the first time (like me).

For this prototype, I wired up a 8x8 matrix which, naturally, started with designing the schematic to drive it.

<img src="{{ site.baseurl }}/assets/nia/simpler_layout.png" class="block mx-auto">

This relatively simple design gives you a solid feel for charlieplexing without drowning in complex wiring. In a world where we are always looking for an extra GPIO, being able to drive an exponential number of LEDs over just $$ n $$ GPIO pins genuinely feels rewarding.  

Of course, it comes with its own trade-offs. A matrix this big eats into your RAM, and that directly decides which microcontroller you can get away with. The first place I looked was the LED state itself. With charlieplexing, $n$ GPIO pins drive $n(n-1)$ LEDs, and since my LEDs are monochrome with no brightness control, each one only needs a single bit. So keeping track of the current state costs

$$\frac{n(n-1)}{8} \text{ bytes}$$

I doubled that for a framebuffer, so I could scan the display out of one buffer while writing the next frame into the other. For my 16 pins driving 240 LEDs, that works out to

$$2 \times \left(\frac{16(16-1)}{8}\right) = 60 \text{ bytes}$$

Sixty bytes is nothing, and honestly that is the interesting part. Brightness and colour would scale this up, greyscale means one bitplane per bit of depth and colour multiplies that by three, but even 4-bit greyscale across 240 LEDs is only 120 bytes per buffer, and full 24-bit colour is 720. If the framebuffer were the whole story, I could have run this on almost any 8-bit part lying around in my drawer.

The real cost is the simulation sitting behind the display. Before I show you what I actually did, let me work out what a proper one would have cost me.

### The theoretical floor for a real fluid solver

If you want fluid that is actually incompressible, FLIP is the way to go. Particles carry the motion and a grid enforces the physics. The grid is staggered, also called a MAC grid, which means the velocities don't sit at the cell centres. The horizontal velocity lives on the vertical face between two side-by-side cells, and the vertical velocity lives on the horizontal face between two stacked cells. Each velocity is shared by exactly the two cells it moves fluid between, and that is what turns the divergence of a cell into a simple difference of four stored values.

It is worth being precise about how this gets laid out, because it isn't what the geometry suggests. A grid of $N$ cells per axis has $N+1$ faces per axis, so you'd expect the velocity arrays to be sized differently from the pressure array. The JavaScript code from 10 Minutes Physics doesn't do that. It allocates every grid array at the same length and absorbs the extra face by adding one to each dimension:

$$f_{NumX} = \left\lfloor \frac{w}{h} \right\rfloor + 1, \qquad f_{NumY} = \left\lfloor \frac{h_t}{h} \right\rfloor + 1, \qquad f_{NumCells} = f_{NumX} \cdot f_{NumY}$$

The staggering then lives entirely in the indexing. For cell $(i,j)$ at index $i \cdot n + j$, the value `u[i*n + j]` is the velocity on that cell's left face and `v[i*n + j]` is the velocity on its bottom face, so the right face is just the next index along and the top face is the next index up. Divergence falls out as

$$\nabla \cdot \mathbf{u} = u_{i+1,j} - u_{i,j} + v_{i,j+1} - v_{i,j}$$

For a display 16 cells across, that gives $f_{NumX} = f_{NumY} = 17$ and $f_{NumCells} = 289$. Sizing every array the same wastes a little memory on the unused corner, but it kills off a whole category of indexing bugs. On a part with no debugger attached, I'd take that trade every time.

Now let me count how many of those arrays a single step needs. Particle velocities get splatted onto the faces, so you need u and v plus a matching pair of weight accumulators, du and dv, to normalise by. The face velocities have to be copied into prevU and prevV before the pressure solve, because the transfer back to the particles blends the grid velocity against the particle's own velocity plus the grid's change, and you can't work out that change without the original. The solve needs pressure p and a static mask s marking solid cells, the transfer needs cellType to tell fluid from air from solid, and drift compensation needs particleDensity per cell. That is ten arrays, all at $f_{NumCells}$, four bytes each:

| Array | Count | Bytes |
|:---|:---|---:|
| u, v | 289 each | 2,312 |
| du, dv | 289 each | 2,312 |
| prevU, prevV | 289 each | 2,312 |
| p | 289 | 1,156 |
| s | 289 | 1,156 |
| cellType | 289 | 1,156 |
| particleDensity | 289 | 1,156 |

$$10 \times 289 \times 4 = 11{,}560 \text{ bytes} \approx 11.3 \text{ KB}$$

His code also carries a cellColor array at three floats per cell, another 3,468 bytes, which a monochrome matrix like mine can drop outright.

Then the particles. He seeds them on a hexagonal lattice with a radius of $0.3h$, column spacing $dx = 2r$ and row spacing $dy = \frac{\sqrt{3}}{2}dx$, which packs

$$\frac{1}{dx \cdot dy} = \frac{1}{0.6h \times 0.5196h} \approx 3.21 \text{ particles per cell}$$

A circular display of diameter 16 covers $\pi \cdot 8^2 \approx 201$ cells, so filling it takes about 645 particles. Each one holds a position and a velocity as floats:

$$645 \times 4 \times 4 = 10{,}320 \text{ bytes} \approx 10.1 \text{ KB}$$

Particles also have to be pushed apart so they don't pile into each other, and checking every pair at that count is $\binom{645}{2} = 207{,}690$ tests per iteration, run twice per step. So you build a spatial hash instead. This is the bit that surprised me: the hash doesn't reuse the fluid grid, it runs on its own much finer spacing of $2.2r$, which at $r = 0.3h$ works out to $0.66h$, giving

$$p_{NumX} = \left\lfloor \frac{16h}{0.66h} \right\rfloor + 1 = 25, \qquad p_{NumCells} = 25^2 = 625$$

It needs a count per hash cell, a prefix sum with a guard entry, and one particle index per particle:

$$625 \times 4 + 626 \times 4 + 645 \times 4 = 2500 + 2504 + 2580 = 7584 \text{ bytes} \approx 7.4 \text{ KB}$$

Throw in the lookup tables mapping grid positions to LEDs, roughly 432 bytes for the pin pairs and 512 for the reverse map, plus the 60 byte framebuffer, and a direct port lands at

$$11{,}560 + 10{,}320 + 7{,}584 + 944 + 60 = 30{,}468 \text{ bytes} \approx 29.8 \text{ KB}$$

You can trim that without touching the algorithm. s and cellType only ever hold a handful of distinct values, so they drop to single bytes and save 1,734. The hash counts and indices all fit in 16 bits at this scale, saving another 3,792. That brings it down to about 24 KB, and that is the real floor. Everything left is something the solver genuinely reads or writes every frame.

### What I actually used

My implementation does none of that. There are no face velocities, so there is no staggered grid to size in the first place. The particles are just a flat structure of parallel arrays:

```c
#define MAX_PARTS 120
typedef struct {
    float px[MAX_PARTS], py[MAX_PARTS];
    float vx[MAX_PARTS], vy[MAX_PARTS];
    int n;
} FluidSim;
```

$$4 \times 120 \times 4 + 4 = 1924 \text{ bytes}$$

Behind it sits exactly one grid array, and it isn't a pressure field. It is just a count of how many particles are sitting in each cell:

```c
static int cellCnt[GH][GW];
```

$$16 \times 16 \times 4 = 1024 \text{ bytes}$$

Pressure comes out of reading the four neighbouring counts and nudging the velocity away from whichever side is more crowded. It isn't solved, it is sampled. So there is no pressure array, no weight accumulators, no saved previous velocities, no cell type array and no solid mask. Collisions move particles directly instead of transferring through the grid, so the entire back half of the FLIP cycle disappears and takes its memory with it. At 120 particles the naive pairwise check is only $\binom{120}{2} = 7140$ tests per substep, cheap enough that the spatial hash isn't worth its 7.4 KB either.

$$1924 + 1024 = 2948 \text{ bytes} \approx 2.9 \text{ KB}$$

Add the single unpacked framebuffer at 256 bytes and the handful of shared variables for the accelerometer and mode state, and the simulation side comes to 3,249 bytes. The complete firmware commits 11,288 bytes once you count both core stacks, the heap reserve and the SDK's own static data. On an RP2350 with 520 KB of SRAM that is 2.1 percent, roughly ten times cheaper than the floor above, with plenty of headroom left to have done it properly if I had wanted to.

### How this scales

Every term scales with the area of the display, so the diameter gets squared throughout. Running the same formulas at a diameter of 32 gives $f_{NumCells} = 33^2 = 1089$ for 43,560 bytes of grid, about 2,581 particles for 41,296 bytes, and a hash grid of $49^2 = 2401$ cells for 29,536 bytes. That is roughly 112 KB before a single LED has been lit, just under four times the diameter-16 figure, which is what you'd expect. The framebuffer quadruples too, from 60 bytes to 240, which is still nothing. Moral of the story, pick your solver before you pick your microcontroller.

That was quite a detour, now coming back to the schematic and charliplexing.
I later upgraded to the desing from mitxela's video. It helped me make soldering easier. I was able to visualize the routes better for soldering it on a PCB.

<img src="{{ site.baseurl }}/assets/nia/proto_schematic.png" class="block mx-auto">

At first glance, the schematic looks totally convoluted and messy, but it’s actually pretty simple, you just have to know what patterns to look for.

As a good friend of mine once told me, "90% of engineering is identifying patterns. The rest is Googling" I have to agree with him. Once you zoom in and look closely at the repeating structures, you start to see how it all clicks together:

<img src="{{ site.baseurl }}/assets/nia/repeating_segment.png" class="block mx-auto">

From there, you just need to replicate that single building block and wire the segments together to build out the full charlieplexed schematic. When I first started, I thought it would be way harder to wrap my head around. Honestly, it just took a bit of time and practice. I just had to dive in and start building it. And sure enough, once I got rolling, everything started clicking into place piece by piece.

If you're tackling this yourself, I'd recommend starting with a smaller grid, like a 4x3 or 5x3 to get your bearings. Once you're comfortable with the pattern, scaling it up by stacking those atomic pieces together is a breeze.

## Dilly Dallying (Prototyping)

Next came handwiring the prototype, which was surprisingly fun. I initially ordered a spool of 0.1mm enamel-coated copper wire (the best decision ever), until I promptly lost it somewhere in my living room the next day, lol.

Scrambling for a backup, I grabbed some single-core aluminum wire I had lying around, stripped off the insulation, and got to work. Even with a simpler schematic, the wiring was a bit tricky-firstly because of the wire thickness, and secondly because of the dense matrix. I couldn't do anything about the lost copper wire (trust me, I looked everywhere), but I could adapt. (I later found out I kept it in a soldering wire box, hallucinating it as spool of solder wire).

This is where KiCad came in super handy, especially the route/path highlighter tool: <img src="{{ site.baseurl }}/assets/nia/route_select.png">

That tool was a lifesaver for viewing the schematic in a more layer-by-layer approach, letting me tackle one GPIO string at a time. The process was slow, but honestly, pretty relaxing. I started by cutting and stripping the wire into pre-cut strands, getting everything ready to go. Then came the best part: the actual soldering.

<img src="{{ site.baseurl }}/assets/nia/high_solder_fumes.jpg" width="200" class="block mx-auto">

I totally miscalculated how many LEDs I’d need from the start. Once my first set of white LEDs ran out, I had to bring in some green ones I had lying around. Honestly, the mixed colors ended up looking pretty decent for proving out the concept atleast!

One big lesson learned here: use softer, thinner wire. These single-core wires were way too stiff, which later caused a ton of issues by putting unnecessary stress on the solder joints. If you're building something similar, save yourself the headache and use softer wire. Ideally go with enamel-coated copper wire (FTW).

I wasn't entirely sure how the finished prototype would turn out, but as the matrix came together, it started looking surprisingly cool. It’s definitely not my cleanest soldering job ever, but it gets the job done. Through the whole process, that KiCad route-highlighter tool was an absolute lifesaver.

<img src="{{ site.baseurl }}/assets/nia/route_selected_schematic.png" width="500" class="block mx-auto">

Here's a look at the soldering work.

I started by running bare wires diagonally in one direction across the board. Once those were in place, I added segmented, stripped wires running in the opposite direction to complete the grid. To make sure the spacing was right, I first sized and pre-bent the segments directly on the PCB with just the LEDs soldered in.

<img src="{{ site.baseurl }}/assets/nia/proto_soldering_1.jpg" width="400" class="block mx-auto">

I kept the bottommost wire layer completely bare, which allowed me to use the insulated rubber coating on the upper wires to prevent shorts where they crossed. Again, going with thin, enamel-coated copper wire from the start would have been a much better choice!

<img src="{{ site.baseurl }}/assets/nia/proto_soldering_2.jpg" width="400" class="block mx-auto">

Here's how the final soldering turned out.

Initially, I added 330 Ω current-limiting resistors to keep the LEDs safe. However, because I was multiplexing them at high switching speeds, the duty cycle per LED was so short that they couldn't draw enough average current. Most of the LEDs ended up being way too dim to see, and a few didn't even turn on at all. I ultimately pulled the resistors off completely to get the brightness back.

<img src="{{ site.baseurl }}/assets/nia/proto_soldering_3.jpg" width="400" class="block mx-auto">

Here's a demo video from one of the sanity tests I ran, mostly just to verify that all the LEDs actually worked and that I hadn't fried anything during soldering:

<div class="side-by-side">
  <img src="{{ site.baseurl }}/assets/nia/charli_proto_single_leds.gif" alt="Charlieplexed prototype lighting up the LEDs one at a time">
  <img src="{{ site.baseurl }}/assets/nia/charliplex_proto_all_leds.gif" alt="Charlieplexed prototype lighting up all the LEDs">
</div>

The video on the left is where I started wandering off track. Looking at the LEDs I felt like I should work on making them react to music. This would then leave us with another unfinished project (classic engineer-o-vitus).

## Scheming... (KiCAD, I choose you!)

This was my very first PCB design (at this complexity). I started with the schematic in the schematic designer. Step one was putting down a 16x16 grid. This step was fairly simple thanks to iterative practice.

I took the grid schematic I made earlier as a base and started fitting the LEDs into a 30mm diameter circle. I took the exact number of LEDs from mitxela's trial and error experiment of the max LEDs that can sit in that area. The number is 216 LEDs. Now, placing the LEDs on the PCB and arranging them was scary at first. The main concern was how to route them. To be very honest, the trick was to just start, placing the 1st, 2nd, 3rd, and so on LEDs. They eventually started making sense. I could see the routes.

<img src="{{ site.baseurl }}/assets/nia/charlieplex_routing.jpeg" width="500" class="block mx-auto">

The image above depicts what I started with. I later had to do a lot of modifications to this layer. This was due to the fact that I hadn't considered the bottom layer. Having the main control circuitry on the bottom layer changes everything. The placement of the MCU and the supporting ICs makes you move the vias and routes accordingly.

Here are some images to show what I mean by that.
<div class="side-by-side">
<img src="{{ site.baseurl }}/assets/nia/F_l1_cu.png" width="500" class="block mx-auto">

<img src="{{ site.baseurl }}/assets/nia/l3_cu.png" width="500" class="block mx-auto">

<img src="{{ site.baseurl }}/assets/nia/B_cu.png" width="500" class="block mx-auto">
</div>

The strategy I used was to make the F.cu first with the charlieplex and then work on the B.cu separately on the same sheet. Creating a circle of the desired dimensions helps keep things in place. Once I was done with the F.cu and the B.cu, I overlapped the two circuits and started moving things around. It was a tedious job and hella tiring, but it was fun in itself. It is like playing one of those game ads that pop up while you are scrolling social media.

Wiring each component was fairly simple as the application schematics from the datasheet did all the work. I just had to refer and replicate the connections my way. One of the greatest documents I referred to was the RP2350 Design document created by the Raspberry team. It had everything from power electronics to peripherals in one document. They also tell you the parts they used. Another great help was the RP2350 datasheet. It has key information for layer-wise copper pour. The only thing I had to do was update the footprint of the MCU.

<div class="side-by-side">
<img src="{{ site.baseurl }}/assets/nia/rp2354A.png" width="500" class="block mx-auto">
<img src="{{ site.baseurl }}/assets/nia/RP2354A_footprint_updated.png" width="500" class="block mx-auto">
</div>

The image on the left is the original RP2350 footprint, while on the right is the one I modified.

After this I did what any monkey with a hammer in his hands would do: BANG! BANG! BANG! I skidaddled with the PCB layout and fired up a V1. Added some graphics to the PCB and ordered it from JLC. The PCB and the components (from DigiKey) arrived in a week.

## PCB Assembly!

Now that all the pieces for a soldered PCB were here, it was time to solder them onto the PCB. I acted a little foolish and added all the components in a 0402 packaging. This could have been avoided, but it later hit me that I can use the remaining real estate for adding upgrades.

<figure class="step">
  <img src="{{ site.baseurl }}/assets/nia/assembling_led_face.gif" alt="Placing LEDs on the front of the PCB with tweezers">
  <figcaption>Placing the LEDs on the front face, one at a time.</figcaption>
</figure>

<figure class="step">
  <img src="{{ site.baseurl }}/assets/nia/hand_soldering_v1.gif" alt="Hand-soldering components onto the V1 board">
  <figcaption>Hand-soldering the rest of the components onto V1.</figcaption>
</figure>

<figure class="step">
  <img src="{{ site.baseurl }}/assets/nia/soldering_job_finish_cleaning.gif" alt="Scrubbing flux off the finished board with a toothbrush">
  <figcaption>Scrubbing the leftover flux off the finished board.</figcaption>
</figure>

After this, I wired the SWD, flashed another Pico with picodebugger for flashing and debugging, and was ready to go. I started with trying to light up individual LEDs using register writes. It worked, but instead of individuals, the whole row lit up. Turns out I mismatched row and column for three pairs. Fixed, and I had it all set up to be tested with functional code.

I wrote up a test code to cycle through the LUT and light up each LED to see if they all were fine. I had two modes: sequentially individuals and all at once (not really, it is just the Persistence of Vision causing the effect).

I flashed it and powered up the Pi. Nothing worked. It was dead.

## THE TOMFOOLERY

I checked the register write method again; it worked. Flashed the code again, checked the voltages and power lines. Everything seemed okay. Then I fired up OpenOCD and started reading the PC. Turns out the code was always getting stuck at ```xtal_init()```. This function basically initializes the clock with reference to the external oscillator. I figured that the crystal might have gone bad.

I replaced the crystal, no luck. Replaced it again, still nothing. This means that the crystals were fine. There must be something wrong with the routing or the capacitors. The capacitors I referred from the datasheet, so they were right. This brings us down to the route, it could be adding to the capacitance, but I had no way of checking it. I switched to the internal clock. Flashed it. Powered it. Wah-wah-wah-waaaah. It still doesn't work.

I looked around on the Raspberry Pi forum, tried all they offered. Somehow every time I got stuck at the clock initialization part. Then someone from EEVBlog pointed out that I have the ground pad unconnected. Then I realized that in a haste of getting the board fabbed, I forgot to expose the ground pad and connect it to the ground plane. It was just a copper pour sitting there.

<img src="{{ site.baseurl }}/assets/nia/tomfoolery_2.png" width="500" class="block mx-auto">


I then wondered if all the ground pins are connected to their respective ground, this should work. Even the datasheet doesn't say anything specific about this ground. After multiple looks I found this:

<img src="{{ site.baseurl }}/assets/nia/datasheet_shenanigans.png" class="block mx-auto">

Apparently, this ground pad is essential and it is connected to some internal components that are crucial for crystal functioning. I then somehow managed to get a bodge wire under the IC and tried again. IT WORKED!

<img src="{{ site.baseurl }}/assets/nia/tomfoolery_3.jpeg" width="500" class="block mx-auto">

## Time to Revisit

It was time to fix the mistakes thus found and bring up a V2, so I fixed the errors and ordered a V2. It worked out of the box. This taught me a lot about debugging PCBs and actually building better PCBs.

<img src="{{ site.baseurl }}/assets/nia/balancing_ball_demo.gif" class="block mx-auto">

I added a balancing the ball on a table game to it and tested out both the accelerometer and the charlieplexed matrix. Once this was working it was time to get the simulation running. So I wrote a base firmware and flashed it to the board.

The simulation worked fine, but there was a lot of ghosting. It is the dimly glowing LEDs, which should be low.

<div class="side-by-side">
  <img src="{{ site.baseurl }}/assets/nia/with_ghosting.gif" alt="LED matrix with ghosting, the whole display faintly lit">
  <img src="{{ site.baseurl }}/assets/nia/post_ghosting_fix.gif" alt="LED matrix after the ghosting fix, only the intended pixels lit">
</div>

<p class="caption">Before and after. On the left the whole matrix glows faintly behind the simulation; on the right only the pixels that should be on are lit.</p>

Fixing ghosting was simpler: by making every unselected pin genuinely floating rather than driven, and by inserting a guaranteed dark gap between every LED transition.

## The Result

After all this I had the final pendant ready and it looks like this. There is a Type-C port that charges the cell. There is a lot in the pipeline for this pendant. It also includes a future BLE upgrade. Will update this document as and when that pops up.

Till then, enjoy the pendant.

<figure class="step">
  <img src="{{ site.baseurl }}/assets/nia/nia_demo.gif" alt="The finished Nia pendant running the simulation">
  <figcaption>The finished pendant, running the simulation.</figcaption>
</figure>
