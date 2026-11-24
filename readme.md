# ScriptFixSA

<p align="center">
  <img src="https://i.ibb.co/jkphV2dG/logo.png" alt="Logo">
</p>

ScriptFixSA aims to provide bugfixes and quality of life improvements to the original scripts. It also restores some of the cut content, but only the type that was cut unintentionally (due to a code bug) or something that developers likely forgot to add due to tight deadlines and that doesn't break the plot, characters or game's lore. There's no intent to reuse every bit of unused content for the sake of it, or to recreate cut/rumored missions. Based off of [UndefinifiedGrove](https://github.com/Sergeanur/UndefinifiedGrove). Heavily inspired by [SCFIX-Liberty](https://github.com/Sergeanur/SCFIX-Liberty), [SCFIX-Miami](https://github.com/Sergeanur/SCFIX-Miami), [GTA-SA---SCM-Fixes](https://github.com/Domiiniik/GTA-SA---SCM-Fixes) and [TTDISA](https://gtaforums.com/topic/939012-things-to-do-in-san-andreas-volume-ii/)

Relevant or otherwise interesting changes to the scripts were marked with a `FIXEDGROVE` comment.

New global variables are stored in Hotdog.sc to avoid changing vanilla offsets.

Currently in beta status.

## Download

Get latest release here: https://github.com/BagelBoy9272/ScriptFixSA/releases

