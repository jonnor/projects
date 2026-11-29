
### Receiver principles

**Direct conversion receiver**. Aka Zero-IF receiver.
Vulnerable to offset voltages that can saturate the subsequent stages.

**Superheterodyne**. Uses one or more Intermediate Frequencies.
Makes it easier to design selective filters and support multiple bands.

**Direct sampling receiver** (SDR). Only bandpass and LNA needed, before going into high-speed A/D converter.

## Hacking

#### Sept 16

LC filter

Double tuned. For RF
https://73qrz.com/bandpass-calc


https://www.hackatronic.com/lc-filters-circuit-diagram-working-types-and-applications/

https://www.pa3cor.nl/uncategorized/1-transistor-cw-filter/

Advanced filters. Multiple Feedback
https://codingace.net/general/second_order_bandpass_filter.html

https://www.dxzone.com/catalog/Technical_Reference/Filters/

https://www.circuits-diy.com/simple-am-receiver-using-bc547-transistor/

https://electronics-diy.com/electronic_schematic.php?id=188


## Impedance matching

A bipolar or JFET transistor based will naturally have a high imput impedance.
Can be in 10k order.

A common choice is to design input to have 450 ohm.
Then one can use a 1:9 transformer.
The impedance transformer will also increase the voltage a lot.

In a JFET common source, can use 450 ohm resistor at gate.

## AM demodulation

Also called AM decoder or AM envelope detector.

- Diode detector.
- Infinite impedance detector

### Diode detector

Simplest mechanism.
Sensitivity limited by the forward voltage.
Lower forward voltage is better. Ex. Schottky Diode.
Biasing can be used 

Figure 4 - Improved Diode Detector.
Using adjustable bias on the diodes.
https://sound-au.com/articles/am-radio.htm

Suitable Schottky should be low capacitance. And low threshold.
Example BAT46.

### Infinite impedance detector

Using a triode type circuit as the rectifier.
Originall using vacum tubes.
Can be implemented with a JFET.
https://baltic-lab.com/2023/02/jfet-based-infinite-impedance-detector-for-am-demodulation/

Elliot Sound provides two designs.
Figure 5 - FET Based Infinite Impedance Detector and Figure 6 - Improved Infinite Impedance Detector.
Latter is adapted from a circuit in the ARRL Handbook.
https://sound-au.com/articles/am-radio.htm

Suitable JFET SMD? MMBFJ310

### Product detector

For SSB. Can also do AM?

Mohican Solid-State Product Detector
https://www.qsl.net/w/wb4kdi/Heathkit/Mohican/ProductDetector.html

### Double balanced mixers

Double balanced mixers can be used for multiple purposes

- Carrier supression
- Amplitude modulation
- Syncronous detection
- FM detection
- Phase detection
- Product detector (SSB)

IIP3 is a core performance metric for a mixer.

MC1496 / LM1496. Old bipolar Gilbert-cell IC. Popular in many older ham radio designs, both receivers and transceivers.
Functions as Four-Quadrant Analog Multiplier. Gilbert cell is a particular popular topology.

AD834 or AD835 is a modern alternative.

AD831 is higher performance. Can run on single supply.
Cost 30 USD+

SMA5101. Low-cost SMD mixer.

SA602 / NE602 / NE612 / SA612. Double balanced mixer with integrated oscillator.
Out of production in 2023.
https://pa3fwm.nl/technotes/tn34-gilbert-cell-mixer.html
Goes into detail about Gilbert cells


Rockmite. Simple tranceiver. Direct conversion receiver built using SA602.
https://www.n1fd.org/2019/04/18/rockmite-part-1/

### Gilbert cell

Consists of 3 differential amplifiers. Using bipolar transistors.

Matched transistors will be important. Either dual or quad.


Gilbert Cell Mixer - NA5Y
https://www.youtube.com/watch?v=RlLxUJ6XwQI
Shows a discrete version. Explains how it functions on schematic.

223: Basics of the Gilbert Cell | Analog Multiplier | Mixer | Modulator. w2aew
https://www.youtube.com/watch?v=7nmmb0pqTU0



### Bias-Tee

Bias-Tee is 3 port passive circuit used to provide DC power over an RF signal path.
Same circuit can in principle be used to inject DC power, and extract DC power.
Useful to provide power to a Low Noise Amplifier (LNA).

RTL-SDR V4 can provide it Bias Tee, at 4.5 volts.

Hard to find off-the-shelf bandpass LNA with Bias Tee power support integrated.


https://gpio.com/blogs/news/what-is-a-bias-tee-circuit-how-it-works-and-which-one-you-need

> Narrowband bias tee design is straightforward.
> Broadband design across multiple decades of frequency is genuinely hard
> 
> Real broadband bias tees often use multiple inductors in series
> to avoid the self-resonant frequency of inductor

There exists filtered bias tees, which integrate a bandpass for the RF bands of interest.

Bias Tee LNA with bandpass filter. PGA-103+ based. 4th order LC filter, for 2 meter + weatherbands.
https://nuclearrambo.com/wordpress/designing-and-testing-a-low-noise-amplifier-part-1/
! mentions parts are sensitive to ESD. Used BAV-99 for input protection.
Schematic and board layout is shown. Gerber files available for download.
https://nuclearrambo.com/wordpress/designing-and-testing-a-low-noise-amplifier-part-2/
Explains testing done using NanoVNA and TinySA, and RTL-SDR.

