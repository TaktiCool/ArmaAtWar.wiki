# Kit System
## Definitions
### Kit
A kit defines:
- a group attribute which is used for kit limitations
- name and icon for others to identify your kit (visible in nametag)
- special attributes that allow you more than others can do (e.g. use vehicles, improved wound treatment, etc.)
- the gear you have at spawn

### Kit group
THERE IS ONLY ONE KIT GROUP PER SQUAD (and the common group)  
A kit group defines:
- groupSize: the maximum member count of the squad
- requiredGroupMembersPerKit: how many players have to be in squad to make ONE KIT OF THE GROUP selectable for your squad
- requiredPlayers: how many players have to be at your side to make ONE SQUAD OF THIS TYPE available for your side
- requiredGroups: how many squads the have to exists at your side to make ONE SQUAD OF THIS TYPE available for your side

## Kits
### Rifleman
This is the normal soldier without any special stuff.
### Squadleader
This kit is only available ONCE PER SQUAD. It contains some equipment for better commanding (e.g. GPS, Binocular, colored smoke grenades).
### Medic
This kit allows improved treatment of wounds. The rest of the gear is like the rifleman.
### Automatic rifleman
This kit has a machine gun.
### Grenadier
This kit has an under-slung grenade launcher.
### Marksman
This kit is like rifleman with better scope and DMR rifle.
### Anti-Air
This kit has an AA launcher.
### Light Anti-Tank
This kit has an unguided AT launcher.
### Heavy Anti-Tank
This kit has an guided AT launcher and probably more ammunition than the LAT kit.
### Heavy machine gun
RATATATATATATATATATATA
### Ammo bearer
This kit has a big backpack with a lot of ammunition.
### Engineer
This kit allows player to repair damaged vehicles. Gear is like rifleman.
### Driver
This kit allows player to drive armored vehicles.
### Crewman
This kit allows player to sit at vehicle cannons.
### Pilot
This kit allows player to fly helicopters.
### Sniper
This kit has a ghillie suit and a sniper rifle.
### Spotter
This kit has a ghillie suit and a rangefinder.
### Specialist
This kit has a silencer.
## Kit classifications
### Common
This kit group contains kits that everyone can use at any time.
- Rifleman
- Medic
- Squadleader (only ONCE er squad)

### Enhanced
This kit group represents a rifle squad.

groupSize: 9  
requiredGroupMembersPerKit: 2  
requiredGroups: 1  
requiredPlayers: 1  

- Automatic rifleman
- Grenadier
- Marksman
- Anti-Air
- Light Anti-Tank
- Engineer

### Heavy
This kit group represents a weapon squad.

groupSize: 9  
requiredGroupMembersPerKit: 2  
requiredGroups: 3  
requiredPlayers: 15  

- Heavy Anti-Tank
- Heavy machine gun
- Ammo bearer

### Recon
groupSize: 4  
requiredGroupMembersPerKit: 1  
requiredGroups: 4  
requiredPlayers: 20  

- Sniper
- Spotter
- Specialist

### Vehicleoperators
groupSize: 4  
requiredGroupMembersPerKit: 1  
requiredGroups: 2  
requiredPlayers: 10  

- Driver
- Crewman

### Pilots
groupSize: 4  
requiredGroupMembersPerKit: 1  
requiredGroups: 2  
requiredPlayers: 15  

- Pilot
- Crewman