## Installation
Read [save files](#save-files-compatibility) and [mod compatibility](#mod-compatibility) notes below first.

Extract the downloaded .zip file and put the `ScriptFixSA` folder into your modloader folder. Alternatively, you may move the `data` folder to the root directory of your game.

## List of changes

<details><summary>Click here to expand</summary>
<br>

®️ = (some) listed changes from official post PC 1.0 revisions.

**General:**
- Based on the latest official version (JP 2007), with merged changes from latest PC branch, without censorship
- Refactored code bloat created by the Japanese support
- Removed On Mission flag checks in some missions that were meant to bypass compiler errors
- Made cutscene skips consistently use IS_SKIP_CUTSCENE_BUTTON_PRESSED instead of a cross or circle button press check
- Corrected 'missions attempted' and 'missions passed' stats.

**Intro cutscene:**
- Fixed text fading to be independent of framerate
- Fixed stretched text
- Restored pre-JP size for text
- Restored console train speed

**Big Smoke/Sweet & Kendl:**
- Fixed drive-by Ballas standing still to the right of the player after the Mulholland Intersection cutscene, instead of being teleported and frozen under the map
- Made Groves hate scripted ballas
- Made Ballas respect scripted ballas
- Changed Ballas' models to be random
- Fixed the help text for BMX so it can show up while dialogue is happening

**Ryder:**
- Fixed Ryder's car spawning only being turned ON on mission pass
- Removed pause between Ryder's lines if the player has a Ryder-approved haircut
- Added ability to skip ending cutscene

**Tagging Up Turf:**
- Sweet now switches to the driver's seat before driving off
- Fixed Sweet being parked at Grove Street after driving off
- Added ability to skip ending cutscene

**Cleaning the Hood:**
- Fixed bat pickup clipping into the ground
- Removed "IS_IN_CAR" checks for the dialogue, to make it flow more naturally
- Made Ryder aggresive towards the drug dealer and the enemies inside the crack den
- The cutscene with the dead drug dealer will fade out if skipped
- Fixed chars not being set in their intended locations if you skip the cutscene inside the crack den
- Made 'drugged' chars inside the crack den silent
- Added an anim to Ryder in the ending cutscene
- Made player and Ryder look at eachother in the ending cutscene to make it look more natural
- Added ability to skip ending cutscene
- Changed Ballas' models to be random
- Tidied up some code

**Drive-Thru:**
- Fixed Sweet and Smoke changing seats after the drive-thru cutscene
- Changed Ballas' Tec9s to Uzis
- Made freeroam Ballas respect scripted Ballas
- Made Groves hate scripted Ballas
- Restored audio for the failed cutscene

**Nines And AKs:**
- Made "cycling through targets" help box only show up if using a controller, otherwise display unused help box about gun recoil
- Restored help text about weapons while going to Smoke's place
- Removed jumpcut and arbitrary wait before the Mission Passed text after exiting the clothes shop

**Drive-By:**
- Fixed player floating a bit at the start of the mission
- Changed Ballas' Tec9s to Uzis
- Changed Ballas' models to be random
- Increased upper limit in random number generator, bringing back 2 unused voice lines

**Cesar Vialpando:**
- Fixed ghost town after getting the Savanna and before entering Loco Low Co.
- Lowrider meet peds are only deleted after the cutscene
- Fixed mission passed tune not playing

**Sweet's Girl:**
- Fixed possible softlock in the initial cutscene
- Fixed overlapping Emmet icons
- Changed Grove's models to be random

**High Stakes, Low-Rider:**
- Fixed black screen if you managed to destroy Cesar's car before the race

**Home Invasion:**
- Fixed Ryder vanishing in the ending cutscene
- Made player look at Ryder during 'CJ, you gotta get it into your head...' line to make it look more natural
- Moved task clearing after the fade out so they aren't stopped suddenly during it

**Catalyst:**
- Removed check that prevented Ryder from teleporting to intended location in ending cutscene
- Added facial talk anim to voicelines
- Added ability to skip intro cutscene
- Fixed a bug where the car conversation wouldn't resume if you got out of the car
- Replaced fake explosion with real explosion, bringing back unused lines and the possibility to destroy the car in the box throwing section
- Fixed a now revealed bug where the unused quotes in the box throwing section would trigger when a box was thrown, and not when it exploded
- Changed Grove's Uzis to Tec9s
- Changed Balla's Greenwood to a Tahoma
- Changed some models to be random
- Made the Grove member get out of the car instead of disappearing in the ending cutscene
- Made player stop looking at Ryder before the fade out in the ending cutscene
- Tidied up some code

**Robbing Uncle Sam:**
- Added a fade in after the initial cutscene
- Fixed 'Now get in there and open the damn gate!' line not playing at 30 FPS due to the gate closing sooner at higher framerates

**OG Loc:**
- Added facial talk anim to voicelines
- Fixed double printing of trip skip help box
- Reverted a timer that was set to zero for debug
- Deleted redundant DRAW_SPHERE calls, and moved it to after the cutscene where you go to Freddy's house ends
- Removed "IS_IN_CAR" checks for the dialogue after killing Freddy, to make it flow more naturally
- Increased upper bound in a random number generator, bringing back an unintentionally unused random car plate
- If you kill Freddy before he reaches his destination, the cutscene at the basketball court will play as dialogue instead, and you won't be teleported away
- Don't despawn the bikes after the cutscene at the basketball court

**Running Dog:**
- Added facial talk anim to voicelines
- Fixed an animation check that was supposed to make the running vagos member faster
- Made Smoke respect player and Grove members, so he doesn't shoot them if provoked
- Fixed overlapping Emmet icons

**Wrong Side Of The Tracks:**
- Added facial talk anim to voicelines
- Added small pause before the dialogue plays on the way to the train station
- Made the 3rd vagos member use his skin from the cutscene
- Now you can kill the 4th vagos member before he gets killed by the railing
- In case of the railing killing him, an unused voice line plays
- Now smoke's warning for the second train will only play if you choose the lower path, otherwise, an unused voice line plays
- Removed "IS_IN_CAR" checks for the dialogue on the way back, to make it flow more naturally
- Added ability to skip ending cutscene
- Made difficulty flag global, so now it works as intended
- Restored objective text when you get out of the car
- Tweaked order of widescreen commands so they aren't set during a fadeout, only after one

**Just Business:**
- Added facial talk anim to voicelines
- Restored a possibly unintentionally unused line
- Made difficulty flag global
- Made 'manual aim' help box only show up if using a controller
- Scripted Uzi is only given if you don't have already have a weapon in the same slot

**Doberman:**
- Guy at end would have random voice lines

**Burning Desire:**
- Added facial talk anim to voicelines
- Now if player already has molotovs, they are not required to go pick them up in the alley
- Fixed Vagos using a speech table that didn't have any lines for them
- Added animation for Denise in a cutscene
- Added ability to skip ending cutscene
- Added timers to ending cutscene to prevent softlocks
- Proofed Denise in ending cutscene to prevent softlocks
- Remove the alley molotov pickup in cleanup

**Madd Dogg's Rhymes:**
- Removed stray marker on the map after exiting the mansion

**House Party:**
- Added facial talk anim to voicelines
- Fixed repeated gang member skins
- Added extra gang member skin variant
- Increased upper bound in a random number generator, bringing back an unintentionally unused random car plate
- Gave correct animation group to ryder
- Changed Balla's Tec9s to Uzis

**Los Sepulcros:**
- Removed respect requirement to enable unused part of the mission back

**Reuniting The Families:**
- Added facial talk anim to voicelines 
- Added facial talk anim to Grove members outside the motel
- Added back missing subititles for swat lines
- Added "fake" wanted level after reaching the motel
- Scripted shotgun is only given if you don't already have a weapon in the same slot
- Fixed code for healing the player setting his health to 100 even if he had more 
- Disabled collision for Grove member that falls from the railling, and made him silent 
- Slightly adjusted dead Grove member position to avoid clipping and make sense contextually 
- Changed detection radius a bit for breach door swats, and made one stand rather than duck to match his anim 
- Grove member behind table will now shoot the swats in the hallway, and will die if he's not dead after a certain point 
- Fixed a bug where the upside down swat would sometimes freeze after killing him, fixed muzzleflash and trace positions, fixed him not hitting you if you're crouched, and Increased damage and reduced time between shots 
- Fixed CJ still moving his mouth after 'It's Smoke and Ryder!' line 
- Fixed facial anim for CJ's 'hit the gas' line
- Made difficulty flag global, so now it works as intended
- Added CJ and Sweet to donuts cutscene 
- Fixed cop car not breaking all the scaffolding when he crashes through it in the chase section 
- Replaced reused nonsensical 'Hey CJ, watch to the left' line with unused Smoke line
- Restored unused car recording near the end of the mission 
- Added back commented fences in heli setpiece 
- Fixed heli going limp in the next camera shot
- Opened front passenger seat of Sweet's car in the final cutscene
- Fixed jarring time shift in the ending cutscene caused by the script setting the time to 7:00 AM 
- Fixed characters not using their intended animation groups 
- Fixed "stealing" of player's rifle
- Tidied up code to accomodate new changes under the size limit

**Green Sabre:**
- Fixed Grove member floating a bit in a cutscene
- Fixed Flint County barriers being removed even if you didn't pass the mission

**Local Liquor Store:**
- Increased upper bound of random number generator, improving randomness for the 'they are getting away' line selection
- Decreased lower bound of a random number generator, bringing back an unintentionally unused line when you get in the quadbike

**Tanker Commander:**
- Proofed Whittaker in final cutscene to prevent softlocks

**Small Town Bank:**
- Fixed player's position at the start of the mission
- Fixed facial talk anim

**Against All Odds:**
- Added ability to skip first cutscene after the first voiceline played
- Made the black screen before exiting the interior in cutscene shorter

**Big Smoke's Cash:**
- Fixed mission cancelling suddenly if player gets a phonecall
- Courier blip is only added if the mission was accepted
- Earnings and Weekday reminder are only displayed if the mission was accepted
- Added mission passed tune
- Gave a weapon to the courier, in case he ever gets out of the car
- Increased upper limit in a random number generator, bringing back a unintentionally unused route
- Increased cash reward: each crate rewards you with $1200, for a total of $7200
- If no crates are on the road, the 'Pick up the cash' text is cleared
- The mission can no longer be rejected if the player cancels the phonecall the first time around
- If player starts another mission, the mission will be considered "cancelled" and will effectively be treated as if it wasn't accepted
- The courier and his car are made vulnerable on mission cleanup
- If the player completes the mission (collects all crates) the courier will try to pursue the player, and the goons will keep shooting the player

**Yay Courier:**
- Fixed mission cancelling suddenly if the player got a phonecall
- Fixed edge case where if the player kills the courier without damaging the coke, very little money will be awarded since the timer used for earnings calculations is never set to 0
- Courier blip is only added if the mission was accepted
- Earnings and Weekday reminder are only displayed if the mission was accepted
- Increased maximum cash reward to $8000
- Use unused negative responde audio for phonecall choice (instead of reused one from 'Life's A Beach')
- Tidied up some code

**King In Exile:**
- Fixed softlock if player dies during the phonecall after the cutscene

**Farewell, My Love...:**
- Fixed Woozie ped model being used instead of Claude
- Swapped an opponent's car with Claude's car, to match the cutscene

**Are You Going to San Fierro?...:**
- Added facial talk anim to voicelines
- Don't disable all char speech

**Deconstruction:**
- Added check to not delete a mission car if the player is using it

**Air Raid:**
- Fixed "stealing" of player's heavy weapons

**Supply Lines:**
- Fixed rural cops and streaming issues

**Beefy Baron:**
- Fixed rural cops and streaming issues

**Mountain Cloud Boys:**
- Fixed occasional softlock when you reached the meeting area
- Fixed windscreen clipping in a cutscene
- Made Woozie and the Triads friendly to each other
- Made Triads friendly to the Grove after this mission
- Changed some models to be random

**Ran Fa Li:**
- Fixed the enemy Sabre driver doing the drive-by task instead of the passenger
- Restored unused 'Don't just stand there, get that car!' line for the guys after the car, most likely caused by an oversight
- Changed some models to be random

**Lure:**
- Now uses intended variant of Rancher

**The Da Nang Thang:**
- Added an extra member variant
- Fixed a cutscene softlock
- Added missing cutscene katana to the snakehead
- Da Nang Boys will be unfriendly to the Grove after this mission
  
**Outrider:**
- Now player teleports outside of the crack factory instead of just at the door after the ending cutscene (needed since the new freeroam gate would lock them inside)
- Changed some models to be random

**Ice Cold Killa:**
- Fixed typo in coords for CREATE_BIRDS command 

**T-Bone Mendez:**
- Disable drive-by when near a package to allow the animation to play and prevent accidentally blowing up the bike

**Pier 69:**
- Increased upper bound in a random number generator, bringing back an unintentionally unused random car plate
- Added an extra member variant
- Fix Rifa members popping in during the cutscene
- Made Cesar and player look at eachother in the opening cutscene
- Made it so Cesar's car no longer despawns after the initial sniper rifle section
- Commented debug code that disabled ped spawning when the player was in the pier
- Bring back screen shaking effectt when the player is near the teargas that was cut for debugging purposes
- Now Toreno's chopper uses the colors from 'Toreno's Last Flight'
- Reverted another minor change that was made for debug
- Made T-bone unheadshottable
- Made it so voicelines and subtitles don't cut out during the fade out after a cutscene skip
- Rifas will be unfriendly to the Grove after this mission
 
**Test Drive:**
- Restored Cesar voiceline about a motorbike on the road
- Restored peds that would enter a bus
- Increased upper bound in a random number generator, bringing back an unintentionally unused random car plate

**Customs Fast Track:**
- Fixed the ped model used for the guard not matching their voice

**Puncture Wounds:**
- Increased upper bound in a random number generator, bringing back an unintentionally unused random car plate

**Black Project:**
- Fixed player being silent, even if they're discovered
- Restored the inaccessible post-mission SPAS-12 pickup so it actually spawns during the mission
- Restored 'To hover in the jetpack...' message from consoles

**Green Goo:**
- Fixed phone ringing immediately after the mission

**Fender Ketchup:**
- Fixed right handbrake turns not counting 
- Restored audio for the ending cutscene

**Explosive Situation:**
- Restored detonation alarm from consoles

**You've Had Your Chips:**
- Moved parked car at beginning of the mission to a parking spot
- Fixed an issue where you could skip the creation of an enemy if you never destroyed exactly 3 machines

**Don Peyote:**
- Restored a few unused voicelines most likely caused by oversights

**Intensive Care:**
- Fixed mafia driver not driving

**The Meat Business:**
- Added 2 unused line variations for when the player gets locked in the freezer

**Dam and Blast:**
- Added 1 unused line variation for when the player gets locked on the roof of the dam

**Up, Up And Away!:**
- Fixed stationary minigun removing the player's heavy weaponry
- Fixed minigun not being removed if the player dies while using it

**Breaking The Bank At Caligula's:**
- Fixed this mission permanently altering PEDTYPE_CIVMALE relationship towards player
- Fixed the player's haircut being temporarily reset for no apparent reason
- Mafia will be unfriendly to the Grove and the Triads after this mission

**Freefall:**
- Fixed flawed delta-time scaling introduced in the PC port for plane physics, restores console parity
- Fixed controller specific cover controls help box version being shown even on KBM
- Fixed "stealing" of player's handgun

**Saint Mark's Bistro:**
- Added facial talk anim to voicelines
- Fixed the jet's arrow not being set as friendly on the way back
- Fixed the player's handgun being replaced by a Colt45
- Dialogue is not cut off if a cutscene is skipped
- Controls are not disabled during fade ins/out
- Made player look at the car after Maccer and the rest leaves
- The player crouches if the cutscene inside the bistro is skipped
- Added a fade out/in if the cutscene inside the bistro is skipped
- Added unused dialogue for the player after reaching the blip (the dialogue data was already set up)
- Added unused taunts for the player in the bistro:
  * These play every 12 seconds only if you're near an enemy, shooting speeds up the timer

**Madd Dogg:**
- Increased upper bound in a random number generator, bringing back an unused line for the truck owner

**Vertical Bird:**
- Increased upper limit in random number generator, bringing back an unused route for a forklift

**Home Coming:**
- Added facial talk anim to voicelines
- Fixed nonsensical messages if you were in an invalid vehicle when you picked up Sweet
- Fixed peds sitting in front of the drugged Grove member in a cutscene
- Added relationship settings: Sweet and the Ballas are now mutually hostile, and Sweet will also attack dealers
- Added unused taunt voicelines for Sweet
- Set 'signal after kill' to false for Sweet to make him less useless
- Clear the 'You lost Sweet' message when you reunite with him
- Don't display gang war help message if a gang war is already going on
- Don't display 'kill the dealers' message if they're already dead
- Added 3.5 second delay before the end cutscene starts
- Fixed the player dying if he was still in the Vincent when the mission ended
- Fixed awkward voice line timing in the ending cutscene
- Hide player's gang during the ending cutscene
- Made Sweet and CJ look at each other in the ending cutscene
- Fixed ending cutscene skip not clearing all the things it should

**Cut Throat Bussiness:**
- Set camera behind the player and fade in after the initial cutscene
- Added unused 'Let's go hit those life-or-death busters' line for Madd Dogg in the initial car ride
- Add small pause between 'Let's drop in on OG-Loc' dialogue and the car dialogue

**Beat Down on B-Dup:**
- Fixed 'That's it, I know it!' line when locating B-Dup's house not playing due to an off-by-one mistake
- Made Sweet less useless

**Grove 4 Life:**
- Fixed Sweet and player spawning outside CJ's house instead of Sweet's house

**Riot:**
- Fixed duplicated Sweet's car in Grove Street

**Los Desperados:**
- Made Aztecas friendly to the Grove after this mission
- Added an extra member variant

**End Of The Line:**
- Fixed swat member being spawned out of bounds due to a typo
- Changed Tenpenny's shotgun to a SPAS-12 to match the cutscene
- Scripted Uzi is only given if you don't already have a weapon in the same slot
- Disabled mod garages to prevent issues

**GFs:**
- Disabled sex censorship
- Made locked version of GFs' cars have the unlocked version's license plate
- Fixed Katie not liking stunts
- Fixed Katie not liking fast driving
- Fixed Katie not liking the zone she lives in
- Fixed Katie tai chi exit animation when meeting her
- Fixed GF's door visibly snapping back in the initial cutscene when you pick her up
- Fixed wrong variable usage for LIKES_PARKING_ROMANTIC check, restoring proper functionality
- Fixed a diner that was marked as a bar
- Now GFs that like fast driving will comment on it
- Only play the "take home happy" voicelines if the date was actually good, otherwise play the "take home angry" lines
- Added unused "OFFER_DANCE" lines for GFs, now these will play if the player is on a dancing date and they are inside a club
- Eat out dates now cost money depending on the location
- "Weight gained" notification (and all stat updates) will show up immediately after an "eat out" cutscene instead of waiting until the date finished
- Made the kiss and gift check a little more lenient
- Fixed kiss and gift help box showing up during two-timing (it's not possible during it)
- Fixed an obscure bug where Michelle would drive off without the player in her special drive date
- Fixed an obscure bug where the widescreen effect remained enabled after being arrested during the cutscene of leaving a girlfriend at home
- Fixed two-timing interrupting the cutscene of leaving a girlfriend at home
- Fixed Millie using a Feltzer instead of a Club in two-timing events
- Fixed two-timing only working if you always rolled the chance for it, and never got caught
- Fixed car bj increasing progress indefinitely
- Fixed progress only increasing from kissing if the GF liked kissing in public
- Fixed slightly lopsided two-timing chance
- Fixed jealous girlfriend not being considered dead if the player destroyed her car
- Fixed two-timing being triggered while exiting interiors, causing the cutscene to take place in the void
- Two-timing cars will now appear with their correct license plates
- Slightly changed timing of two-timing cutscenes to make them more natural
- Don't loop two-timing cutscene anims, and make them play all the way through when changing camera angle
- Fixed GF not running away in the "caught" two-timing cutscene, as was originally intended
- Fixed jealous GF not being properly marked as dead (previously you could still go on a date with her, in which she dumped you)
- Now when you kill a jealous GF, the ominous "Your girlfriend is dead." message will appear
- Fixed special GF phonecall help box (It's a call from X) only working for the dump phonecall and the 1st conversation variation
- Fixed date phonecalls reducing progress if the player couldn't answer
- Made dump phonecalls retry if the player couldn't answer
- Refactored GF phonecalls related code
- Improved coffee
  - Fixed to be independent of framerate
  - Fixed "changing position" animation
  - Fixed head speech context not playing if standing up
  - Fixed good performance speech context and the "CLIMAX_HIGH" context conflicting due to being played at almost the same time
  - Fixed the characters standing up for a frame at the start of the minigame
  - Fixed radar and hud not showing up after the minigame until after the fade is done
  - Fixed subitles showing after the minigame is over
  - Play bad performance speech context if the performance was bad (this originally only played in the special date with Millie)
  - Improved good ending cutscene, now it has a fade out, the camera angle changes and black bars are added
  - Now the starting position is randomized
  - Now the radar is hidden during coffee
  - Now the excitement bar is hidden during an ending

**Parachute:**
- Fixed physics to be independent of framerate
- Fixed landing animation
- Fixed a bug where the parachute "fails to open" if you have the "keep weapons after death" bonus and you die with a parachute in your inventory
- Fixed parachute being removed from the player's inventory if they died while faceplanting
- Fixed weird twitch after landing
- Fixed parachute going through the floor
- Fixed a bug that would make it not possible to switch weapons if you started a mission while landing with the parachute
- Removed forced death if you landed without opening your parachute
- Added death voiceline to the player if they die while skydiving
- Uncommented some code to allow the full "landing in water" anim for parachute to play

**Misc:**
- Fixed Ryder's car not spawning depending on mission order
- Fixed pimp submission undoing the relationship change from Ballas towards player set in 'Drive-By'
- Fixed pimp submission not loading peds correctly if you're not close to them
- Fixed taxi submission not showing the tutorial help correctly
- Fixed a free healthcare exploit in Bloodring
- Fixed flag ped and an spectator spawning below the ground on most races
- Fixed possible softlock if the player answered a loanshark phone call while 'Are You Going To San Fierro?' wasn't unlocked
- Fixed duplicated sphere marker after completing pilot school
- Fixed script not checking if player answered Rosenberg's phone call before enabling 'Vertical Bird'
- Fixed player not being set in their original coordinates correctly after Sweet's gym call
- Fixed 'Valet' triggering two mission passed tunes
- Fixed phone ringing immediately after 'Valet'
- Fixed exercise bike exit animation not playing
- Fixed 'longest time on threadmill/gymbike' stats listing the total cumulative time spent on those objects instead of the longest session
- Fixed 'furthest hoop' stat doing imperial unit conversion twice if imperial units are enabled
- Fixed boxers inside the LS gym standing still after fighting the instructor
- Fixed bench press power bar draining significantly faster than intended due to a PC port typo
- Fixed flawed delta-time scaling in gym equipment from the PC port, restoring intended resistance and drain rates
- Fixed gym glitch by using 'Days Passed' stat instead of calendar date
- Fixed basketball settings, such as disabled weapon cycle and enter car buttons, not being reset if you got into a mission while in the minigame
- Fixed basketball glitch
- Fixed Quadruple Insane Stunt
- Fixed crappy cone deletion code in bike school and driving school deleting random objects (Blackboard glitch)
- Fixed slot machine not enabling its ped attractor
- Fixed radar showing while the wager menu was active in the lowrider minigame
- Fixed a crash in the 2nd quarry mission
- Fixed the massive stunt bonus bug when you drop the bombs in the 5th quarry mission
- Fixed ability to destroy the cop bike in the last quarry mission
- Fixed missing Pizza Stack icon in Montgomery
- ®️ Fixed missing barber shop icon in El Quebrados
- Fixed duplicated Binco icon in Juniper Hill, SF
- Fixed 'The Big Spread Ranch' private dance not counting towards 'strip club budget' stat
- Fixed street food not counting towards 'food budget' stat
- Fixed scripted idle stance in pool not working if the player was fat or muscular
- Fixed inverted mouse shooting controls in pool
- Fixed pool physics and input handling to be independent of framerate
- Fixed dance and lowrider minigame hit flash fading to be independent of framerate
- Fixed upper bound on a random number generator in the dance minigame, bringing back an unintentionally unused partner model
- Fixed a memory leak related to crack dealers, which could manifest as their customer not despawning if killed
- Fixed typo in the license plate of Cesar's car
- Fixed lines for a restaurant shopkeeper reacting to the player vomiting being overriden by the "BOUGHT_ENOUGH" lines
- Fixed a bug in the code for restaurants that made the cleanup always run if the player bought more than 11 food items
- Fixed lines when you leave the chair for the tattoo artist only playing if the player was in the "back tattoo" state
- Fixed Tattoo script not waiting for the needle sound effect to end before moving on to the next state (this mimics an official fix for barbershops)
- Fixed barber animation jump if the player has a previewed haircut and they quit out of the shop
- Fixed badly positioned 'no medal' sprite in Driving School introduced in JP version development
- Fixed camera not resetting instantly after quitting Bike School
- Fixed Boat School to not despawn the player if they flip a boat in water
- Fixed Boat School award music not playing in the final lesson
- Fixed Grove member being invisible if you killed them while they were taking a picture of you
- Fixed missing camera sound effect when a Grove member takes a picture of you
- Fixed camera going missing when a Grove member is taking a picture of you and you get into a car
- Fixed 'The Green Sabre' not switching on traffic to Flint County bridges
- Fixed 'T-Bone Mendez' erroneously switching on the Easter Basin highway traffic before the barriers were removed
- Fixed Flint Intersection, Flint Range and Montgomery Intersection zones being assigned the desert popcycle instead of the countryside one
- Fixed SUN2, RIH5b and RIH6a zones missing properties due to a copy-paste oversight
- Fixed missing turf for Grove Street due to a copy-paste oversight
- Fixed missing turf for Da Nang Boys due to a copy-paste oversight
- Fixed infrared goggles not respawning after being picked up
- Fixed body armour inside Madd Dogg's mansion not respawning after being picked up
- Fixed a country rifle pickup that was inside the stadium in SF
- Fixed a knife pickup that was under the ground near an underpass in SF
- Fixed several freeroam pickups that were clipping into nearby geometry or floating too much
- Moved AK47 and Sawn-Off pickups in film studios closer to the ground
- Moved an armour pickup in Area 69 closer to the ground
- Moved bribe pickup inside a building in Doherty to an alley nearby based on comment and Bradygames guide position
- Disabled enter car button while a Grove member is taking a picture of you
- Now you can use the mouse to position the cue ball in pool
- Tweaked controller sensitivity when moving the cue stick in pool: top-down view has it increased for faster positioning and close view sits between PS2 and Xbox values for precision
- Removed extremely small mouse deadzone in pool
- Improved Forbidden Area switches
- Added population properties to a lot of previously missing zones
- Tweaked demographics of a few exising zones, now you can spot the hispanic drug dealer in East Los Santos and Las Colinas, and the biker drug dealer in SF
- Added italian mafia turf to Caligula's Palace and a little bit of The Strip next to it
- Added triad turf to the Four Dragons Casino after Woozie's phonecall about it
- Made upper East Los Santos Vagos turf to match the lore better
- Changed a Rifa territory in King's to be beside the rest of their turf (instead of completely separate)
- Added the SHOPPING_BUSY ped group to the two intended areas for it
- Switched on two forgotten Greenwood and BMX generators in Jefferson motel
- Made Ryder's car stop spawning after 'Pier 69'
- Disable spawning of Sweet's car after 'Reuniting the Families' and don't enable it until 'Home Coming' is completed
- Changed 'Customs Fast Track' reward vehicle to a Jester instead of a Savanna
- Changed Maverick in San Fierro police helipad to a police Maverick
- Moved Hunter and Leviathan spawn coords in the abandoned airstrip to allow both of them to spawn simultaneously
- Moved Seasparrow spawn coords in the helipad near the boat school so it doesn't overide the Maverick spawn
- Moved Import/Export Huntley spawn coords outside the driving school so it doesn't override the reward Hotknife
- ®️ Moved NRG-500 and FCR-900 spawn coords outside the bike school to allow both of them to spawn simultaneously
- Turn taxi lights off when the taxi submission ends
- Made Bike Shool and Boat School use blank 'no medal' sprite in languages other than english
- Made food carts use corresponding ped models
- Now you don't have to look away for the food cart vendor to spawn
- Tourists will drop their camera when killed
- Made triad members spawn as bouncers in Four Dragons casino
- Pool now increases previously unused 'Wins in Pool', 'Losses in Pool', and '8-Balls in Pool' stats
- Increased weekday check for Kick Start by one, now its avaliable on sundays, tuesdays and thursdays, instead of mondays and wednesdays (previously the first check was, if weekday = 0, which is impossible since the valid range for "weekday" is 1 thru 7)
- Made the National Guard depot gates from 'Robbing Uncle Sam' spawn in freeroam
- Made the motel props from 'Reuniting The Families' spawn in freeroam
- Made the storm drain grate from 'Just Business' spawn in freeroam
- Made the house windows from 'Burning Desire' spawn in freeroam
- Made The Truth's weed farm from 'Are You Going to San Fierro?' spawn in freeroam
- Made crack factory front gate spawn in freeroam
- Restored unique custom plates for import/export from PS2 REV 1
- ®️ Now you can quit the "Let's Get Ready to Bumble" arcade game mid-game
- ®️ Now you can quit the "Go Go Space Monkey" arcade game mid-game
- Now wearing a police uniform will let you roam police impounds, and police stations while armed
- Added facial talking anim to phonecalls
- Now you can get phonecalls while in interiors
- Made Vagos taking over VLA turf happen after Cesar's call about going to Angel Pine instead of an unrelated missable Catalina phone call
- Removed stats menu display while answering a phonecall
- Menus won't reset the highlighted row when selecting an item
- Now the first variation for the "getting a haircut" anim is randomly assigned, instead of always starting from the same one
- Enabled ambient valet from the start of the game, and restored it for LS and LV (though you can't work there)
- Restored black croupier for wheel of fortune, along with her voicelines
- Changed player's mood to 'wisecracking' after winning in gambling, lowrider, pool or coffee
- Reused player's casino winning voicelines for winning in pool
- Re-enabled player speech in burglary if they're caught
- Implemented unused lines as speech feedback in the lowrider minigame (like the dance minigame)
- Added unused 'no more bets' voicelines to blackjack, matching wheel of fortune and roulette
- Now the valet minigame uses the "VALET_CAR_PARK" lines (previously they were only used in '555 We Tip')
- Added unused "SHOP_CHAT" lines for barbers and the Ammu-Nation guy, now these will play randomly while browsing haircuts/weapons to buy
- Added unused "hit", "stick, "double" and "split" lines for the player while playing blackjack
- Added unused "GAMB_CONGRATS" lines for random peds nearby when the player wins in a gambling game
- Added unused "BOXING_CHEER" for boxers outside the ring when fighting the LS and LV gym instructor (based on almost finished OG code)
- Added the 'checkpoint complete' audio cue to the 1st and 2nd quarry missions
- Each Trucking and Quarry mission now plays the mission complete tune (previously only the last one did)
- Each Trucking and Quarry mission now counts towards total progress % (previously only the last one did)
- Each mountain bike race now counts towards total progress % (previously only the last one did)
- Burglary now counts towards total progress %
- Triathlons now count towards total progress %
- Now if you complete both triathlons, you'll be awarded maximum stamina, previously this only worked if the player completed the Fisher's Lagoon triathlon first
</details>

## Save files compatibility

At this point it's incompatible with old save files made with original script. In future it's possible to come up with a save file converter once a stable release will be decided upon.

## Mod compatibility

This mod adds some global variables at the end of the list, so you may need to be careful with CLEO scripts
that add new global variables.

If using SilentPatch, it's recommended to set `EnableScriptFixes` to `-1` in its .ini file, although not strictly necessary because SP is designed to bail out any script fixes if the code doesn't match. Doing so also stops the save pickup inside Madd Dogg's mansion from being relocated since a different method is used to fix the "Basketball Glitch".

## How to compile

You need to get sc.exe from 3master and then patch the 3master plague out of it. Also you need some extra files for sc.exe to work properly.
To patch sc.exe, put it in `patch` directory and launch **xdelta3.bat**. Then take sc.exe back to `data` directory and take these files from `patch` directory too: `AudioEvents_PS2.txt`, `AudioEvents_PC.txt`, `AudioEvents_XBOX.txt`, `HID_Base.h`, `TouchInterface_SA.h`.

Notes and pro tips:
- Changing target platform via command line is possible only for PC. To pick different platform you must launch sc.exe, pick it in Target, and then close it. The target platform will be saved in a registry key. Then you can compile sc with command line, the platform you chose will be saved
- I don't know what Xbox 360 target does. Since it's a plague leftover I just ignore it and so should you.
- Compiled OG files always had debug lines converted to UPPERCASE, however plagued sc.exe doesn't do that and leaves case as is. I decided not to bother patching that for now, since it's a benign side effect.

## Thanks
 
**Sergeanur** for curing the original scripts.  
**Contributors** to Sanny Builder Library.  
**Silent** for help in implementing his script fixes.  
**bamspeedy1298** for their stats guide on GameFAQS.  
**Kaizo M** for their Speech Context and Mission Audio Debugger.  
**OrionSR**, **TheoTTG**, **Deezire**, **Silent**, **Domiiniik**, **ArmanCan**, **StreetFonso**, **Nick007J**, **MuraSoraZone**, **Vadim M** and **Kaizo M** for documenting script bugs and oddities.  

