---
layout: default
author: KI3P
title: Using AI in circuit design
date: 2026/12/29
---

# Introduction

This post captures the ways in which I've used AI, specifically Claude Code running the Opus 5.6 model, to assist in the design of a new radio board. This isn't a definitive guide to a superior technique, just my notes on how I did it. I've given you my prompts verbatim, but have trimmed down Claude's responses to the gist.

# Background

A few years ago I redrew the schematics for the [T41 V12 HF radio](https://github.com/DRWJSCHMIDT/T41/tree/main/T41_V012_Files) in KiCad, and then did the PCB layout too. This was my first major project in KiCad. In the years since I've learned a lot more about the principles of signal integrity and have been itching to re-do part of the board design to reduce its susceptibility to energy from the digital signal lines leaking into the analog circuity, which results in self-generated noise. While I'm at it, I want to include onboard capabilities to aid in troubleshooting and board bring-up.

So, I decided to combine the main board and RF board of the T41 on a single PCB. I started by copying the individual board schematics onto a single schematic, rewired it, then brought the audio hat chips onto the same PCB to save on peripherals. This post isn't about those design decisions -- it's about how I used AI to speed up some of the more tedious parts of electronics design.

# AI as a design assistant

## Should I change relays?

The prior design for the RF board used solid state switches. I was contemplating changing to mechanical relays and asked Claude for its opinion. The point here is not to do everything the AI says, but to check your assumptions and see if there is a consideration you missed. Think of the AI as a skilled, but not always correct, highly technical colleague that you can bounce ideas off. I opened Claude Code in the KiCad project's folder and gave it this prompt:

<div class="prompt" markdown="1">
I want to think through a possible design decision with you for the V12 mini main board. The question is whether to stick with solid-state switches or change to mechanical relays. I have characterized a number of switches in the past, results here: https://www.ki3p.me/2026/04/02/smd_switch_measurements.html, and am trying to decide whether to stick with the current solid state switch, change to a different solid-state switch, or to a mechanical small signal relay (HFD4/12). What are the tradeoffs to consider? Bear in mind that the power levels coming out of this board are modest -- roughly 0 dBm.
</div>

Claude launched some subagents to read the URL I provided and analyze the schematic. It exported a netlist from the schematic, then traced the nets around the RF switches to understand what they were used for. It found the datasheet for the Hongfa signal relay I mentioned. It then churned on this information and gave me its recommendation to stick with the TPE4259-63 relay. Its reasoning was sound and largely covered the same considerations I'd thought of. It did raise one potential issue with a mechanical relay that I hadn't thought of:

<div class="claude" markdown="1">
- **Dry contacts:** the 100 nF blocking caps mean no DC wetting current. A calibration relay could sit unused for months and then develop erratic contact resistance.
</div>

## Can I consolidate parts?

As I designed the new schematic I saw a potential opportunity to reduce the number of components by combining the functions of two audio codec chips. I could certainly wire up the board this way, but I wondered whether there would be any gotchas. I decided to ask Claude if it could identify any issues before poring over the datasheet myself:

<div class="prompt" markdown="1">
One change I might want to make would be to use the SGTL5000XNLA3 as the sole audio -- digital chip on the board. When in transmit mode, I will need to be able to read from the mic input (pin 10) and the RX_I and RX_Q inputs (pins 8 and 9), and write to the transmit output (pins 6 and 7) in a single loop of the microprocessor code. Is the chip capable of supporting this?
</div>

It read schematics and datasheets and gave me its verdict:

<div class="claude" markdown="1">
**No. The SGTL5000 can't digitize the mic and RX I/Q at the same time.** It has a single stereo ADC, and a selector (`SELECT_ADC` in `CHIP_ANA_CTRL`) feeds it from **either** the mic **or** the line inputs. You need three simultaneous input channels, and it has two.

| Combination | Possible? |
|---|---|
| Mic in + TX I/Q out | Yes, normal SSB transmit |
| RX I/Q in + TX I/Q out | Yes, e.g. calibration with a software test tone |
| RX I/Q in + headphone audio out | Yes, normal receive |
| Mic + RX I/Q in + TX I/Q out | **No** |

Switching the selector within the loop isn't a workaround. You'd get gaps in both streams, plus settling transients at every switch.
</div>

To be fair to the human, I would (hopefully) have found that issue when I read the datasheet. That last mode -- Mic + RX I/Q in + TX I/Q out -- is something I want, because it allows you to display your own RF spectrum while transmitting in SSB mode. On to the next question:

<div class="prompt" markdown="1">
Next question: can I use the SGTL5000 as the audio output during receive mode and get rid of the PCM5102?
</div>

This time Claude responded immediately without any further tool calls because it had already ingested the information it needed in the prior step. It even have me some recommendations for how to adjust the circuit design:

<div class="claude" markdown="1">
**Yes.** The SGTL5000's DAC is idle during receive, so it can drive the audio jack while the PCM1808 digitizes RX I/Q. The path already exists on your schematic: HP_L/HP_R → C109/C108 → JP6/JP5 → `J6`.

#### Hardware changes
- **Remove:** U4 (PCM5102), its support parts, and its output network (R2/R3, C23/C24, C27/C28). This also frees Teensy pin 32.
- **Replace JP5/JP6** with direct connections, unless you want to keep them for testing.
- **Increase C108/C109 if you'll drive headphones directly.** With 10 µF into 32 Ω, the low-frequency cutoff is about 500 Hz, which will sound thin:

| Coupling cap | Cutoff into 32 Ω | Cutoff into 10 kΩ |
|---|---|---|
| 10 µF (current) | ~500 Hz | ~1.6 Hz |
| 100 µF | ~50 Hz | <1 Hz |
| 220 µF | ~23 Hz | <1 Hz |

I'd use **100 µF**, which is plenty for communications audio. If `J6` only ever feeds an external amplifier or powered speakers, 10 µF is fine. Leave `HP_VGND` unconnected, as it is now, because the outputs are AC-coupled to a grounded jack.
</div>

It gave me some other tradeoffs that I'll elide for clarity. 

## Is a circuit block needed?

Another example as I read datasheets and examined the schematic:

<div class="prompt" markdown="1">
Here's a question I'm mulling over. U21 forms a 200 kHz low-pass filter immediately before U5. Is this actually necessary? Doesn't the PCM1808 include its own built-in antialiasing filters? Will it make a difference if there are strong out-of-band signals present?
</div>

It again analyzed the schematic and read datasheets:

<div class="claude" markdown="1">
**You probably don't need it as an active filter.** The PCM1808 has its own antialiasing, and U21 adds little where strong nearby signals would be. I'd remove U21 and use a simple RC filter in its place.
</div>

It gave a longer and well-reasoned explanation for this recommendation. The point of showing you this example is that it can play the role of an expert guide as well as an assistant. I kept the PCM1808 on the first board revision, but added wiring so that I can test the performance with and without it and validate this recommendation experimentally.

## Marking up the schematic

I included a lot of test points on the schematic to aid in board bring-up and troubleshooting. To make it even more useful, I got Claude to add a table to the schematic with the expected signals for each test point: 

<div class="prompt" markdown="1">
Label each of the test points with a short name. Then, create a table on the schematic that lists what to expect at each test point.
</div>

# AI as a schematic reviewer

If you've designed a large schematic you'll recognize this feeling: you've spent hours poring over individual sections, checking and re-checking, making sure nets are correctly labelled, checking sub-circuits for mistakes, zooming out and in again until you're dizzy. You ask yourself -- have I made a mistake or, rather, where are the mistakes that I have inevitably made? Here's the full schematic for the new board to give you a sense of the scale of it.

![The full schematic](/assets/images/ai_for_circuit_work/combined_main_and_rf_board_full_schematic.png)

At this point it's best to take a break and have another look in the morning with fresh eyes. Or, better yet, ask a friend or colleague to do some peer review. It turns out that Claude Code is pretty good at this too. Since I was particularly concerned about digital noise leaking into the analog circuitry, I asked it to review the schematic for potential areas of concern:

<div class="prompt" markdown="1">
Take a look at the resistors I've added to the digital lines -- physical proximity on the schematic implies physical proximity on the PCB. Look at all the digital signals and make sure I'm not leaving any lines that might ring and radiate
</div>

It found a few areas I'd missed, as well as a few other mistakes I'd made and some yet-to-be-completed areas of the schematic:

<div class="claude" markdown="1">
**Your I2S resistors are in good positions, but the display SPI bus and the other off-board lines are still unprotected.** I also found some wiring errors that matter more than the radiation.

#### Fix these first
1. **U7's CAL polarity is reversed.** `Cal` now goes to pin 4, so CAL = 1 selects TX RF Out and CAL = 0 selects the calibration loop. That's the opposite of your note and the firmware (`H=CAL`). **Swap the nets on U7 pins 1 and 3**, so firmware stays the same and the default is normal operation.
2. **The U21 bypass jumpers swap I and Q.** JP11 connects `I bypass` to `RX Q`, and JP12 connects `Q bypass` to `RX I`. Bypassing would invert the sidebands. When you do bypass, also remove R74/R75 to disconnect U21's outputs.
3. **The PE4312 attenuator (U22) isn't controlled yet.** `TC0.5` to `TC16` connect to nothing else, so its inputs float. Both MCP23017s are full, but the Teensy has enough spare pins.
4. **C73 (0.1 µF) sits directly on U25's output.** The gate has to charge it on every T/R change, causing current spikes and slow edges. Remove it, or put about 1 kΩ between U25 and C73.
5. **`SCL1`/`SDA1` have no pull-ups on the schematic.** Add 2.2-4.7 kΩ to 3.3 V on each.
</div>

We went through this loop a few more times, finding and fixing errors and potential sources of digital noise. I wanted to annotate the schematic with some of the changes I'd made so it would be clear to the reader why I'd added components. Rather than do this laborious task myself I asked Claude to:

<div class="prompt" markdown="1">
I have made all these changes. Add a text box to the schematic near all the components I added with a very short explanation for the purpose of it, then let me know so I can check the placement
</div>

It did a great job placing the text boxes without obstructing any components -- it rendered the schematic and looked at it, correcting any mistakes it made. I didn't have to correct any of the placements.

# Part Selection

An important, if tedious, part of circuit design is part selection. You need to find specific part numbers for each of the components in the circuit, making sure that they have the correct footprint and electrical properties.

I like to annotate each part with its part number at a variety of different distributors: DigiKey, Mouser, and LCSC. This makes the job three times as tedious. Fortunately, AI can do this too.

## Setting up automated catalog calls

Mouser and DigiKey have APIs for automated access to their parts catalogs -- they rightfully don't want AI agents to be scraping their web interface to access this data. There is an MCP server called [partuno](https://github.com/JPMarhefka/partuno) that translates their APIs into calls that AI agents can understand. I asked Claude to help me get this set up:

<div class="prompt" markdown="1">
Can you use something like https://github.com/JPMarhefka/partuno for Mouser and Digikey part selection?
</div>

It replied with instructions on how to create free API keys at DigiKey and Mouser and set up partuno:

<div class="claude" markdown="1">
**Yes, that's a better route than web searching.** Partuno uses DigiKey's and Mouser's official APIs, so it would return real part numbers and live stock. I've read its documentation and checked which sites it contacts, but haven't installed or run it. My quick check found it only calls those two APIs.

**It needs your own free API keys.** With those, I'd suggest a small read-only script that calls the same APIs directly. It can check all 88 or so parts in one run, without adding Partuno's cart and order-history features or restarting this session. If you'd rather have Partuno for future projects, the same keys work with it.

#### Getting the keys
1. **Mouser:** request a **Search API** key from the API section of your Mouser account.
2. **DigiKey:** at developer.digikey.com, create a **production** app with **Product Information V4** enabled. You need its client ID and secret.
3. **Save them** in `~/.config/partuno.env`, using a text editor:

...
</div>

## Selecting the parts

Once the automated access to the parts catalogs was complete, I set it to work selecting parts:

<div class="prompt" markdown="1">
Now I want you to work on part selection. I would like each part to carry three part number fields: the mouser part number, the digikey part number, and the LCSC part number. Select parts and fill out these fields. Pick parts that are readily available. For LCSC, select parts that are in JLCPCB's basic and promotional extended catalogs. Surface any uncertainties to me.
</div>

After some time, it presented its results to me, pointing out some parts that were hard to find:

<div class="claude" markdown="1">
The part numbers are now in the schematic: **all 379 parts you'd buy have Mouser and DigiKey numbers, and 376 have LCSC numbers**. The other 18 are mounting holes, jumpers and bare pads.

I looked up every Mouser and DigiKey number again through their APIs, and each matches the intended part. The netlist and rule-check results are unchanged. The LCSC numbers and stock come from a third-party mirror of JLCPCB's catalog, so check them in JLCPCB's BOM tool before ordering.

The fields are `Mouser Part Number`, `DigiKey Part Number` and `LCSC`. I kept the name `LCSC` because it was already in use.

#### Hard to buy

| Part | Mouser | DigiKey | LCSC |
|---|---|---|---|
| **U30** AP7381-33SA-7 | 0 | 0 | not listed |
| **TR1** ADT2-1T+ | 0 | 0 | 0 |
| **U7, U17** PE4259 | 0 | 0 | 17,501 |
| **U4** PCM5102A | 1,951 | 969 | **2** |
| **U14** MAR-3SM+ | 1,011 | 1,000 | 22 |
| **U10** PSA-8A+ | 2,903 | 2,523 | not listed |
| **U3** Teensy 4.1 | 0 | 4,988 | not listed |

...
</div>

We worked through these hard-to-find buy, finding alternative parts or footprints and updating the schematic as needed.

Not all capacitors are made equal. Voltage derating and temperature-sensitive capacitance are just a few of the real-world effects that can disturb the proper behavior of a circuit. I used Claude to check its part choice to find mis-selected parts:

<div class="prompt" markdown="1">
Check the capacitor sizes one more time: check for DC voltage derating, make sure that decoupling capacitors are of the appropriate size and characteristic, and make sure that capacitors that are inline in phase-sensitive RF circuits are C0G / N0G. Make sure that the resistors in the amplifiers (and other relevant parts of the RF circuit) are thin film for good noise characteristics.
</div>


Another consideration is the BOM count. In automated assembly each new part carries a setup fee, though JLCPCB doesn't charge a setup fee for its basic parts list. In many cases, the value of a resistor or capacitor can be changed without substantially changing its effect on the circuit:

<div class="prompt" markdown="1">
I want us to take a look at the resistor and capacitor values. Can we reduce the BOM count by using more values in common?
</div>

Claude was able to reduce the part count by about 1/3. It used SPICE simulations to check the effect of the changes:

<div class="claude" markdown="1">
**Yes. The board uses 60 different resistors, capacitors, inductors and beads, and I'd cut that to 47 with almost no effect on how it works.** Three further swaps get it to 44. I haven't changed anything yet, and you have the schematic open in KiCad.

...
</div>

## Footprint checking

A mistake I've made more than once is ordering a part with the wrong footprint, or selecting the wrong footprint in KiCad. Checking the footprints is another tedious role that involves downloading datasheets, interpreting part number hieroglyphics, and cross-checking them against KiCad's footprint library. Tedious job = opportunity for AI!

<div class="prompt" markdown="1">
Check the assigned footprints in the schematic against the part numbers to make sure we're ordering parts that match the footprints
</div>

Claude downloaded datasheets for all the semiconductors and unsimple-passives and used the APIs for the simple passives (capacitors and resistors) to check the footprints.

<div class="claude" markdown="1">
**All the parts match their footprints except the two audio jacks, J6 and J7, which are a tight fit.** I also found that J7's microphone wiring is reversed. I haven't changed anything yet.

...

#### Not fully confirmed
For these I only had the supplier's package description, not a drawing:

| Part | What to check |
|---|---|
| **Q3**, LCSC C42412325 | Listed as "PDFN 3x3", while your footprint is for a 3.3 mm package. They're often the same thing, but check its drawing. |
| **L1, L2, L19**, Mouser/DigiKey 74438356022 | The body size fits, but I couldn't get Würth's pad drawing. The LCSC part is the one the footprint was made for. |
| **J8**, LCSC C474952 | The 5.08 mm spacing matches, but I couldn't check its pin thickness against the 1.3 mm holes. |
| **Y2**, LCSC C7473025 | It's the right package family, but I haven't seen its drawing. |

</div>


# Performing SPICE simulations

A great way to confirm that there are no simple mistakes in your schematic is to perform a SPICE simulation. KiCad includes the ability to do these sorts of simulations, but they can take some time to set up and configure correctly. Claude turns out to be pretty good at doing this:

<div class="prompt" markdown="1">
Before I do layout, I want you to simulate the board to make sure that there are no hidden surprises. You can divide the board up into sections and simulate them individually if needed.
</div>

Claude checked to see what SPICE simulators I had installed on my machine (answer: ngspice), then exported a netlist from the schematic and set up a number of simulations of portions of the schematic based off the netlist.

<div class="claude" markdown="1">
I found no wiring fault that would stop you starting layout. The simulations turned up one part swap to make first, on the transmit op-amps, and one hazard to handle at assembly. I ran each section in ngspice using the schematic you saved at 11:53, and changed nothing in the project.

#### Worth acting on

**1. The transmit op-amps (U8, U9) clip early.** This probably affects the older T41 boards too, since they use the same op-amp and bias.
- An MC33078 on 5 V, biased at 1.67 V and driving the mixer, clips at about **0.65 V peak** from the codec. A part that only meets its guaranteed swing could clip below 0.4 V.
- Phoenix sets `lineOutLevel(13)`, which is about 1.58 V peak at full scale. Clipping therefore starts at about 40% of the digital range.

| Codec peak level | MC33078 distortion | OPA2210 distortion |
|---|---|---|
| 0.6 V | none | none |
| 0.8 V | 9% | none |
| 1.0 V | 16% | none |

- **Fix:** use the OPA2210 for U8 and U9. It has the same footprint and pinout, so layout isn't affected. It raises the clean mixer output from about 3 to 7 dBm. An LCSC build would need a real OPA2210, not C7299, which is the MC33078.

**2. Cut the Teensy's USB power trace before the first USB connection.** The T41 main board manual already says to, but your new 5 V switching supply raises the stakes.
- With the trace intact, USB feeds the 5 V rail, and the supply can run backwards into the 12 V rail.
- In my simplified model, USB at 5.1–5.2 V with a light load pushed the 12 V rail past **18 V in 12–42 ms**. That is the absolute maximum for U26 and U27.
</div>

I incorporated some of these changes and ignored others that I know from experimentation are not needed. 

## Comparing receiver sensitivities

The T41 receiver is designed to have exceptional sensitivity. I was curious about how it compares to other receiver sensitivities. Doing this properly should include building actual circuits; I might follow-up on this at a later time. Treat these results as preliminary until verified with closer examination and real-world test results.

I asked Claude to compare the sensitivities of different receiver architectures through simulation:

<div class="prompt" markdown="1">
The pdf in this document describes Lentz's modifications on the standard Tayloe receiver. I would like you to set up a KiCad project that contains a standard Tayloe receiver, the receiver implemented in the T41 V12 hardware, and the Lentz receiver -- I want the project to contain canonical schematics for each receiver design, then I want to simulate the sensitivity of each design.
</div>

After some time it had a result that contradicted Lentz's findings for the sensitivity of a generic Tayloe receiver. To emphasize -- I have not checked the AI's work and it may well be wrong, so treat this as a suspect result. I asked it to explain why:

<div class="prompt" markdown="1">
why do your results disagree so much with Lentz's figure 2? It shows that the Lentz with Gain and Phase Alignment is substantially more sensitive than the Generic Tayloe.
</div>

This was the reply, which concludes with the suggestion to use real-world test results to validate the findings:

<div class="claude" markdown="1">
Mostly because his "Generic Tayloe" and my "Standard Tayloe" are different circuits. The gap doesn't come from the Lentz side, where we roughly agree.

His generic Tayloe is undocumented. He says it is "for general reference only", from "an earlier experiment of mine", without his modifications or the INA849. He gives no schematic, op-amp, gain or clock details, so I couldn't model it. I modelled the final circuit from Tayloe's paper, with a very quiet LT1115 preamp.

His numbers look like a poorly performing build, not a limit of the architecture:
- His curve is about −123 dBm at 3.5 MHz and −108 dBm at 28 MHz. That implies a noise figure of roughly 24 to 39 dB.
- Tayloe's own table predicts about −129 dBm in 500 Hz even with a noisy 9 nV/√Hz preamp. My model with a 5 nV op-amp gave about −138 dBm.
- Preamp noise alone should be nearly flat with frequency, but his curve worsens by 15 dB. That suggests an RF or clock problem. He also reports DC offsets above 14 MHz and image rejection falling to about 25 dB. The actual cause is a guess on my part.

So Fig. 2 shows that his final receiver beat his early Tayloe. It doesn't show that the design beats a well-built one.

...

My Tayloe result could still be wrong. The ngspice check confirms my maths, not that the models match real hardware. The models leave out clock jitter, charge injection, layout and 1/f noise, so a real Tayloe would probably be worse than my 0.013 µV. I'd trust the direction more than the full 11–12 dB.

The best test is on your bench: measure your T41 V012.8's MDS at 7 and 28 MHz with his 3 dB method. I predict about −141 dBm at both, with 0 dB attenuation and nothing ahead of the RF board. If it's much worse, or falls off at 28 MHz, my models are missing something that may also explain his curve.
</div>

I may do that as an experiment in the future. 

Additional sensitivity is only useful if it reduces the noise level to your ears. At some point the noise budget of the receiver is dominated by antenna noise rather than receiver noise -- atmospheric noise (mostly lightning, I think) in the lower HF bands, and radio emissions from the milky way galaxy at the higher HF bands. I asked it to produce a sensitivity plot with its findings and overlay the noise curves:

<div class="prompt" markdown="1">
Overlay the atmospheric noise levels from ITU P.372 (R-REC-P.372-18-202609-I!!PDF-E.pdf) on the sensitivity plot. Add the galactic and quiet rural noise curves too.
</div>

![The full schematic](/assets/images/ai_for_circuit_work/sensitivity_dBm.png)

### Checking for T41 improvements

The previous section was instructive, but doesn't do anything to improve the sensitivity of the T41 receiver design. So I asked Claude whether it could find any areas for improvement:

<div class="prompt" markdown="1">
Check the design of the T41 V12.8 receiver circuit. Are all the values for components sensible? Is it wired correctly?
</div>

It found no wiring errors, but did find a potential area for improvement to the image rejection. I implemented this change and will test it in the new board revision.

<div class="claude" markdown="1">
Worth improving

- Unbalanced detector amplifier: the − input has 100 Ω/2 kΩ, but the + input has 100 Ω and an effective 5 kΩ (R7‖R9, R21‖R23). Changing those four resistors to 3.92 kΩ raises simulated image rejection from 44 to about 75 dB before software correction. Real parts will do worse because of tolerances.
- High gain: it is about 62 dB per channel, so I estimate clipping near −46 dBm (about S9+27 dB) with the attenuator at 0 dB. Use the attenuator on busy bands.
- L4 (1.5 µH) is small for 80 m: it costs about 1.7 dB of gain at 3.5 MHz, but almost no sensitivity. 10 µH would fix it.
</div>

# PCB Layout

PCB layout is a critical part of electronic design. The placement of components and routing of traces makes an enormous difference to the performance of a circuit. I wanted to see (1) whether AI was capable of performing PCB layout and (2) how well it compared to my non-expert layout from a performance and usability perspective.

## Fully-automated layout

Can Claude lay out the board? Let's see!

<div class="prompt" markdown="1">
I want you to attempt a board layout. I want to use the JLC04161H-7628 Stackup from JLCPCB. Create a new branch and perform the layout in that branch.
</div>


Sure enough, 42 minutes later it had a complete layout. It's fair to say that I do not like the layout -- it is too crowded, with the purpose of different sections being difficult to discern visually.

![Claude's layout](/assets/images/ai_for_circuit_work/layout_clanker.png)

It was interesting to see how Claude did the job -- it did the layout almost entirely with code it wrote for the job. It scripted a placer and an autorouter, generated the KiCad board through KiCad's Python API, and kept fixing and rerunning until the DRC passed. I expected it to use existing autorouter software, but it seemed to decide that writing its own was a better idea. Here were the steps it took, along with the custom programs it wrote to perform each step:

  1. Sizing: it looked at the old board and measured about 7,700 mm² of parts. It got some feedback from me and I chose a 150 × 100 mm, single-sided board.
  2. Base board (build.py): it built a new board from the schematic netlist.
  3. Floorplan (plan.py): Claude's engineering judgement went in here:
      - Connectors, mounting holes, the Teensy and the core parts of both buck converters got fixed coordinates.
      - Most ICs got a small window to move in, and other parts were assigned to regions such as audio, RX, TX and clock.
      - RF nets were weighted heavily, and decoupling caps were pulled towards their chip pins.
  4. Placement (sa.cpp): simulated annealing minimised weighted wire length and overlaps, using many random seeds in parallel.
  5. Routing (prep.py, route.cpp): a negotiated-congestion (PathFinder-style) router worked on a 0.1 mm grid. Nets could overlap at first, then conflicts cost more each pass until none remained. RF nets had a very high via cost, which kept them on the top layer.
  6. Board generation (final.py): this added tracks, planes and pours, about 480 ground stitching vias, the outline, silkscreen labels and the stackup.
  7. DRC loop: the first full boards had about 630–665 violations. It fixed the causes in the scripts and regenerated the board.
  8. Review after DRC passed: it checked renders, trace lengths and decoupling distances. It then moved the audio jacks to the edge, tightened the decoupling, and reserved unbroken ground around the converters.

## Human layout

I then went back to the pre-layout commit in the git repository and performed a layout by hand. This took me a lot longer than 42 minutes -- I estimate roughly 10 hours, though I didn't keep close track.

I obviously prefer my layout as I took good care to make it easy to find different sections of the board to aid in troubleshooting.

![My layout](/assets/images/ai_for_circuit_work/layout_KI3P.png)

That said, I did find Claude helpful at several points. One way I used it was to repeat a layout pattern. I laid out a pattern for the SMPS based on the manufacturer's recommended layout and asked Claude to replicate it on the other, almost-identical circuit:

<div class="prompt" markdown="1">
I have laid out the components for the 5V buck circuit. Look at the relative placement of the components on the PCB, and repeat this pattern for the 3.3V buck circuit, placing it below the 5V buck circuit on the PCB. Back up the file before making this change. Only move the components and their labels for the 3.3V regulator
</div>

Later, I got it to help me resolve some DRC errors:

<div class="prompt" markdown="1">
Let's resolve some of the DRC errors. Run the DRC and help me understand the errors that are due to the SMA connectors at the edge of the board (J9 and J10)
</div>

Finally, when I thought I was complete, with a mushy brain and bleary eyes, I asked it to do a layout review to spot anything I'd missed, of which there are guaranteed to be several things:

<div class="prompt" markdown="1">
do a layout review before I order boards
</div>

It found several things it thought I needed to fix:

<div class="claude" markdown="1">
**Don't order yet: the clock generator (Y3) needs a better ground connection.** One other fix is well worth making, and the rest is optional. I haven't changed anything.

#### Must fix
**Y3 (Si5351) has no ground vias.** Its centre pad is its only ground pin, and that pad reaches ground only through slivers of copper under 0.25 mm wide between its corner pins. This chip makes every mixer clock, so a poor ground could add noise and spurs.
- **Fix:** put 4–5 GND vias (your usual 0.5/0.3 mm) in the centre pad, as you did for U15.
- Do the same for the attenuators **U22 and U35**. They have other ground pins, so they're less urgent.

#### Strongly recommended
**Ground pins on the through-hole parts will be very hard to solder by hand.** The GND fill connects solidly to them on three layers, which draws the heat away. This affects U3 (Teensy), J5, J6, J7, J8, J11–J13 and the SMA connectors.
- **Fix:** in the board-wide GND zone, set pad connections to **"Thermal reliefs for PTH"**, then press **B**. Do the same for the +3V3 zone on layer 3, for J11. Surface-mount pads stay solid.
</div>

It also found decoupling capacitors that were placed too far from their chip and a length discrepancy in the 0 and 90 degree clock paths for the transmit circuit.

I don't think that the missing ground vias for Y3 were as serious an issue as it suggested -- there were ground vias in each corner of the chip just outside the footprint. Nevertheless, it can't hurt so I added them.

## Comparing the layouts

Visually, I prefer my layout. But does it offer a performance improvement? My goal for this whole project was to reduce the amount of digital noise leakage into the analog circuity. One way to evaluate this is through electromagnetic simulations. [openEMS](https://www.openems.de/) is a free and open electromagnetic field solver. The process of taking a KiCad PCB and preparing a simulation of it is tricky, but fortunately Claude can take care of all the details.

First I had Claude write a skill for doing this KiCad -> OpenEMS workflow, called openems-pcb. Then, I had it set up and perform some simulations to compare the two boards:

<div class="prompt" markdown="1">
Now, I want to perform a comparison of the human layout of the pcb (this branch) with the autorouted layout (ki3p_mini_layout branch). In particular, I want to use the openems-pcb skill to simulate how much digital noise leaks into the receive circuit. The digital signals I am concerned about are: (1) SPI traffic on the display connector, (2) I2S traffic (which I expect to be at harmonics of 11.2896 MHz), (3) I2C traffic on the SDA/SCL lines, and (4) switching noise from the SMPS. Use EM simulations to compare the relative levels of these signals between the two layouts that appear at pins 13 and 14 of U5 (receive IF input) and that appear at pin 1 of J10 (transmit RF output).

When the results are complete, write a technical report in markdown describing the simulations and the results. Include figures in the report that demonstrate the findings
</div>

Claude set up some coarse simulations to make sure that the solver workflow was working, then launched a queue of simulations that took about 8 hours to run.

### Human vs Machine: Victory to the fleshbag!

The simulations found that my manual routing was substantially better than the autorouting for almost every digital signal line:

![Coupling vs frequency](/assets/images/ai_for_circuit_work/fig3_pin13_vs_frequency.png)

It also analyzed the predicted coupling of the SMPS signals into the board. I'm generally very happy with this -- hopefully the real coupling matches the simulation!

| Receiving point | Hand | Autorouted |
|---|---|---|
| U5 pin 13, total below 30 MHz | 0.6 µV | about 16 µV |
| U5 pin 14, total below 30 MHz | 0.6 µV | about 7 µV |
| RF amplifier input, 2.304 MHz | −119 dBm | −121 dBm |
| RF amplifier input, strongest harmonic from 4.6 to 30 MHz | −128 dBm | −128 dBm |
| Mixer input, 2.304 MHz | −117 dBm | −117 dBm |
| Mixer input, strongest harmonic from 4.6 to 30 MHz | −129 dBm | −125 dBm |

Here are its comments on the findings:

- **Main source:** the converters' input current loops. The switch nodes couple at about −148 dB or lower everywhere up to 45 MHz.
- **RF amplifier and mixer figures are upper limits.** The raw signals were close to the smallest the solver can resolve.
- **Amateur bands:** no harmonic of 2.304 MHz falls inside an HF amateur band. The nearest are 6.912 MHz (below 40 m) and 13.824 MHz (below 20 m). In the 6 m band, 50.688 and 52.992 MHz do fall inside.
- **Op-amp inputs:** the 5 V current loop couples to U16 at about −132 dB (hand) and −113 dB (autorouted) at 11.3 MHz. The U21 runs did not settle, so no figures are given for it.

It also analyzed why my hand layout was so much less sensitive to noise -- the autorouter had excessively long traces, some of which crossed under other components.

- **Long input traces pick up more.** The autorouted board places the filter parts (R63, C113, R36 and C112) far from U5, so the traces to the pins are long.
- **The strongest couplings match the closest lines:** SCL into pin 13, and SDA into pin 14.
- **The ADC data result has the same explanation.** On the hand layout that line passes 0.97 mm from the pin 13 trace.
- **SMPS noise** is also higher on the autorouted board although U26 and U27 are over 44 mm away from the pin 13 trace on both. The likely reason is the long pin 13 trace, but this was not tested separately.

![Close-up at U5](/assets/images/ai_for_circuit_work/fig2_u5_closeup.png)

I had it help me figure out why my hand layout had worse coupling for the I2S ADC data line:

<div class="prompt" markdown="1">
Add a section to the report that shows how the I2S ADC data lines couples in so I can see how to correct my layout -- produce a picture that shows the field strength on the surface of the PCB to show the coupling point
</div>

Before running any simulations it identified the proximity of R33 (the ADC data-out line damping resistor) to C113 (anti-aliasing filter on Q input) as a likely cause:

![Suspect area](/assets/images/ai_for_circuit_work/suspect_source_of_ADC_coupling.png)

The field strength plots supported this hypothesis. 

![Suspect area](/assets/images/ai_for_circuit_work/fig8_adc_field_maps.png)

It decided on its own accord to try several alternative layouts. None of them reduced the digital signal coupling, so I changed the layout myself to separate these components, adding a bunch of ground vias to keep the fields away from the analog input.

![New layout for suspect area](/assets/images/ai_for_circuit_work/ADC_coupling_fixed_layout.png)

This layout fix substantially reduced the digital signal coupling, driving it down by about 20 to 25 dB, without worsening any of the other coupling factors.

![Field strength after layout correction](/assets/images/ai_for_circuit_work/fig11_new_layout_fields.png)

![Coupling vs frequency after layout correction](/assets/images/ai_for_circuit_work/fig3_pin13_vs_frequency-post_fix.png)

# Conclusions

In the list below, AI = Claude Code with Opus 5.6:
  - AI is very useful in the schematic design phase -- its ability to set up SPICE simulations and smartly analyze circuits is like having a highly capable assistant and a mentor on call 24/7.
  - AI can perform the part selection and footprint validation steps quickly and accurately, saving the designer from this fairly tedious task.
  - AI is not yet capable of routing PCBs as well as a slightly-skilled human. My manual layout had 20 to 60 dB lower coupling of digital noise into the analog chain than the AI-routed board. 
  - AI is helpful for PCB review, spotting mistakes that I missed.
  - AI makes it trivial to run electromagnetic simulations of large PCBs at HF frequencies, which is a tremendous asset when trying to get the best possible signal integrity. It helped me find and fix a component placement mistake that would have led to higher digital to analog coupling.

