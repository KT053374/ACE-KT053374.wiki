## Generators
Generators are used for spawning objects.  Those objects can be creatures, items, and containers.  

### The anatomy of a generator.
There are 2 parts to a generator.  The general generator properties (the Integers, Floats, etc.), and what are called profiles under “weenie_properties_generator”.

### General Generator Properties

_**Integers**_
```
Integer   Property                      Description
81        MaxGeneratedObjects           Maximum Generator Profile Slots (more on this below)
82        InitGeneratedObjects          How many profile slots will be generated when generator is initialized
100       GeneratorType                 Not Used in ACE
103       GeneratorDestructionType      When generator is destroyed, this is what happens to its spawns
142       GeneratorTimeType             When a generator is powered on or powered off
143       GeneratorStartTime            Epoc Time Stamp – Realtime Start
144       GeneratorEndTime              Epoc Time Stamp – Realtime End
145       GeneratorEndDestructionType   When generator is powered off, this is what happens to its spawns
```

**_Integer Property Notes:_**

Property **81-Maximum Generator Objects**  This is called a profile slot.  Basically, when the generator is initialized this is the maximum amount of generator profiles slots(i.e. spawns, each line/profile under “weenie_properties_generator”) that the generator will attempt to make every time the Regeneration Interval time is up.

Property **82-Initial Generator Objects**  The minimum amount of profile slots (i.e. spawns, each line/profile under “weenie_properties_generator”) that the generator will attempt to make when the generator is initialized.

Property **103-Destruction Type**  Options are below. Should be set to 2 (Destroy) unless you know what you are doing.
```
0	Undefined
1	Nothing
2	Destroy
3	Kill
```
Property **142-Time Type**  Options are below.  Generally, should be set to 0 (Undefined and is always on), unless doing night/day spawns (like Graveyard) or event based generation.  If you select 1 (RealTime), you will need to set properties 143 & 144. If you select 3 (Event), you will need to set String property 34.
```
0	Undefined
1	RealTime
2	Defined
3	Event
4	Night
5	Day
```
Property **143-StartTime** If you set Property 142 to 1 (RealTime), you will have to specify the start time here.  In EPOC time.  (need example)

Property **144-StopTime** If you set Property 142 to 1 (RealTime), you will have to specify the stop time here.  In EPOC time.  (need example)

Property **145-End Destruction** Type Options are below. Only used when a start and stop time is specified.  Should be set to a 1 (Nothing).
```
0	Undefined
1	Nothing
2	Destroy
3	Kill
```


_**Floats**_
```
Float   Property                 Description
41      RegenerationInterval     How often a gen will try to spawn something (seconds)
43      GeneratorRadius          How big of a circle a generator can spawn an object. For use with scatter
121     GeneratorInitialDelay    Default is 0 (seconds). Only applies for Generators that have a GeneratorTimeType > 0
```
_**Float Property Notes:**_

Property **41-Regeneration Interval**  This is in seconds.  The is how often the generator will attempt to generate a profile under “weenie_properties_generator” if there is a vacant slot from Property 81-Maximum Generator Objects (i.e. if a generated mob has been killed, an item picked up, or container item generated).

Property **43-Generator Radius**  This is only used if Scatter is used on a generator profile.  This will be discussed more in the Generator Profiles section.

Property **121-Initial Delay**  This is in seconds. How long after the generator is initialized before generator tries to spawn an object.

_**Boolean**_
```
Bool    Property                         Description
74      GeneratorAutomaticDestruction    For Live Events. If True, will destroy the Generator after all profiles are killed.
                                         Will not respawn generator (Not used currently)
```
_**Boolean Property Notes:**_

Property _**74-Auto Destruction**_   It appears this was For Live Events in retail. If True, will destroy the Generator after all profiles are killed.  Generator will delete itself after all current spawns have been killed or picked up. Will only return on server restart or landblock unload/reload


_**String**_
```
String    Property          Description
34        GeneratorEvent    Unique name of Event this generator is associated with
```
_**String Property Notes:**_

Property **34-GeneratorEvent**  For generators with GeneratorTimeType 3 (Event), this string is a unique key for the world to track when an event is started and stopped, usually via emotes on NPCs in reaction to various things occurring.

### Respawn

**RegenerationInterval** - how often the generator checks to see if something needs respawned (in seconds)<br>
**Delay** - the minimum amount of time for something to respawn (in seconds)

Minimum amount of time for something to respawn: **Delay**<br>
Maximum amount of time for something to respawn: **Delay + RegenerationInterval**

If **Delay** is 3 minutes, and **RegenerationInterval** is 15 minutes, something will respawn in the next 3 - 18 minutes

Note: other factors such as GeneratorProfiles may affect this