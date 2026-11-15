
# Sattelite ground station

Goal: Receive metrics from sattelites like ISS, FRAMSAT-1, Sonate-2 or similar.
UHF. 435 Mhz range


Recommended to have a bandpass and LNA.

## TODO

- Quarterwave. Assemble antenna
- Quarterwave. Measure with NanoVNA
- Turnstile. Assemble antenna. WIP
- Turnstile. Measure antenna with NanoVNA
- Turnstile. Test with RTL-SDR
- Receive Heltec V3 433Mhz
- Setup TinyGS station

## DONE

- Ordered Heltec 433 Mhz
- Tested LNA, bandpass. Including bias Tee power
- Setup SatNOGS on RPI. !Need 32 GB card

## Ideas

- Portable quarterwave groundplane antenna.
Threaeed rods, that can be taken out for transport/packing.
SMA female connector as basis.
3d printed part with holes for radiator and radials.
Screw in to push on.
Try self-tapping/threading first.
Maybe add a bit of soldering to make wider+softer connection points.


## System architecture

```
Antenna. Turnstile
VNA
435 Mhz bandpass
Bias Tee extrator
SMA male
---
Coax RG58
---
RTL-SDR. w/bias tee 4.5V
Rasberry PI
SatNOGS
---
```

## Software


Use SatNOGS with RPI and RTL-SDR.
https://wiki.satnogs.org/Build
```
Hostname: jon-satnogs
```

https://network.satnogs.org/stations/5310/


### Scheduling observations

https://network.satnogs.org/observations/new/

### Details about RPI setup

Runs as docker containers

```
jon@jon-satnogs:~ $ sudo docker container list                                                                                                                              
CONTAINER ID   IMAGE                                 COMMAND                  CREATED             STATUS          PORTS     NAMES                                           
bbdf68e807d8   librespace/satnogs-client:2.1.4-694   "satnogs-client"         30 minutes ago      Up 8 minutes              satnogs_satnogs-client                          
f0e04f7167f1   librespace/hamlib:4.5.4-39            "/usr/local/bin/dock…"   55 minutes ago      Up 11 minutes             satnogs_rigctld                                 
223f7586a1ff   librespace/satnogs-config:1.2-284     "/bin/sh -c 'trap : …"   About an hour ago   Up 11 minutes             ansible_satnogs-config                          
23579ddadaa5   librespace/ansible:9.13.0             "/bin/sh -c 'trap : …"   About an hour ago   Up 11 minutes             ansible_ansible  
```

Client does most of the work. Including communication with RTL-SDR, and with the API.
```
sudo docker exec -it  satnogs_satnogs-client  SoapySDRUtil --find
```

```
Found Rafael Micro R828D tuner
RTL-SDR Blog V4 Detected
Found device 0
  driver = rtlsdr
  label = Generic RTL2832U OEM :: 00000001
  manufacturer = RTLSDRBlog
  product = Blog V4
  serial = 00000001
  tuner = Rafael Micro R828D
```

## Antenna



### jonnor 435 turnstile

Basically a mix of IZ7BOJ and alicja.space

From alicja.space, the 3d printed parts, and putting the coax inside the structure.
From IZ7BOJ, the use of threaded rods and wire lugs.

Principle

- 3d printed caps on each side
- Tubular middle part. Pick common PVC tube diam
- Antenna connector. SMA? BNC? Hide inside tube
- Threaded rods as active element and reflector
- Attach threaded rods to 3dp with nuts
- Connect theaded rods using cableshoes and nuts. ! space to screw
- Connection to. Tubular under? Need cable out on side
- V2: Integrat VNA, bandpass. With bias tee power

Materials needed

- RG58 cable
- 75 ohm cable stub. Ex RG59
- Rods Threaded M4.
Approx (17*4)+(35*2) = 138 cm
Min 2x 1 meter.
- Nuts. M4
- Washers. M4
- Cableshoes. M4
- SMA female chassis connector

Dimensioning

Inner coax stuff.
One around 12 cm long.
Other around 24 cm
Outer diameter 6.1 mm.
2x wide


### LNA setup

Does not support external bias Tee out-of-the-box.
But it should be possible by shorting output DC blocking cap C11?
Might also need to remove the L1 inductor that injects from DC path.
433 Mhz version has SAW filter IC. HDF6405
And a MMIC gain block, Qorvo TQP3M9009.


### References

#### alicja.space

https://alicja.space/blog/how-to-build-turnstile-antenna
For 435 Mhz / 70 cm.
Practical build using 3d-printed parts.
Used 3/8 wavelenght distance to reflectors.

Measured SWR around 1.8 for 435.500 Mhz.
Was near 1 slightly below 400 Mhz! 380-390 Mhz.


LNA for sattelite in 440 Mhz range.
https://github.com/alicjamusial/LNA

Built around PGA-103+ gain block.

How to power with bias Tee?
I think shorting C7, and removing L5 would be enough.

#### Ivo I6IBE

Intended for handheld usage more than stationary ground station?
Uses 1/4 wavelength distance for reflectors.

https://www.radioamatoripeligni.it/i6ibe/turnhard/turnhard.htm

Warns that the RG-59 coax positioning is important for SWR.

> We noticed that on these antennas,
> simply by POSITIONING the 75 Ohm RG-59 coaxial cables in a different position on the antenna boom,
> the SWR magically drops to 1:1.
> In practice, simply bundle the four coaxial cables together and solder the central ones and the four shields.
> Then, rotate the 75 Ohm cables 180 degrees (a U-turn) and solder the SO239 feeder.

Updated drawing is available.

#### IZ7BOJ
https://iz7boj.wordpress.com/2018/12/02/double-turnstile-construction-for-satellites-receiving-in-435mhz-band/

Following a design from Ivo I6IBE

Used 1/4 wavelength distance to reflectors.
Tested standing wave, says it is perfect on 435 mhz.


SA2KNG LSF Core Contributor

> When building these, the distance to the reflector can be used to tune the frequency and impedance.
> I suggest building it so the position can be adjusted while measuring with a SWR meter or VNA/SNA to it’s final position.

#### VINNANT-ANTENA TUR 435/3-S

https://vinnant.sk/store/product/tur4353-s-25w-version

Aluminum central body.
Aluminium ring for radials. Radials screw into ring threaded.

Can be tuned by moving the reflector ring up/down.
For 435Mhz-432Mhz-438Mhz 



#### iz3ayq turnstile 435 MHz satellite receiving antenna

https://iz3ayq.blogspot.com/2016/04/435-mhz-satellite-receiving-antenna.html?m=1

3/8 wavelength height

#### IZ5RZR - Personalized UHF RHCP Turnstile - 3D Printed 

https://www.youtube.com/watch?v=hNHlgomT088


### A Simple Fixed Antenna for VHF/UHF Satellite Work - L. B. Cebik W4RNL
https://www.qsl.net/xe1cdx/Hamdocs/satellite/A%20Simple%20Fixed%20Antenna%20for%20VHF-UHF%20Satellite%20Work.pdf
Proposes a dual Moxon turnstile.
Compares with crossed dipole. Both with screen reflector and 2-element turnstile.
Moxon version has wider beam. So better for low-angles than the 2-element turnstile.