### Transition frequency

Transition frequency (fT) of a transistor is the frequency at which the current gain (β or hFE) drops to 1.

f Max or maximum oscillation frequency is the frequency at which a transistor's power gain drops to 1.
Beyond this point it can no longer amplify signals efficiently.
fMax is typically higher than fT.

fT is bias dependent.

### Impedance matching

Must consider impedance matching for every stage in a receiver, or transmitter.
Between amplification stages, filters etc.

50 ohm is most common standard towards antenna. And also between modules.

Dedicates circuit blocks used for impedance matching.

- L match. LC match networks
- T match.
- PI match.
- Transformer
- 

#### Compex impedances

When the impedance is not purely resistive, but has inductive or capacitive element.

Can be matched by first ignoring the reactive element. Considering only the reactive.
Then consider what reactive elements are part of source/load.
If we have the same component in series, the can removing the amount reactance that we already have. To not get too much. Absorbtion method.
If we have the different component in series, then can add the amount reactance we already have. To cancel out. Resonance method.
NOTE: summing/difference the reactances, not the component values!

In complex reactance inductive is positive (+j), capacitive is negative -j.

#### Smith chart
The Smith chart is commonly used tool to help design impedance matching solutions.

Interactive Smith chart tool. Can add circuit elements. Shows effect on the Smith chart.
https://onlinesmithchart.com/

51 - LC Matching Networks - Part 2 (M0NTV Homebrewing).
Shows show to use Smith chart figure out component values.
https://www.youtube.com/watch?v=wzp2lC87JVs&t=235s

#### S-parameters

S11 - reflection coefficient at port 1.
S12 - transmission coefficient
S21 - gain/loss
S22 - reflection coefficient at port 2.

Usually want reflection to be under -10dB.

ngspice can do S-parameter analysis.

#### Using solvers

Shows how to use scipy.optimize to find L and C values for impedance metching
https://scikit-rf.readthedocs.io/en/latest/examples/matching/Impedance%20Matching.html

#### L match

Consists of a a series reactance and a parallel reactance.
Most commonly an inductor and a capacitor. But conceptually can be two capacitors or two inductors.
The parallel reactance is always towards the higher impedance side.
Low pass: inductance in series, capacitance in a parallel. 
High pass: capacitance in series, inductance in a parallel. 

The radio of impedance transformation also determines Q, which gives the usable bandwidth.

https://eng.libretexts.org/Bookshelves/Electrical_Engineering/Electronics/Microwave_and_RF_Design_III_-_Networks_(Steer)/06%3A_Chapter_6/6.4%3A_The_L_Matching_Network

#### T match

Two L networks connected back-to-back.
Have to chose an intermediate impededance (at the middle).
Usually a step between the input and output impedance.

Series - Parallel - Series.

#### PI match

Parallel - Series - Parallel.
Dual of a T nework.

Can have just resistive components. Will then have losses. Often called a PI attenuator.

### Impedance transformers

Often transformers used for this are specified in terms of impedance ratio.
Voltage/turns ratio is the square root of this.
Common impedance ratios are 1:1, 4:1, 9:1, 16:1, 49:1.
https://www.youtube.com/watch?v=sVJ8XDYk7p4

4:1 can be made using bifilar windings paired up, and then one winding is connected in series with the other.
9:1 in same manner using trifilar windings.
Two variations, Ruthroff (most common) and Guanella.

It is possible to wind tri or quadfilar on a single core.
And then be able to use it as either 4:1, 9:1, 16:1 by picking the windings.

## Gain blocks

RF amplifiers designed to be easy to use.
Impedance matched input and output.
Typically wideband.
Fixed gain.

Examples: PGA-103+


Several support DC bias via the RF output.
Internally is typically a Darlington transistor pair.

Gain block RF Amplifiers – Theory and Design [1/2] (FesZ Electronics)
https://www.youtube.com/watch?v=8myFI-tmowo

Shows building an RF gain block using a single transistor.
Explains bias Tee usage.

Gain block RF Amplifiers – Theory and Design [2/2] (FesZ Electronics)
https://www.youtube.com/watch?v=9m9lW0dX3n4
Used a copper tube as shielded casing.

P1dB. Is the amplitude where output power drops by 1db.
End of linear region. Measures gain compression.

Psat. Where no additional output power.

## Norton amplifier

Classic type of broadband RF low-noise amplifier.
Widely used in ham radio and receiver front-ends.
Uses transformer coupling to achieve negative feedback.
Invented by Dave Norton at ANZAC in 1975.


## SDR Receivers 

https://github.com/m0nka/mcHF/

Community mailing list for SDR ham radio
https://groups.io/g/SoftwareControlledHamRadio
3,058 Members, 4,972 Topics 

QRP Labs QSX architecture
SI5351 synth.
The two 12-bit ADCs inside the STM32F4 microcontroller are used for microphone inputs on transmit,
and the 12-bit DACs used to drive the I & Q channels that feed the transmit modulator (QSE).
12-bits is plenty for SSB! Using the internal 12-bit ADC and DAC peripherals is a great way
to reduce parts count and save costs.


