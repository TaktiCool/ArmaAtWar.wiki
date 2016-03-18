# Deployment system

## Attributes

### ID
Each deployment point need an unique id.

### Name
This is the name which is visible to the players.

### Icon

### Position

### Condition

### Arguments

### Objects

## Base
Each side has its own base. The base has to be exist at any time.  
The base is a valid spawn point for any player at any time.  
The base cannot be moved during the game.  

## Rally point
Rally point are additional spawn points per squad.

### Placement
A player can place a rally point under the following conditions:
* He has to be squad leader
* He can not place a rally while inside a vehicle
* The last rally in the squad must not be placed within the last X seconds
* There have to be at least X players of the same side within a Y meter radius
* There must not be another rally point within a X meter radius

_X and Y are settings which can be changed in config_  

When a new rally gets placed 