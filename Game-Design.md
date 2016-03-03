Project Reality: ArmA 3 ► Design Documentation

This is a list of features and systems that were being designed for Project Reality: ArmA 3, and should be either redesigned or reintegrated before the next release.

**Basic Features:**
Systems that serve to supply the basic interaction and game mechanics for a mission.

**_1. Advance & Secure system._**

> A simple, dynamically generated, and easily customizable advance and secure gamemode. Each objective should spawn randomly at a predesignated list of potential locations to increase replay-ability. Ideally placing these potential locations should be simple for an end-user, as creating new missions for new maps will be a high priority among community members.

> Also I should reiterate. We should only have a single mission for each ArmA map, and the mission should expand across the ENTIRE playable area. Advance and secure has the excellent side-effect of concentrating combat regardless of the map size, and we have tested this extensively. Therefor... ideally we should only create one mission per map, since our missions should be highly re-playable, dynamic, and concentrated regardless of player number.
***

**_2. Advanced object interaction._**

> A system for moving, loading, and unloading crates, items, and objects (preferably multiple levels of loading, items --> small crates --> large crates --> vehicles.) This should be the backbone for all our logistics management systems. No magical "unpack" or "deploy" actions. 

> For example... if you would like to deploy a TOW emplacement, simply request a preloaded TOW crate from base (which has sandbags, TOW ammunition, and a TOW launcher preloaded) transport to the front line, and simply remove the TOW launcher from its crate and assemble it (as well as the ammunition box, containing ammunition, and fortification materials.)

**_3. Team ticket system._**

> A system for tracking, managing, and enforcing team ticket penalties. This system should also manage team victory.

> * Infantry: 1 ticket
> * Jeep or truck: 2 tickets
> * Transport helicopter: 5 tickets
> * APC/AAV/RECON: 5 tickets
> * Tank or IFV: 10 tickets
> * Jet or attack helicopter: 10 tickets

**Player Management Features:**
These are systems that power player interaction, player management, and team management. Many of these systems and features are purposefully different from comparable Project Reality systems, so be sure to keep an eye out for differences.

**_1. Spawn selection system._**

> This system should be exceedingly basic. Preferably a simple menu that includes no more than a map which lists active spawn-able locations for the player. All players spawn with no gear, however they can easily arm themselves from all spawn-able locations (as all spawn-able will have armories as a requirement.) 

> The removal of "spawnable" kits was a conscious decision, one that we believe works much better with ArmA's inventory system. This still allows players the flexibility to outfit themselves as needed, but flows much better with ArmA's design, and limits their ability to exploit the much more in-depth inventory system.

**_2. Squad management system._**

> Allowing players to create, join, and manage player squads. We originally used the "End Game" squad system for this, however if you believe you can create something just as fluid, simple, accessible and aestheticly pleasing... then send it to Bluedrake42 for review and it will be implemented (if it meets those requirements)

**_3. Role management and request system._**

> Allowing players to request equipment from both home and forward bases, limited by their team size, squad size, and the maximum number of kits per team/squad. When a player "requests" a kit, they are actually converted into the corresponding unit, and given the corresponding unit's default gear. Note there should never be a "rearm" button, players can simply reselect their class (or any other available class) from the role menu to resupply their default loadout.

> This system should (as all our other systems) be exceedingly simple, but also entirely independent from other systems. The role management/request menus is ONLY activatable from the following areas, and will ONLY make the corresponding kits available for players to request/rearm from.

> * _Primary base_ - all basic, advanced, and specialized kits (everything below... plus pilot, crewman, recon/sniper, and diver classes)
> * _Forward outposts_ - basic & advanced infantry kits only (everything below... plus engineer, anti personnel, heavy anti tank, anti air, marksman and heavy machine gunner classes)
> * _Rally points_ - basic infantry kits only (only officer, rifleman, medic, automatic rifleman, grenadier, specialist, and light anti tank classes)

> Players are only allowed to rearm or change classes once every five minutes for basic classes, once every 10 minutes for advanced classes, and once every 15 minutes for specialized classes.

> **Kit team/squad limitations**

> * All recon/sniper kits are limited to one each for a team of less than 25 players, and two each for a team of above 25 players, and require a squad of at least two to request.
> * All HAT/AA/Engineer kits are limited to four each for a team of less than 25 players, and two each for a team of above 25 players, and require a squad of at least four to request.
> * All LAT/HMG/AR/Marksman/Grenadier/Specialist kits are unlimited, but require a squad of at least three to request.
> * Officer kit requires the player to be a squad leader, and requires a squad of at least two to request.
> * Pilot/Crewman kit requires the player to simply be in a squad.
> * All Medic/Rifleman kits have no requirements, and can be requested on demand.

**Advanced Features:**
Features that have more finely tuned game-play impacts, and need to be carefully considered and designed to maintain their effectiveness. However they are no less critical to game-play.

**_2. Pilot/crew vehicle restrictions._**

> This system restricts vehicles from being operated by any class other than their respective pilot/crew classes. The following lists all available vehicle classes, and the respective vehicles which can be controlled. Following this list, is a list of all vehicles which have specialized requirements for certain positions, and what those requirements are.

> * Combat pilot: can pilot all combat aircraft.
> * Logistical Pilot: can pilot all logistical aircraft.
> * Logistical Crew Chief: can man all logistical aircraft weapon platforms.
> * Crewman: can operate all primary positions for heavy armored vehicles.

> ! Heavy armored vehicle requirements: gunner positions require a manned driver position to operate.

**_2. Logistical management and request system._**

