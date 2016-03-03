Project Reality: ArmA 3 ► Design Documentation

This is a list of features and systems that were being designed for Project Reality: ArmA 3, and should be either redesigned or reintegrated before the next release.

**Basic Features:**
Systems that serve to supply the basic interaction and game mechanics for a mission.

**_1. Advance & Secure system._**

> A simple, dynamically generated, and easily customizable advance and secure gamemode. Each objective should spawn randomly at a predesignated list of potential locations to increase replay-ability. Ideally placing these potential locations should be simple for an end-user, as creating new missions for new maps will be a high priority among community members.

> Also I should reiterate. We should only have a single mission for each ArmA map, and the mission should expand across the ENTIRE playable area. Advance and secure has the excellent side-effect of concentrating combat regardless of the map size, and we have tested this extensively. Therefor... ideally we should only create one mission per map, since our missions should be highly re-playable, dynamic, and concentrated regardless of player number.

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

**_4. Vehicle spawn system._**

> All vehicles should have specific respawn times on death and in some cases delayed respawn times from round start. 

> * Close Air Support Aircraft - 20 minutes delayed spawn from round start, and 20 minutes respawn on death
> * Heavy Armored Vehicles - 20 minutes delayed spawn from round start, and 15 minutes respawn on death
> * Light Armored Vehicles - 20 minutes respawn on death
> * Logistic Aircraft - 10 minutes respawn on death
> * Light Vehicles (armed) - 10 minutes respawn on death
> * Light Vehicles (unarmed) - 5 minutes respawn on death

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

> This system is very completely and consciously different from the original Project Reality logistical system. 

> As opposed to generic highly scripted crates that allow players to "deploy" emplacements nearby... we instead allow players to request simple preloaded crates carrying specific materials that can be used in the field. We feel this design helps implement Project Reality's logistical mentality in a way which is compatible with ArmA's detailed inventory system.

> Officers and logistical crew chiefs/pilots are able to request supplies from primary bases and forward outposts. Primary bases carry larger materials, while forward outposts primarily carry munitions and basic supplies. The following list outlines where supply crates are available, how often they can be requested, and what materials they contain.

> Emplacements:

> * Forward Outpost Crate (requestable from Primary Base, 3x per 30 minutes) - Can be deployed into a forward outpost. Contains 25 assorted sandbags, 10 basic ammunition crates, 5 advanced ammunition crates, 2 heavy ammunition crates, 3 heavy machine gun emplacements, and 6 heavy machine gun emplacement magazines.
> * Heavy Machine Gun Crate (requestable from Primary Base, 5x per 30 minutes) - Contains 15 assorted sandbags, 2 heavy machine gun emplacements, and 4 heavy machine gun emplacement magazines.
> * Heavy Anti Tank Crate (requestable from Primary Base, 2x per 30 minutes) - Contains 15 assorted sandbags, 2 heavy anti tank emplacements, and 2 heavy anti tank emplacement magazines.
> * Heavy Anti Air Crate (requestable from Primary Base, 2x per 30 minutes) - Contains 15 assorted sandbags, 2 anti air emplacements, and 2 heavy anti air emplacement magazines.
> * Mortar Crate (requestable from Primary Base, 1x per 30 minutes) - Contains 15 assorted sandbags, 2 mortar emplacements, and 2 mortar emplacement magazines.

> Basic Supplies:

> * Foritification Supplies (requestable from Primary Base & Forward Outpost, 15x per 30 minutes) - Contains 25 assorted sandbags.
> * Medical Supplies (requestable from Primary Base & Forward Outpost, 15x per 30 minutes) - Contains 25 patches, 5 medikits, and 10 color signal smoke grenades.

> Basic Munitions:

> * Basic Ammunition (requestable from Primary Base & Forward Outpost, 15x per 30 minutes) - Contains 25 rifleman magazines, 15 auto-rifleman magazines, 10 marksman magazines, 15 standard grenades, 10 standard smoke grenades, 15 underslung grenades, 10 underslung smoke grenades, 10 color signal smoke grenades, and 8 light anti tank rounds.
> * Advanced Ammunition (requestable from Primary Base & Forward Outpost, 10x per 30 minutes) - Contains 25 caseless magazines, 15 sniper rifle magazines, 20 sidearm magazines, and 10 color signal smoke grenades.
> * Heavy Ammunition (requestable from Primary Base & Forward Outpost, 5x per 30 minutes) - Contains 15 light anti tank rounds, 8 heavy anti tank rounds, and 8 anti air rounds

