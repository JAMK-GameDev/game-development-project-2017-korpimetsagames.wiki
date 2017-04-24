# Isolation Game Design Document
(Code name: **Krampus**)
## Overview

You find yourself on a secluded island… somewhere. A boat could get you back to civilization, but it would need oars or a motor to serve that function.
Luckily, the island holds a few cabins that could be searched for something of use.
Not so luckily, you seem to be all alone.

Or so you will soon wish...

## Theme / Setting / Genre

Isolation is a first person survival horror game set on a small Finnish island during a dark autumn night.

## Core Gameplay Aspects

### Core Loop

![core loop sketch](http://orig01.deviantart.net/178c/f/2017/114/9/9/in_a_nutshell_by_nettimato-db6ycks.png)

### Exploration

The player can search his surroundings on the island, such as cabins and sheds, to find items that could help him survive, and ultimately to escape by a boat.

### Stealth

While on the island, the player is hunted by an enemy, Krampus (also referred to as the boogeyman). Unless the player finds a suitable weapon, he can not fight Krampus, so instead the player must flee and hide from the boogeyman by using the environment, such as trees and buildings.

## Targeted platforms

Isolation is targeted for Windows PCs.

## Project Description

Isolation is a game prototype meant to be developed during TTOW0221 Game Development Project course.

## Core Gameplay Mechanics

### The Environment

The environment is an island with Finland-esque nature. There are a number of cabins around the island, holding various items the player can pick up.

The island is slightly hilly, with most of the landscape dominated by pine trees that help limit the sight of both the player and the boogeyman.

The game is set during either night or dusk. 

### The Boogeyman
During gameplay, the player is hunted by an adversary, Krampus. The player can not at first fight the boogeyman, so he must avoid the creature while pursuing the game’s objectives.

The boogeyman searches for the player, and upon detecting him, will attempt to close the distance and then attack, resulting a game over if successful.

The boogeyman normally travels somewhat slower than the player, but can become enraged, which raises its speed above that of the player’s.

The boogeyman can only be damaged with a difficult-to-find shotgun.

The boogeyman’s methods for finding the player are its senses of smell, hearing and sight.

#### Smell

Smell is used to give the boogeyman the general location to search the player in. It works by taking a random point in a circle around the player as the boogeyman’s destination. If the boogeyman does not find the player by the time it reaches the destination, random destinations will be chosen and checked near the location. After this the boogeyman will gain a new scent trail.

If the boogeyman spots the player but loses track of him, it will first go to the last known location, then resume searching for him by smell.

#### Sight

The boogeyman has a cone of vision. If the player enters it and there is nothing to block the line of sight between him and the boogeyman, it will start chasing him until it either reaches the player or loses track of him, returning it to search mode.

#### Sound

If the player or certain parts of the environment make enough noise for the boogeyman to hear, it will head to the origin point of the noise, then search its vicinity as if it were the player and the boogeyman was using its sense of smell.

### The Player

The player has fear levels. The fear intensifies while the player looks at the boogeyman, and slowly decreases otherwise. Should the fear level raise high enough, the boogeyman will become enraged. Fear also increases the level of noise the player makes and can paralyze him if bad enough.

The player’s two principal means of avoiding the boogeyman are running and hiding.

#### Running

The player’s ability to run is limited by two attributes, stamina and endurance. 

Stamina is a short-term attribute that governs for how long period of time the player can run, such as twenty seconds. Stamina is replenished while staying still or moving slowly. 

Endurance is a long-term attribute that governs the running speed of the player, and it decreases both over time and as the player exerts himself by running. The player can initially outrun the boogeyman, but as his endurance decreases, it will become more and more difficult to do so, requiring the player to carefully judge the best times to run. Endurance can only be replenished with a rare consumable item.

#### Hiding

The player can avoid the boogeyman’s attention by keeping out of its sight and refraining from making noise. The environment offers means to do this primarily with trees and rocks in the area, along with the buildings. However, there are also dangers that work against the player, such as fallen branches that the player might step on, generating noise for the boogeyman to hear.

Crouching reduces noise the player makes while sprinting increases it. Standing completely still reduces the odds of being spotted.

### Items

The player can acquire a number of items that will be helpful or required to escape from the island.

#### Alcohol

Reduces fear level and increases endurance.

#### Key

The key can be used to open doors.

#### Flashlight

The flashlight can be used to aid in navigating the dark environment.

#### Fuel can

The fuel can is necessary for refueling the motorized boat, and therefore for escaping the island and winning the game.

#### Boat motor

The motor must be found and brought to the boat, as it lacks one at the start of the game. Carrying the motor slows the player down.

#### Crowbar

The crowbar can be used to open doors.

#### Shotgun

The shotgun is hidden on the island, and if found, can be used to defeat the boogeyman.

## Gameplay

### Game Objective

The player must escape the island by boat. To do so, he must search the isle’s buildings and environment for a motor to be installed on the boat, and for the fuel for the motor itself. At the same time, the player must also avoid or fight off the boogeyman.

### A Gameplay Scenario

The player starts on the beach, near a cabin and a pier with a single boat by it. He approaches the boat and examines it, finding no oars or motor. He would need to search the island for them. 

Next, he goes through the cabin, finding a flashlight. At this point, an ominous, growling sound startles him. After heading outside, he sees a lumbering form, Krampus, in the treeline, moving towards the player. The player flees, following a road that leads further into the island, with the help of the flashlight.

Eventually he finds another cabin by a beach. Searching inside, he finds a crowbar. Noting a boat shed by the water, he investigates it and finds a motor he could use for the boat back at where he started.

The player takes the motor and heads back towards the first cabin. The motor is heavy, however, and the boogeyman almost catches up with him. He leaves the motor behind and flees towards the center of the island.

After losing the chasing boogeyman, the player looks around and notices light from a third cabin on a high hill, then chooses it as his next destination.

Once there, a search of the cabin rewards him with a key. There is a shed outside, but its door is jammed. Luckily, the crowbar the player found earlier lets him get through the door and into the shed, where he finds a can of fuel and promptly takes it.

Now having the fuel for the motor, the player heads back to search for the dropped motor while simultaneously having to keep an eye on the boogeyman to ensure he does not get too close it. This is starting to get on the player’s nerves.

He eventually finds what he was looking for, but as watches the boogeyman for an opportune time to get the motor, Krampus senses his fear and starts rushing towards the player.

The player narrowly manages to escape, but carrying the motor would be much more difficult now, so he decides to head back to the hill. With help of the high vantage point, he spots a fourth cabin, one that he has not yet visited, on the far side of the isle.

He eventually finds his way there and comes across a locked door. Having earlier found a key, he tries it in the lock and manages to get inside the cabin. There, he finds a shotgun, just as the now-familiar growls of the boogeyman can be heard again.

Using the shotgun, he confronts Krampus and barely defeats it, the boogeyman falling onto ground, silent and still.

Afterwards, the player returns to the motor, finally succeeding in moving it to the boat. After installing the motor and fueling it, the player escapes the island.

## Assets Needed

### Premade Assets

* Ultimate Fantasy Creator Lite: Boat, sheds, piers, other props
* Green Forest: Pine-type trees, ground
* NatureStarterKit2: Grass
* Time Of Day System Free: Skybox, time of day, natural lighting	
* Standard Assets: Water

### 2D

* UI: Minimalistic, inventory, menu, crosshair

### 3D

* The boogeyman (Krampus)
* Cabins with rural aesthetics
* Fallen branch
* Fuel can
* Motor for the boat
* Crowbar
* Shotgun
* Flashlight
* Terrain

### Sound

* Player character
* Boat motor
* Crowbar
* Shotgun
* Krampus
* Water
* Ambient

### Code

* Player controls
* Krampus pathfinding
* Krampus detection
* Item interaction
* Boat quest

### Animation

* Krampus
* Crowbar
* Shotgun
* Doors

## Concept art and other media