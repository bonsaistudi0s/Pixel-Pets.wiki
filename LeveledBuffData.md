Pets start at level 1 and can progress to level 5. </br>
Each level accepts a list of possible buffs:
<details>
    <summary> Wasteful Example </summary>

```json
"buff": {
    "1": {
      "buffs": [
        BuffData{},
        BuffData{},
        ...
      ]
    },
    "2": {
      "buffs": [
        BuffData{},
        BuffData{},
        ...
      ]
    },
    "3": {
      "buffs": [
        BuffData{},
        BuffData{},
        ...
      ]
    },
    "4": {
      "buffs": [
        BuffData{},
        BuffData{},
        ...
      ]
    },
    "5": {
      "buffs": [
        BuffData{},
        BuffData{},
        ...
      ]
    }
}
```

</details>

But this is wasteful, since typically only a few things will change per level, or even per buff. </br>
Like `attack`, this system allows you to define only the parts that will change each level, but it's a bit more complicated because a pet can have multiple different buffing abilities. </br>
Each buff has an `id`, and the system will merge/update the data based on matching these ids. </br>
For example, if we have a buff that only changes by decreasing cooldown each level, we could define it like this:

<details>
    <summary> Cooldown Example </summary>

```json
"buff": {
    "1":  {
      "buffs": [
      {
        "id":"ExampleBuff",
        "cooldown": 1000
        ... rest of the data
      },
      {
        "id":"OtherBuff",
        "cooldown": 1000
        ... rest of the data
      }
    ]
    },
    "2": {
      "buffs": [
      {
        "id":"ExampleBuff",
        "cooldown": 800
      }
    ]
    }, 
    "3": {
      "buffs": [
      {
        "id":"ExampleBuff",
        "cooldown": 600
      }
      ]
    },
    "4": {
      "buffs": [
      {
        "id":"ExampleBuff",
        "cooldown": 400
      }
     ]
    },
    "5": {
      "buffs": [
      {
        "id":"ExampleBuff",
        "cooldown": 200
      }
     ]
    }
}
```
</details>

All the other data about `ExampleBuff` stays the same as it was defined in level 1, but the cooldown gets updated each level. </br>
`OtherBuff` is left completely the same as it was first defined, since the changes only specify `ExampleBuff` </br>
Unfortunately, much like with `attack`, changes to the list of status effects/attribute modifiers will require redefining the whole list. </br>
For example:
<details>
  <summary> StatusEffect Example: </summary>

```json
"buff": {
    "1": {
      "buffs": [
      {
        "id":"ExampleBuff",
        "status_effects": [
          {
            "effect": "minecraft:regeneration",
            "duration": 100,
          }
        ]
      }
     ]
    },
    "2": {
      "buffs": [
      {
        "id":"ExampleBuff",
        "status_effects": [
          {
            "effect": "minecraft:regeneration",
            "duration": 200,
          }
        ]
      }
     ]
    },
    "3":{
      "buffs": [
      {
        "id":"ExampleBuff",
        "status_effects": [
          {
            "effect": "minecraft:regeneration",
            "duration": 300,
          }
        ]
      }
     ]
    },
    "4":{
      "buffs": [
      {
        "id":"ExampleBuff",
        "status_effects": [
          {
            "effect": "minecraft:regeneration",
            "duration": 400,
          }
        ]
      }
     ]
    },
    "5":{
      "buffs": [
      {
        "id":"ExampleBuff",
        "status_effects": [
          {
            "effect": "minecraft:regeneration",
            "duration": 500,
          }
        ]
      }
     ]
    }
}
```

</details>

## BuffData Format

### `id`
- **Required:** Yes
- **Type:** `String`
- **Default:** None
- **Description:** The unique name of this buff.
  - This ID is displayed in game when generating pet descriptions
  - You can use a translation key here if you want it to be translatable or contain unique formatting
  - https://minecraft.wiki/w/Formatting_codes

---

### `cooldown`
- **Required:** No
- **Type:** `int`
- **Default:** `200`
- **Description:** Tick delay between application attempts of this buff. First application is always immediate

---

### `targets`
- **Required:** No
- **Type:** [[BuffTarget]]
- **Default:** Only target the casting pet
- **Description:** Who the buff should try to apply to.

---

### `conditions`
- **Required:** No
- **Type:** List of [[TargetCondition]]
- **Default:** No conditionals
- **Description:** List of conditions the buff target must meet before the buff can be applied.

---

### `status_effects`
- **Required:** No
- **Type:** List of [[StatusEffectApplication]]
- **Default:** Empty list
- **Description:** StatusEffects to try to apply.

---

### `attribute_modifiers`
- **Required:** No
- **Type:** List of [[AttributeModifierApplication]]
- **Default:** Empty list
- **Description:** AttributeModifiers to try to apply.

---

### `particles`
- **Required:** No
- **Type:** [[ParticleData]]
- **Default:** None
- **Description:** Particles to spawn on the target when the buff is applied.
    - Leave blank if you don't want any particles
    - Note that the particles will only play if the target isn't affected by the buff already. This is to stop particle spam.

---

## Description Override

PixelPets will try to automatically generate a description of your buffs per level, to show to the player in game.  
If you would rather use your own descriptions, you can include a translation tag along side the list of buffs for the given level.

### `description_override`
- **Required:** No
- **Type:** `String`
- **Default:** Ignored
- **Description:** Translation key for a custom level description of the buff data
  - The data here should be a key in the lang file to accommodate translation
  - https://minecraft.wiki/w/Formatting_codes

<details>
    <summary> Description Override Example </summary>

```json
"buff": {
    "1":  {
      "buffs": [
      {
        "id":"ExampleBuff",
        "cooldown": 1000
        ... rest of the data
      },
      {
        "id":"OtherBuff",
        "cooldown": 1000
        ... rest of the data
      }
     ],
     "description_override":"pixelpets.example_pet.buffs.1"
    }
}
```
</details>