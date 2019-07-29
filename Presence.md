## Introduction
I believe the term “Presence” takes on multiple levels of scale and granularity, which could be serviced by different techniques. So the first question you should ask yourself what should you use the presence for? Do you need it at all?
I personally use it for 3 things: Light control, Heating and Notification, we will get back to this later, lets first start with some definition:

* Intra-building: Within a room in a building (e.g, FIND 158, bluetooth beacon,camera, or similar).

* On Premises: Inside or within a very short distance of a building or other finite location (e.g, geofence of 7 to 50 meters from building/location boundary, depending on location ‘footprint’ and urban/suburban/exurban density considerations). Phone WIFI presence could work here.

* Near Premises: Within some end user definable distance as ‘near’, in order to identify when a person is approaching/leaving home for purposes of HVAC control, outside light control, setting security system mode, etc. There could be multiple geofences of differing distances for different purposes (as HVAC control may need more time to ramp up, as one example) 0.5 to 3 kms might be such example distances, with the aforementioned urban/suburban/exurban considerations. Owntracks1 or other solutions could work here

* Away: Anything considered beyond ‘Near Premises’.

## Timing
Timeliness is another important aspect, as different User Stories have differing needs. Knowing the presence of a person with respect to whole house HVAC or security mode settings only requires knowing within a 10-20 seconds that a person has entered or exited a Near Premises geofence. Intra-building movement events for Lighting or ‘following’ music, as two examples, would be expected to react below 1 seconds. Near Premises events for heating needs to be known at least 20 minutes before.

Hence, “Presence” can be realized with a combination of techniques, tailored to the specific circumstances and objectives. This is how I do it:

I have a switch item called Presence_Home which expires every 20 minutes. 20 minutes needs to be slightly larger than the update rate of any of your sensors.

The easy part is to detect if you are sure you are at home, the tricky part is to find out that absolutely no one is at home! (Guest might sleep and you went to work, you dont want them to wake up 3 hours later to a freezing cold flat do you?, because presence assumed since your phone left the premises that no one is home…)

## Sensors
Lets make a list of items that triggers that you are home:

Phone
I do have phone, fitbit, so does my girlfriend, however I can not expect all guest to have so, So after using OH for 3 years I actually removed the phone from presence detection at home , however I would recommend using the phones bluetooth and wifi if you can set static IP to your device in your router(I can not sadly…)

Light switches Everytime light switch are pressed send Presence_Home.sendCommand(ON)

Voice control Everytime Alexa/Google Home etc receives a command Presence_Home.sendCommand(ON)

Noise control Everytime noise level above 40dB detected send Presence_Home.sendCommand(ON) Nice when watching a movie!
noise

CO2 level Everytime CO2 level is above 500ppm send Presence_Home.sendCommand(ON) Only way to detect that someone is sleeping as far as I know…


Camera On every detection send Presence_Home.sendCommand(ON) Only way to detect that guest are at your place.