# BusinessPCB Card

This is a simple business card PCB built on KiCad, using a design i made. I chose this design because it
includes CrickDevs's text logo and motto, as well as a hashtag of my name, because i wanted it more
personalizied to me. It uses an NFC module that you can read/write to open e.g a link.

# Initialization
To initialize the chip, start off by installing an app with the capability to use custom NFC commands, such as NFC Tools iOS or NFC Tools Android. Then, flash the NFC card with this Advanced NFC command, `A2:03:E1:10:6D:00,A2:04:03:04:D8:00,A2:05:00:00:FE:00`. This will format the chip and allow it to be written to.

# BOM
You can check the BOM (Bill of materials) [here](production/bom.csv).
It costs around 15$ without shipping from JLCPCB.

![Schema design](images/Schema.png)
![PCB Design](images/PCB.png)
![Front view](images/3D-Front.png)
![Back view](images/3D-Back.png)

# HackClub

This project was made for hackclub [advert](https://advent.hackclub.com) 2026 mission 3.
