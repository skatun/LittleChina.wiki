# Electrical
Everything is tried to run to the fusebox, this to avoid as much wireless equipment that requires battery change.

## Battery powered
THe battery powered devices are MiFlora plant sensors, Netatmo additional Inddor module(Guest and Master Bedroom)

## Lights
The down lights are controlled by DMX and are described in detail here, the wall lights are 230V and controlled by relay, the hallway light, the aspirator light are 12V Led lights and the ledstrips are 12V except of the cloth hanger light ledstrip which is 5V. Ledstrips are programmed with Tasmota and integrated into Openhab by MQTT. If there is a power shortage the system can be run on 12 backup battery for quite some time.


## Heating cables
The heating cables are brought to terminals where its from there terminated to the relay board through fuses. 

## Light Switches
The light switches are run with a 4 wire cable to the fusebox, which means in theory triple switches can be used, however so far we have only used double switched, and hence 2 pairs have been used to wire them up. To avoid noice accidently triggering the switches external pulldown resistor pcb has been built. This has proven to work well.

## Fuses
All fuses are 16A with except of the one going to the oven top, which are 25A, the numbering of the fuses are as follows

|SikringsNummer|Beskrivelse|
|---|---|
|1|NC|
|2|Router|
|3|Oven Top|
|4|STOVE NORD/Vegg ved spisbord|
|5|STIKK TV og BAR|
|6|KJØLESKAP|
|7|BALKONG|
|8||
|9|STIKK SOV2|
|10|TØRKETROMMEL|
|11|VASKEMASKIN|
|12|STIKK BAD|
|13|OPPVASKMASKIN|
|14|STIKK KJØKKENDISK|
|15|VK SOV1+SOV2+GANG|
|16|VK BAD+STOVE+KJØKKEN|
|17|Outlet At Balcony|
|18||
|19|MIKRO|
|20|12V Supply|


## Terminals
As mentioned before some wiring are brought from the user to directly to terminals before routed to the controlling device, the overview of the terminals are as follows:

