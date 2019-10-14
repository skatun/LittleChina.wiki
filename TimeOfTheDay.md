# Time of the day

Often in home automation one has certain rules they want to run at certain times or have the home automation exhibit different behaviors for different times of day. The naieve approach would be to do the time comparisons inline in each Rule that cares about the time of day. This DP provides an alternative approach.

This DP is particularly suitable for tracking any sequence of events that are denoted by a starting event, not just time. In fact, this DP is really just a simple state machine and can be applied to any similar problem. Other examples include tracking important dates, seasons of the year, controlling an irrigation system (the end of one zone triggers the next zone), etc.

|State|Start|End|
|---|---|---|
|MORNING|06:00(mon-fri), 08.00(sat-sun|Sunrise or 08.00(mon-friday), 10.00(sat-sun)|
|DAY|Sunrise or 08.00(mon-fri),10.00 (sat-sun) and 16.00(mon-fri)|Sunset - 90 minutes or 20.00|
|WORK(mon-friday)|09.00 or voice command|16.00 or presence detection|
|EVENING|Sunset - 90 minutes or 20.00|Sunset or 23.00|
|NIGHT|23:00(mon-fri),24:00 (sat-sun) or voice command |06:00|