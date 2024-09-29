Starground contains many types of special tags for items and buildings, and these can change how they behave in-game

## Items
General
* StackSize (int) | Changes the maximum stack size for inventories. 
* Artifact (bool) | A tag to denote whether an item is an artifact or not. Will change the appearance of slots.
* Description (String) | A tag to add a description to an item that is displayed when hovered over.
* Fuel (float) | A tag to mark an item as being a fuel source, and holding a float value of how many seconds it lasts for.
* Heart (bool) | Whether an item is a heart (only used in extremely special cases).
* Heal (float) | How much an item will heal the player when consumed.
* Effect (Dictionary) | Contains a dictionary with an effect ID and length (seconds) for when it is consumed.
(e.x. {"ID": "starground:poison", "Length": 10.0} 
* Farmable (bool) | Makes an item display that it's farmable when hovered over.
***

Weapons
* Damage (float)
* Cooldown (float)
* Knockback (Vector2)
* Reach (float)
* SelfDamage (bool) | Whether or not an item being held in a player's hand deals damage to themselves.
* DamageType (Enum) | What kind of damage a weapon deals. Can be accessed as Global.DAMAGE.SHARP. 

***

## Buildings

## Research