> Emplacement Munitions:

> * HMG Munitions (requestable from Primary Base & Forward Outpost, 10x per 30 minutes) - Contains 5 heavy machine gun emplacement magazines
> * HAT Munitions (requestable from Primary Base & Forward Outpost, 5x per 30 minutes) - Contains 2 heavy anti tank emplacement magazines
> * AA Munitions (requestable from Primary Base & Forward Outpost, 5x per 30 minutes) - Contains 2 heavy anti air emplacement magazines
> * Mortar Munitions (requestable from Primary Base & Forward Outpost, 2x per 30 minutes) - Contains 2 mortar emplacement magazines

> Vehicle Supplies:

> * Field Repair Crate (requestable from Primary Base & Forward Outpost, 3x per 30 minutes) - Contains 5 toolkits
> * Field Rearm Crate (requestable from Primary Base & Forward Outpost, 3x per 30 minutes) - Allows a single vehicle to be completely rearmed once.
> * Field Refuel Crate (requestable from Primary Base & Forward Outpost, 3x per 30 minutes) - Allows a single vehicle to be completely refueled once.

**_3. Forward deployment system._**

> Since ArmA is a large place, and since we plan on using the entirety of each map for our mission, a basic system which allows vehicles and personnel to rapidly deploy to forward outposts is essential.

> Forward deployment allows any player to teleport from a _Primary Base_ to a _Forward Outpost_, and/or a _Forward Outpost_ to a _Rally Point_. Officers and crewmen are able to teleport an entire vehicle (and all its containing supplies) that they are operating (as long as it is not an aircraft) from a _Primary Base_ to a _Forward Outpost_ (but not from a forward outpost to a rally point.)

> Additionally, forward deployment does not allow players to teleport BACK from a rally point to a forward outpost, or from a forward outpost to a primary base. Once a player and/or vehicle has been deployed to a forward deployment point, they will be unable to deploy in the opposite direction to return from the base which they deployed from.

> For example if a tank deploys from primary base to a forward outpost, in order to return to a primary base the vehicle will be forced to return manually. If a player deploys from a forward outpost to a rally point, in order to return to the primary outpost they will be forced to return manually.

> Players can deploy to a forward deploy point from anywhere within a 100 meter radius of their primary base, or anywhere from a 50 meter radius of a forward outpost. Once the forward deployment option has been selected, a confirmation dialogue should appear to confirm the player is not deploying by accident (since once deployed... the player will not be allowed to return the same way.)

> Additionally, only members of the same squad can deploy the a squad's rally point from a forward outpost.

> This system can be used to move supplies, vehicles, and personnel to the front lines, and will make Forward Operating Bases a much larger priority for each team to deploy and defend.

**Balancing Fixes:**
Aspects of ArmA that are unbalanced, broken, or need fixing to help make Project Reality style game-play more comfortable for existing players. These are things that may be fundamental issues, and as such may be hard to fix, redesign, or rebalance. However only items that we feel are unavoidably problematic are listed here, so they are no less important to try and fix.

**_2. Aircraft targeting systems._**

> Currently all guided missiles have an overly simplistic targeting system which makes their usage considerably overpowered and unrealistic. While this isn't as large an issue with ground combat, its a much larger issue with air combat, specifically with air to ground combat. 

> Aircraft are currently able to fly over an area, and have a targeting computer automatically detect and engage any hostile ground vehicle simply by repeatedly pressing the "next target" key. This allows aircraft to destroy any ground target, regardless of cover, countermeasures, concealment, or any other factors, making their use exceedingly unbalancing. Even while unarmed, the air to ground radar is unrealistically powerful in revealing enemy locations.

> Hopefully our team can find a way to considerably decrease the effectiveness of air to ground guided weapons... by removing the "auto detection" radar entirely, forcing air to ground guided weapons to be guided manually, or by decreasing the detection range and direction by a considerable amount.

> Until these things are done, air assets in Project Reality: ArmA 3 will need to be severely restricted in either availability or armament.