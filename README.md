# Fire

A simple fire simulation.  The simulation takes real height data and generates vegetation, randomly, based upon parameters.  The parameters can be changed to provide different starting conditions.  Ignition points can be added anywhere on the map and the simulation started.

## Parameters

The parameters that control the simulation are,

|parameter|value|description|
|:---|:---|:---|
|seed|int 1 - *|This is the starting seed for the pseudo random number generator used when generating vegetation data on a map.|
|scale|int 1 - *|The map scale, in meters.|
|vegetation probability|float 0 - 1|This number controls the base probability of vegetation.|
|vegetation density decay|float|This number affects the vegetation density decay with increasing altitude, as exp(-x * c) where c is this parameter.|
|vegetation humidity decay|float|This number affects the vegetation humidity decay with increasing altitude, as exp(-x * c) where c is this parameter.|
|max ignition time|int 1 - *|This is the maximum time an ignition will remain in the simulation, in milliseconds.|
|max fire time|int 1 - *|This is the max time a fire will burn in the simulation, in milliseconds.|
|wind direction|selector|This is the wind direction 0 being North, or up on the map.|
|wind speed|int 0 - *|This is the wind speed, 0 is no wind|
|sun angle|int 0 - *|This is the angle of the sun on the map, in degrees|

## Running the sim

linux
```bash
run small
```

windows
```windows
run
```
other options are available, "run slope", "run big" for different maps.

## Controls

|Key|Function|
|:---|:---|
|S|Start/Stop toggle simulation|
|R|Reset simulation|
|Q|Quit simulation|

Use the mouse to create ignition points.  Parameters can be updated on the parameter dialog.

## Data
Map data can be downloaded from [opentopography](https://portal.opentopography.org/)
