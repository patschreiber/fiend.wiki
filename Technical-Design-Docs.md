# Fiend Technical Design Document

## Overview

Fiend will run on a custom engine, built in `TypeScript`. 

## Feature Roadmap
### _**Phase:** "New Moon"_

_Initial proof-of-concept game engine items._
1. InputHandler 1.0
2. GameObjects 1.0
3. Player Object 1.0
4. NPC GameObject 1.0
5. GameEntity Background Items Test (GameEntity 1.0)

### _**Phase:** "Locomotive"_

_The game engine features._
* Event Dispatcher
* Camera
* Offscreen Object Culling

### _**Phase:** "Event Festival"_

_World events and systems that run in the game._
1. Event Dispatcher 2.0
2. Day/Night cycle 1.0
3. Moon cycle and lunar events 1.0

### _**Phase:** "Social Media"_
1. NPC Social Graph 1.0
2. NPC Behavior system 1.0

### _**Phase:** "Patience Test"_
1. Tooling?
2. Add Unit Test Framework
3. Add Test Coverage
4. TSLint

### _**Phase:** "Saving"_
1. Save/load player data

### _**Phase:** "Worldbuilding"_
1. Initial low-res test world assets
2. Initial low-res test GameActor assets
3. Scene loader/unloader
4. Sprite Animation Test

### _**Phase:**_ "Satchel"
1. Items
2. PC Inventory System
3. NPC Inventory System 

### _**Phase:** "Valence"_
1. Quest System

### _**Phase:** "Gettysburg"_
1. Battle System

### _**Phase:** "Fiend Animation Studios"_
1. Real Sprites
2. Real Tilemaps
3. Character Designs/models


### _**Phase XX: Iceboxed Features**_
1. Cloud save/load
2. Level editor
3. Mod support

## Engine Components

### GameObjects
Game Objects (class: `GameObject`) are the physical entities that appear in game. Every other entity will inherit from GameObject. As such, it has a few universal members and methods. 
#### Hierarchy: 
```typescript
GameObject
  GameActor
    GameBeast
    GameNPC
  GameEntity
    GameUnresponsiveEntity
    GameResponsiveEntity
```


### GameActor
Game Actors will be able to interact with the environment without intervention from the player.
#### GameActor prospective definition.
```typescript
GameActor extends GameObject
  // Members
  position: Coordinate // A custom type that accepts [x,y] 
  state: GameActorStates, // The states that the Actor is currently in. 
  behaviors: GameActorBehavior // A behavior tree or finite state machine
  attributes: GameActorAttributes // A collection of attributes that make up a GameActor's "personality."
  
  // Methods
  public update(): void
```

***

##### Prospective ActorStates
> I'm kicking around the idea of having the Actor be able to participate in multiple Superstates/

###### Prospective ActorStates superstates

* `Docile`: The Actor can be approached safely.
* `Agitated`: The Actor will have some of their behaviors "locked."
* `Aggressive`: The Actor will take `Aggressive` actions towards other actors in it's vicinity.

###### Substates available when Docile

* `Confused`: The Actor is unaware of it's surroundings.
* `Distracted`: The Actor is actively ignoring other Actors/events in it's proximity. 
* `Focused`: The Actor's attention is focused on another GameObject in it's proximity.

###### Substates available when Aggressive

* `Enraged`: The Actor will focus on attacking another Actor and will not stop until subdued.
* `Confused`: The Actor will periodically switch targets to another Actor in it's proximity. 
* `Focused`: The Actor's attention is focused on another Actor in it's proximity.

***

##### Prospective GameActorAttributes

* `Vocal`: Actor will respond when spoken to.
* `Mute`: Actor cannot talk, but can be spoken to.
* `Receptive`: Actor can be interacted with by the player.
* `Unresponsive`: Actor cannot be interacted with. Actor cannot speak or be spoken to. 
* `Mobile`: Actor can move (modify their position member).
* `Immobile`: Actor cannot move (cannot modify their position member). 

###### Prospective advanced GameActorAttributes

* `Feral`: Actor has [`mute`, `unresponsive`].
* `Rabid`: Actor has `Feral` attributes, has states [`Aggressive`, `Confused`], and cannot change state from `Aggressive` or `Confused`.
* `Moonkissed`: Actor is in the [`Agitated`, `Confused`] states, cannot change state unless the moon state changes from `full`, and has [`Vocal`, `Unresponsive`, `Mobile`] attributes.

#### GameEntity
Game Entities will be inert GameObjects that may or may not be interacted with by the player. Some examples of Game Entities that are unresponsive include `CobblestonePathTile`, `PineTree`, etc. Examples of Game Entities that can be interacted with include `TriggerableTile`, which will call a custom event when the tile is triggered, and `Fireplace`, that will toggle the Fireplace `on` or `off` when the player interacts with it.
