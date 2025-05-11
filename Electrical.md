# Electrical
Everything is tried to run to the fusebox, this to avoid as much wireless equipment that requires battery change. The electrical system is approved by [Helland Elektro AS](https://github.com/skatun/LittleChina/tree/master/Electrical/elektroBevis.pdf). The power in is 40 A and the meter is located in the hallway, the new fusebox is located behind the mirror and can be open by carefully pulling out the clothe cabinet in the hallway.

## Fuses
All fuses are 16A with except of the one going to the oven top, which are 25A, the numbering of the fuses are as follows

|SikringsNummer|Beskrivelse|Storrelse|
|---|---|---|
|1|Ikkje i bruk|16|
|2|TV BOKS(Intern stikkkontakt)|16|
|3|STEIKETOPP|25|
|4|STIKK STOVE NORD & VEGG VED SPISEBORD|16|
|5|STIKK STOVE VED TV & BAR|16|
|6|KJØLESKAP|16|
|7|STIKK BALKONG ENKEL|16|
|8|STIKK GJESTE SOVEROM|16|
|9|TØRKETROMMEL|16|
|10|VASKEMASKIN|16|
|11|VEGGLAMPER |16|
|12|STIKK BAD|16|
|13|OPPVASKMASKIN|16|
|14|STIKK KJØKKENDISK|16|
|15|VK GJESTE SOVEROM+KJØKKEN+GANG|16|
|16|VK BAD+STOVE+MASTER SOVEROM|16|
|17|STIKK BALKONG DOBBEL|16|
|18|VENTILASJON & VVB|16|
|19|MIKRO|16|
|20|STRØMFORSYNING LAVVOLT, CONTROL PANEL|16| 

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

All cables are terminated at terminal blocks for easy access to power.

## Lights Overview

The lights are individually wired to the fuse box, but grouped here for clarity:

### Living Areas
- **Living Room (Stue):** 14 units — Rack B, slots 11–25
- **Kitchen (Kjøkken):** 15 units — Rack A, slots 11–25
- **Bar:** 6 units — Rack B, slots 1–10

### Bedrooms & Bathrooms
- **Bathroom (Bad):** 6 units — Rack A, slots 1–10
- **Master Bedroom (Master soverom):** 9 units — Rack C, slots 1–10
- **Guest Bedroom (Gjesterom):** 5 units — Rack B (slot range unspecified)

### Other Areas
- **Hallway (Gang):** 5 units — *Not installed*, planned for Rack C, slots 11–15
- **Kitchen RGB Strip:** Rack C, slot 16



## Heating cables
The heating cables are brought to terminals where its connected to two fuses. Terminal blocks for heating cable are 1-6, and 1-3 are connected to fuse 15 as well 4-6 to fuse 16


|Terminal number|Name|Fuse|
|---|---|---|
|1|Hallway|15|
|2|Master Bedroom|15|
|3|Kitchen|15|
|4|Livingroom|16|
|5|Bathroom|16|
|6|Guest bedroom|16|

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




## Terminals
As mentioned before some wiring are brought from the user to directly to terminals before routed to the controlling device, the overview of the terminals are as follows:

|TerminalNummer|Description|Voltage|
|---|---|---|
|1|Hallway|230V|
|2|Master Bedroom|230V|
|3|Kitchen|230V|
|4|Livingroom|230V|
|5|Bathroom|230V|
|6|Guest bedroom|230V|
|7|VEGGLAMPE VEST? TV||
|8|Vegglamper Nord|230|
|9|||
|10|OUTLET BALCONY||
|11|Wall washer||
|12|Corner cabinet||
|13|VEGGLAMPE ØST? TV||
|14|||
|15|||
|16|VEGGLAMPE SIKRINGSKAP||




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
