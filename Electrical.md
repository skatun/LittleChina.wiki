# Electrical
Everything is tried to run to the fusebox, this to avoid as much wireless equipment that requires battery change. The electrical system is approved by [Helland Elektro AS](https://github.com/skatun/LittleChina/tree/master/Electrical/elektroBevis.pdf). The power in is 40 A and the meter is located in the hallway, the new fusebox is located behind the mirror and can be open by carefully pulling out the clothe cabinet in the hallway.

## Battery powered
The battery powered devices are MiFlora plant sensors, Netatmo additional Indoor module(Guest and Master Bedroom)

## Power supply
The power supply is an ATX power supply with 600W maximum output, the system idles around 180W. The ATX power supply is modified by conencting the Power On(green wire) to Ground(black wire), also we need to supply a small load to the 5V

more info [here](https://www.electronics-tutorials.ws/blog/convert-atx-psu-to-bench-supply.html)

|Color|Voltage|
|---|---|
|Black|0V|
|Orange|3.3V|
|Red|5V|
|Yellow|12V|

All the cables are terminated at terminal blocks for easy access to power.
## Lights
The down lights are controlled by DMX and are described in detail here, the wall lights are 230V and controlled by relay, the hallway light, the aspirator light are 12V Led lights and the ledstrips are 12V except of the cloth hanger light ledstrip which is 5V. Ledstrips are programmed with Tasmota and integrated into Openhab by MQTT. If there is a power shortage the system can be run on 12 backup battery for quite some time.


## Heating cables
The heating cables are brought to terminals where its from there terminated to the relay board through fuses. 

## Light Switches
The light switches are run with a 4 wire cable to the fuse-box, which means in theory triple switches can be used, however so far we have only used double switched, and hence 2 pairs have been used to wire them up. To avoid noise accidentally triggering the switches external pulldown resistor pcb has been built. This has proven to work well.

|Switch number|Room|GPIO|
|---|---|---|
|SW1A|Livingroom_Left_Contact|2|
|SW2A|Livingroom_Right_Contact|18|
|SW3A|MasterBedroom_Left_Contact||
|SW4A|MasterBedroom_Right_Contact||
|SW5A|Bathroom_Left_Contact|3|
|SW6A|Bathroom_Right_Contact||
|SW1B|GuestBedroom_Left_Contact|7|
|SW2B|GuestBedroom_Right_Contact|8|
|SW3B|Balcony_Left_Contact|24|
|SW4B|Balcony_Right_Contact||
|SW5B|Hallway_Left_Contact |7|
|SW6B|Hallway_Right_Contact|8|

## Fuses
All fuses are 16A with except of the one going to the oven top, which are 25A, the numbering of the fuses are as follows

|SikringsNummer|Beskrivelse|Storrelse|
|---|---|---|
|1|LADER|16|
|2|INTERNETT & TV|16|
|3|STEIKETOPP|25|
|4|STIKK STOVE NORD & VEGG VED SPISEBORD|16|
|5|STIKK STOVE VED TV & BAR|16|
|6|KJØLESKAP|16|
|7|STIKK BALKONG ENKEL|16|
|8|VEGGLAMPER|16|
|9|STIKK SOV2|16|
|10|TØRKETROMMEL|16|
|11|VASKEMASKIN|16|
|12|STIKK BAD|16|
|13|OPPVASKMASKIN|16|
|14|STIKK KJØKKENDISK|16|
|15|VK SOV1+SOV2+GANG|16|
|16|VK BAD+STOVE+KJØKKEN|16|
|17|STIKK BALKONG DOBBEL|16|
|18|BATTERILADER|16|
|19|MIKRO|16|
|20|12V Supply|16|


## Terminals
As mentioned before some wiring are brought from the user to directly to terminals before routed to the controlling device, the overview of the terminals are as follows:

|TerminalNummer|Voltage|
|---|---|
|1||-|
|2|||
|3|||
|4|||
|5|||
|6|||
|7|||
|8||-|
|9|||
|10|Glass cabinet||
|11|Wall washer||
|12|Corner cabinet||
|13|||
|14|||
|15|||
|16|||

## Relays
|RelayNummer|GPIO|Terminal RPI|Terminal Fusebox
|---|---|---|---|
|1||-|
|2|||
|3|||
|4|||
|5|||
|6|||
|7|||
|8||-|
|9|||
|10|||
|11|||
|12|||
|13|||
|14|||
|15|||
|16|||


## Phone
|Commen name|Color|Function|Terminal|
|---|---|---|---|
|TBM|Orange|Signal Phone|2|
|TBA|Blue|Signal Phone|3|
|ETB|Black|Phone Bell|4|
|ERT|Green|Phone Bell|5|
|-|Black|Door Opener|6|
|-|Black|Door Opener|7|

![Phone](https://photos.google.com/share/AF1QipPhgRzwyWFQL5BjoSdN4TkwY6QCQMpCrcULTc9BgKf6lNF_FlYZAd1OZLaezImC-g?key=czhZQ29LdXFqelg5R2pEdWhnM0pnZjV1c2pyT1Nn)
