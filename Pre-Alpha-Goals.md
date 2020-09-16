This document outlines the precise list of goals for the Pre-Alpha version of gridpunx. All work during this Alpha phase will focus on creating a solid foundation to work from through future phases and releases.

## Public Features
Basic typeclasses for essential builder/player resources (physical realm only):
- [X] Choose License for repository
- [X] Simple object typeclasses
  - [X] `RealObject` typeclass
  - [X] `RealItem` typeclass
  - [X] `RealEnvironment` typeclass
  - [X] `RealThing` typeclass
- [X] Customize the `Character` typeclass
- [ ] Basic NPC typeclasses
  - [ ] `RealNpc` generic typeclass for NPC objects.
  - [ ] `RealDialogueNPC` - Stationary talking NPC.
  - [ ] `RealMobileNPC` - Friendly, talking, and mobile NPC.
  - [ ] NPC dialogue system -- a system to easily create dialogue for interacting with non-hostile NPCs.
- [X] room typeclasses
  - [X] `RealRoom` typeclass
  - [X] `RealOutside` typeclass
  - [X] `RealInside` typeclass
- [ ] Add some slightly more advanced typeclasses for the physical realm
  - [ ] transportation method(s) -- method(s) of moving between buildings.
  - [ ] terminal object -- object which allows for a grid connection.
- [ ] Basic typeclasses to use in the digital realm
  - [ ] `GridObject` typeclass -- Basetype object type for everything in the digital realm
  - [ ] `GridRoom` typeclass -- Basetype object type for all rooms in the digital realm
  - [ ] `Talisman` object typeclass and command -- a special type of `GridObject` that allows a player to interact with the digital realm.
- [ ] Character creation system
- [ ] Customized emote system
- [ ] System of interaction that allows players to move a representation of themselves around in the digital realm while they're actual character remains in the physical realm.

## Official Server 
- [ ] Build starting environment for new players.
- [ ] Create some builder tools (eg. builder menu, scripts, prototypes, and spawners) for common story objects.


## Creative Writing
- [ ] Flesh out full background of setting in private.
- [ ] Compose story elements in private.