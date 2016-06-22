Notes: Centralizing Traits

* Traits have requirements.
* The Requirements classes look very useful and deserve a place at the code root of nightgamesmod.
* Deserializing requirements (e.g., reading them from an NPC .json file) is currently done by the JSONSourceNPCDataLoader class, and specifies load procedures for every requirement class (and misses some).
* An alternate solution would be to have each requirement class specify its own load procedure, but they aren't really classes that have anything to do with I/O and I'd rather not change that.
* There's probably a way to algorithmically do loading.

Loading Requirements
* There seem to be two types of requirements: Regular requirements, which interact with game systems, and metarequirements, which interact with other requirements.
* Example regular requirements: AnalRequirement, TraitRequirement, LevelRequirement.
* Example metarequirements: AndRequirement, OrRequirement, NotRequirement, ReverseRequirement.
* Metarequirements are constructed with either one Requirement or a list of Requirements.
* Regular requirements are constructed with zero or more non-Requirement parameters.
* Regular requirements should be able to be constructed with one or more Strings or Floats, which would allow easier conversion from loaded JSON objects.

Trait Effects
* Traits have effects
* Effects include: 
  * granting body parts
  * increasing or decreasing pleasure or stamina damage dealt
  * increasing or decreasing pleasure or stamina damage taken
  * unlocking or restricting skills
  * making semen drain the opponent's willpower
  * making moves cause status effects
  * increasing resistance to status effects

Gaining Traits
* Some traits are gained on levelup
* Some traits come along with a purchase from the body shop
* Some traits are learned from other characters
* Some traits are gained from clothing (strapped)
* Some traits are chosen at game creation

Losing traits
* Some traits are lost when clothing is removed (strapped)
* Some traits can be removed with another purchase from the body shop
* Can traits be lost if levels are lost? Can levels be lost? (character.dong())