
# UV-K5

Using F4HWN firmware.

https://armel.github.io/uvstudio/#apps

!!! CHIRP plugin must be used. Version must match firmware.

## F4HWN apps

- Spectrum
- APRS

## Channel configuration

Useful for QTHs in Oslofjord area.

- Oslo area repeaters. From NRRL list
- Tønsberg area repeaters. https://la1t.no/repeatere/
- Innlandsnettet. https://innlandsnettet.no/repeatere/

## Scanning

Each channel can be assigned to a scan list (1-20).
Can be done with button 5.
Can be done via CHIRP, if enabling extended fields.

Scan list 1: Oslo QTH
Scan list 2: Tonsberg QTH

When in scan mode:

Button 1. Stop/start scan.
Button 2. Scan mode. List/Mix/All
Priority scan. 1/2. Will scan between each of the others.

M. Temporary skip channel


## Repeater test Tønsberg QTH

With UV-K5 and 15 cm whip.
Status. Good coverage to the south.
Limited to the north.

Working
```
16	9NR Tonsbg	    OK, CW back         Frodeaasen
15	5HR Horten		OK, green back      JO59EJ Skottås/Skoppum
27	5SR Mokoll	    OK, CW back         JO59CD Mokollen, Sandefjord
24  3SSR 2m         OK, green back       JO49XA Korpås, Brunlanes, Stavern
32  3JRR Kveld      OK, CW back          JO49XE Jordstøyp, Kvelde
```
		
Not working
```
25	3XRR 2m	        JUST NOISE
1	7PR Grimst	    NO
6	7FR Barber		NO
31	7SR Kjerrg	    NO
26	6HR Holmst	    NO
63   3XRR 70cm      NO
39   3DRR Vealo     NO
41   3VRR Vealo     NO
42   5GR Vealos     NO
53   6YR Kragro     NO
49   3NRR Notod     NO
54   7LR Lifjel     untested (off air)
64   3BRR Drang     NO
65   3GRR 2m        NO
66   3GRR 70cm      NO
67   5ER Tokke      NO
```
