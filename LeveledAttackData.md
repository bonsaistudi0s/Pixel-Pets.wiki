Pets start at level 1 and can progress to level 5. </br>
A different attack can be assigned to each level, like this:
```json
"attack": {
    "1": PixelPetAttackData{},
    "2": PixelPetAttackData{},
    "3": PixelPetAttackData{},
    "4": PixelPetAttackData{},
    "5": PixelPetAttackData{}
}
```
But this is wasteful, since typically only a few things will change per level. </br>
Instead, this system allows you to define only the parts that will change. </br>
For example, if we have an attack that only changes by dealing more damage each level, we could define it like this:
```json
"attack": {
    "1": PixelPetAttackData{},
    "2": {
      "damage": 5.0,
    }, 
    "3": {
      "damage": 6.0,
    },
    "4": {
      "damage": 7.0,
    },
    "5": {
      "damage": 8.0,
    }
}
```
All the other data about the attack stays the same as it was defined in level 1, and the damage gets updated each level. </br>
**Note:** changing elements of the status effects list will require re-defining the list for each change.

<details>
  <summary> PixelPetAttackData format: </summary>

### `damage`
- **Required:** No
- **Type:** `float`
- **Default:** `4.0`
- **Description:** How much damage to apply on hit

---

### `knockback`
- **Required:** No
- **Type:** `float`
- **Default:** `0.0`
- **Description:** How much knockback to apply on hit

---

### `range`
- **Required:** No
- **Type:** `float`
- **Default:** `10.0`
- **Description:** How far away the pet can do a ranged attack. Has no effect on melee attacks

---

### `cooldown`
- **Required:** No
- **Type:** `int`
- **Default:** `20.0`
- **Description:** Delay between attacks in ticks

---

### `projectile`
- **Required:** Include if ranged, else do not
- **Type:** `ResourceLocation` / `Identifier`
- **Default:** None, will error if blank
- **Description:** The entity type of the projectile. Also used to set the attack to ranged
  - Any projectile will work, but only PixelPet projectiles can use special effects like Grow or Ricochet

---

### `description_override`
- **Required:** No
- **Type:** `String`
- **Default:** Ignored
- **Description:** Pixel Pets will try to generate a full description of your pet, including per-level information.
If you prefer to write the description yourself, you can use this to override the generated description for this level.
  - The data here should be a key in the lang file to accommodate translation
  - https://minecraft.wiki/w/Formatting_codes

---

### `status_effects`
- **Required:** No
- **Type:** List of `StatusEffectApplication`
- **Default:** Empty list
- **Description:** StatusEffects to try to apply on hit

    <details>
        <summary> StatusEffectApplication format: </summary>
    
    ### `effect`
    - **Required:** Yes
    - **Type:** `ResourceLocation` / `Identifier`
    - **Default:** None
    - **Description:** Status effect type

    ---

    ### `amplifier`
    - **Required:** No
    - **Type:** `int`
    - **Default:** `0`
    - **Description:** Effect level to apply

    ---   

    ### `duration`
    - **Required:** No
    - **Type:** `int`
    - **Default:** `40`
    - **Description:** Effect duration in ticks

    ---   

    ### `chance`
    - **Required:** No
    - **Type:** `float`
    - **Default:** `1.0`
    - **Description:** Chance to apply on hit (0 to 1)
 
    </details>

</details>

<details>
    <summary> Detailed Example: </summary>

This attack starts as a 0 damage melee at level 1, with a 50% chance to inflict poison-2 for 5 seconds. </br>
At level 3, it becomes an arced ranged attack for 1 damage, and inflicts glowing on hit. </br>
At level 5, it shoots vanilla snowballs every 4 ticks, and at higher range.
```json
"attack": {
    "1": {
        "damage": 0,
        "status_effects": [
            {
                "effect": "minecraft:poison",
                "amplifier": 2,
                "duration": 100,
                "chance": 0.5
            }
        ]
    },
    "3": {
        "damage": 1,
        "projectile": "pixelpets:lobbed_pet_projectile",
        "status_effects": [
            {
                "effect": "minecraft:glowing"
            }
        ]
    },
    "5": {
        "cooldown": 5,
        "range": 15,
        "projectile": "minecraft:snowball"
    }
}
```

</details>