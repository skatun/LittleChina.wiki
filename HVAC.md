## Introduction
There's no denying that fresh air is essential to humans - we need it to survive. In an ideal world we would be outside all day long breathing in clean, pure air. Unfortunately, this is not the case. We often have to be inside in poorly ventilated spaces, which can be detrimental to our health. It is important to have well-ventilated rooms at home and in the workplace. Here's why.

## Benefits
1. Control impurities
You may think that the air quality where you live isn't great, but it is often the case that the air inside is more polluted than the air outside. A good ventilation system will help expel a build up of pollutants, bacteria, moisture and nasty whiffs such as body odour.

2. Air regulation
Unless you have a ventilation system in place, you have no control of the air flow in a building. Too much fresh air can mean costly energy bills, which is why good ventilation makes perfect sense in so many ways.

3. Stop condensation
Condensation can lead to mould and rotten surfaces - something you want to avoid. Damp conditions and condensation can cause health issues such as allergic reactions and respiratory problems for many people. Good ventilation will help reduce these risks.

4. Reduce temperatures
When lots of people are in confined space, the environment can become hot and stuffy. A ventilated room will instantly be more comfortable - making for a more productive workplace.

5. Health benefits
Indoor air pollution coupled with bad ventilation can lead to a number of health problems including headaches, allergies, asthma, rashes and sinusitis. All of which can be avoided with the installation of a good ventilation system.

