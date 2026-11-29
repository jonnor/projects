
# License

Pre exam

- Review failed questions from trial exam

- Go through all circuit images in book. Memorize their functions.
Oscillators
- Expand formulas a bit?
- Do the quizzes on Moodle
- Read new guidelines for test
https://nrrl.no/nyheter/veiledning-fra-nkom-om-radioamatorforskriften/
https://nkom.no/frekvenser-og-elektronisk-utstyr/radioamator
- **Make overview of important formulas**
- Complete the exam
- Get the call sign

Post certification

- Register in a logbook
- First contacts
- First POTA/SOTA
- First QSO over sattelite
- Do a presentation on LoRa/MeshCore
- Read the ITU R SM.329

# Stuff to check more

Rules for international use.
Who can get norwegian license/callsign?
Tysk amatør bor i Norge. Kan få lisens. Uten ny prøve eller med? HAREC?
På Svalbard skal bruke JW/ prefix

Meteor-scatter.
Egnet frekvensområde. 50 MHz - 148 MHz ??
Earth-moon-earth.
Aurora scatter.
CW over SBB/AM/FM. Hvorfor?

Peak2peak sinus. 2 * 1.41 * Vrms

Speilfrekvens. Beregning
Sjekk tentamen oppgave!

## Stuff already reviewed

Strøm/spenningforhold gjennom kondensator og induktor
Kondensator. Strøm ligger 90 grader foran spenning
Induktor. Spenning ligger 90 grader foran strøm

Antennekonstrunkstrusjon med traps.
Hvordan fungerer traps
Hva slags antenne tilpasning.
Båndstopp filter

Parallel and series resonance.
What is bandstop vs bandpass configuration
How does resonance frequency change with inductor and capacitor
Formula for resonance
What is impedance in the passband
What is impedance in the stopband

How does inductor value change with turns

decibel. Typical values in gain and vv.
Amplitude vs power

Phonetic alphabet

Frekvensbånd i båndplanen. Start og stopp.
80,40,20,15,10,2m,70cm

Antenna gain. dbi versus dbd. Isotropic vs dipole

Lagene i ionosfæren og deres effekt
MUF i relasjon til solaktivitet.
Brukbar frekvens øker med økende solaktivitet.

Intermodulasjon og inteferens

Ringmodulatoren. SSB generation

# Questions

- What is a counterpoise?
For an antenna, a counterpoise is a conductor or structure that acts as an artificial RF ground or return path,
while radials are wires extending outward from a feed point like spokes on a wheel.
A radial system can act as a counterpoise, but not every counterpoise is made of radials.

# Projects


- Build a CW transmitter and receiver. WIP med Martin
- Build a bandpass filter. WIP with Martin
- Receive data from sattelite using SatNOGS (FM 435 Mhz). WIP
- Receive data from sattelite using TinyGS (LoRa 433 Mhz). WIP
- Setup SvxLink repeater. Using UV-K5 with AOIC?

# Ideas

Maybe

- Build adjustable loading coil

Ideas

- Track acceleration at antenna, correlate with wind

# Stuff needed

Dielectric grease
https://www.digikey.no/no/products/detail/mg-chemicals/8462-85ML/6035523?srsltid=AYCX9vK9RXTg0rbDUsKctdzx3ws0CKfTI8wSk0uzqiSWivUgZKSSiSpU

# DONE

Latest entries up front.

- Receive FT8 and SSB with RTL-SDR and OpenWebRX on 40m/20m/80m. Using EFHW antenna.
- Setup OpenWebRX with RTL-SDR on PI.
- Made Moxon LoRa antennas and verified with VNA
- Measured stock Lora antennas with VNA
- Mapped Frognerparken, Bekkestua-Majorstuen and Ringstabekk area for MeshCore using Meshmapper
- Made MeshCore contact across Oslo, from Gardlaushøgda to Grefsen
- Received APRS with UV-K5 combined with direwolf
- Received CW/Morse on 17 meter band from UV-K5 onto PC.
- Received APRS on mobile phone from UV-K5. Using APRSdroid.
- Received APRS on PC from UV-K5. Using audacity record and atest for decode.
- First radio contact. On 2m VHF, at Field Day 05.09.2026
- First RX antenna built. Dipole for 2m VHF
- Used spectrogram on UV5K to find signals
- Setup custom CHRIP plugin for F4HWN on UV5K
- Flashed custom F4HWN firmware onto UV5K radio

## SDR

Test SDRangel with RTL-SDR?
As OpenWebRX alternative
https://github.com/f4exb/sdrangel/wiki/SDRangel-server

Test SDR# with RTL-SDR
Especially the scanner functionality

## Radio gear setup

Much of this I would like to be portable.
Not in shack.

Functionality

- MeshCore USB companion
- TinyGS satelite 433 Mhz
- SatNOGS satelite 435 Mhz
- HF 20 meter. FT8 and SSB
- VHF 2 meter. For checkin

RFI is important to manage.
USB cables must have RF chokes. Ferrites
Main lines should be filtered
Should have dedicated RF ground

Use a single mast.
And attach units out from there?
UFH and VHF can fit multiple antennas on one.


# After license

- Buy a 

## HF radio for portable use
- SSB primary, FT8 secondary
- 20 meter band is most important
- Should computer in convenient manner. CAT and audio over USB, preferred.

#### QRP Labs QMX+
160-6m multi-mode transceiver
https://qrp-labs.com/qmxp.html

#### QRP Labs QMX
Five-band (80, 60, 40, 30 and 20m)
https://qrp-labs.com/qmx.html
Much lighter than QMX+

Built-in SWR metering. And SWR protection.

 QMX SWR features in firmware 1_00_010
https://www.youtube.com/watch?v=zMHaZ8ixV3s

There are mods which add a built-in speaker as well as USB-PD.

#### (tr)uSDX
https://dl2man.de/

People say the audio on speaker is pretty bad.
Some say it is goes out of tune a bit.
When built as a kit, needs to be done right.

#### Xiegu G106 
- No USB audio/CAT control.

## HF radio software

#### qFT8
Can get audio and CAT control over USB.
Supports many radios. Including QMX.
Supports digimodes and SSB.
Has waterwall.
Runs on Android and Linux.
https://qft8.com/#download


