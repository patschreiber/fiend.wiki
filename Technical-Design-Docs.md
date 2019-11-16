# Fiend Technical Design Document

## Overview

Fiend will run on a custom engine, built in `TypeScript`. 

## Engine Features
|Feature|Purpose|
|-------|-------|
|Scenes|**TODO**|
|Hierarchy Window|Every GameObject that appears in the scene|
|GameObjects|**TODO**|
|Events|**TODO**|
|Triggers|Triggers listen for a message/event and executes code when it hears one|
|Tooling|**TODO**|
|JSON (external file) support|Can import supported GameObjects easily from an external file|
|Asset Manager|Loads in external assets such as textures/sounds| 
|Mod Support*|Allow others to extend the game easier than literally writing code for it|
|Character Controller|Make it feel good to move around.|

\* Maybe

### Scenes
#### Hierarchy Window

### Tooling
#### Debug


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
### Character Control
Implement velocity, damping, etc. to make movement feel natural, but crisp. 

***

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

#### Components
Components will be added onto game objects. 
Game Objects WILL NOT house properties, as this will make the state of the `GameObject` execution-dependent.

Example:
```
// Example GameObject
class GameObject {
  health: number;
  position: Vector2

  constructor() {
    this.health = 100;
    this.position = [123,10];
  }
}
```
Now let's say that the following code gets executed by the `main loop`.
```
MovementComponent.move();
LifeforceComponent.applyDamage(100);
```
In this example, let's say the Player was the game object and they stood on a fire pit. They should take 100 damage and die. The movement component fires first which would move the player to a safe location. The LifeforceComponent would not apply damage since the Player was safe. 

We want to avoid this kind of ordering problem so each component will manage it's own state. 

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