## Laws
In modern homes today it is required that you change the air with at least 1.2m^3 per hour per m^2 of floor area. For bedroom at least 26 m^3 per hour. So I have a 69sqm flat which then gives me 82.8m^3. So my system is SystemAir150 which full fill these [requirements](https://dibk.no/byggereglene/byggteknisk-forskrift-tek17/13/i/13-2/). However in my opinion its better to actual measure the environment and then adjust the ventilation thereafter. Here openhab comes to play.

## Sensors
We do have several sensor that check's that the environment is at is should.
1. CO2 sensor.
I use Netatmo sensors for this, but there are other sensors out there on the market
2. Humidity.
I use netatmo and miflora for this
3. Motion/Voice/Switch.
We can trigger special events such as cooking and going to the bathroom to boost the ventilation fan.

## Actuators
Modbus to cummincate with the systemAir

Dampers to control airflow to different rooms...

## CO2 Levels
What are safe levels of CO and CO2 in rooms?

|Levels|Description|
|---|---|
|250-350ppm|Normal background concentration in outdoor ambient air|
|350-1,000ppm|Concentrations typical of occupied indoor spaces with good air exchange|
|1,000-2,000ppm|Complaints of drowsiness and poor air|
|2,000-5,000 ppm|Headaches, sleepiness and stagnant, stale, stuffy air. Poor concentration, loss of attention, increased heart rate and slight nausea may also be present|
|5,000|Workplace exposure limit (as 8-hour TWA) in most jurisdictions|
|>40,000 ppm|Exposure may lead to serious oxygen deprivation resulting in permanent brain damage, coma, even death|

## Operation Levels
|Description|Levels|
|---|---|
|Presence absent |1|
|Humidity below 40% and day|2|
|Humidity above 70% and day|2|
|CO2 level below 800ppm|1|
|CO2 level above 800ppm and below 1400ppm and day|2|
|CO2 level above 1400ppm and day|3|
|CO2 level above 1400ppm and below 2500ppm and night|2|
|CO2 level above 2500ppm and night|3|

## Rule

``` Java

rule "Adjust Fan"
when
    Item Bathroom_Scene changed or 
    Item Livingroom_Scene changed or 
    Item Group_CO2_Max changed or
    Item Group_Humidity_Max changed or
    Item Group_Humidity_Min changed or
    Item vTimeOfDay changed or 
    Item Presence_Home changed
then
    logInfo("Notification", "Fan rule")
    // we run fan on low when we are away, if its night and CO2 level is below 2500
    if  (Presence_Home.state==OFF || (vTimeOfDay.state.toString.contains("NIGHT") && Group_CO2_Max.state as Number < 2500) ){
         logInfo("Notification", "Fan low, we run fan on low when we are away, if its night and CO2 level is below 2500")
        if (VillaventFan.state as Number !=1) { VillaventFan.sendCommand(1)}
    }

    // we run fan on medium when we are home and its night and CO2 level is above 2500 below 3000
    if  (Presence_Home.state==ON && vTimeOfDay.state.toString.contains("NIGHT") && Group_CO2_Max.state as Number >= 2500 && Group_CO2_Max.state as Number < 3000 ){
         logInfo("Notification", "Fan medium, we run fan on medium when we are home and its night and CO2 level is above 2500 below 3000")
        if (VillaventFan.state as Number !=2) { VillaventFan.sendCommand(2)}
    }
    
    // we run fan on max when we are home and its night and CO2 level is above 3000
    if  (Presence_Home.state==ON && vTimeOfDay.state.toString.contains("NIGHT") && Group_CO2_Max.state as Number >= 3000  ){
         logInfo("Notification", "Fan max, we run fan on max when we are home and its night and CO2 level is above 3000")
        if (VillaventFan.state as Number !=3) { VillaventFan.sendCommand(3)}
    }


    // Turn fan on max when entering bathroom for 3minutes and its daytime and we are home
    if ( (Presence_Home.state==ON && Bathroom_Scene.state as Number > 0  && vTimeOfDay.state.toString.contains("NIGHT")==false ){
        logInfo("Notification", "Fan Max, Turn fan on max when entering bathroom for 3minutes and its daytime and we are home")
        if (VillaventFan.state as Number !=3) { VillaventFan.sendCommand(3)}
        createTimer(now.plusSeconds(300))[|
            if (VillaventFan.state as Number !=1) { VillaventFan.sendCommand(1)}
        ]
    }

    // Turn fan on max when cooking for 30minutes and its daytime and we are home
    if ( (Presence_Home.state==ON && Livingroom_Scene.state as Number ==7  && vTimeOfDay.state.toString.contains("NIGHT")==false ){
        logInfo("Notification", "Fan Max, Turn fan on max when cooking for 30minutes and its daytime and we are home")
        if (VillaventFan.state as Number !=3) { VillaventFan.sendCommand(3)}
        createTimer(now.plusSeconds(3000))[|
            if (VillaventFan.state as Number !=1) { VillaventFan.sendCommand(1)}
        ]
    }

    
    // we run fan on medium when we are home and its day and CO2 level is above 1000 below 1500
    if  (Presence_Home.state==ON &&  vTimeOfDay.state.toString.contains("NIGHT")==false  && Group_CO2_Max.state as Number >= 1000 && Group_CO2_Max.state as Number < 1500 ){
         logInfo("Notification", "Fan medium, we run fan on medium when we are home and its day and CO2 level is above 1000 below 1500")
        if (VillaventFan.state as Number !=2) { VillaventFan.sendCommand(2)}
    }

    // we run fan on max when we are home and its day and CO2 level is above 1500
    if  (Presence_Home.state==ON &&  vTimeOfDay.state.toString.contains("NIGHT")==false  && Group_CO2_Max.state as Number >= 1500 ){
         logInfo("Notification", "Fan max, we run fan on max when we are home and its day and CO2 level is above 1500")
        if (VillaventFan.state as Number !=3) { VillaventFan.sendCommand(3)}
    }


    // we run fan on medium when we are home and its day and humidty level is above 70%
    if  (Presence_Home.state==ON &&  vTimeOfDay.state.toString.contains("NIGHT")==false  && Group_Humidity_Max.state as Number >= 70  ){
         logInfo("Notification", "Fan medium, we run fan on medium when we are home and its day and humidty level is above 70%")
        if (VillaventFan.state as Number !=2) { VillaventFan.sendCommand(2)}
    }

    // we run fan on medium when we are home and its day and humidity level is below 40%
    if  (Presence_Home.state==ON &&  vTimeOfDay.state.toString.contains("NIGHT")==false  && Group_Humidity_Min.state as Number <= 40 ){
         logInfo("Notification", "Fan max, we run fan on medium when we are home and its day and humidity level is below 40%")
        if (VillaventFan.state as Number !=2) { VillaventFan.sendCommand(2)}
    }


end

```

