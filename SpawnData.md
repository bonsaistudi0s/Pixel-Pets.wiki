### `dimensions`
- **Required:** No
- **Type:** `ResourceLocation` / `Identifier` | `Tag` | `List of either`
- **Default:** Every dimension
- **Description:** Defines dimensions the pet can spawn it.
  - Can generally be ignored since biomes are usually dimension exclusive

---

### `biomes`
- **Required:** No
- **Type:** `ResourceLocation` / `Identifier` | `Tag` | `List of either`
- **Default:** Every biome
- **Description:** Defines biomes the pet can spawn in.

---

### `structures`
- **Required:** No
- **Type:** `ResourceLocation` / `Identifier` | `Tag` | `List of either`
- **Default:** Every structure
- **Description:** Defines structures the pet can spawn in.
  - Should be ignored unless you only want the pet to spawn in specific structures

---

### `weather`
- **Required:** No
- **Type:** [[WeatherSpawnCheck]]
- **Default:** Every weather
- **Description:** Defines weather conditions the pet can spawn in.

---

### `time`
- **Required:** No
- **Type:** [[GenericIntRange]]
- **Default:** Every time
- **Description:** Defines an interval of time the pet can spawn in.
  - Values are in [Minecraft's 24000tick day cycle](https://minecraft.wiki/w/Daylight_cycle#24-hour_Minecraft_day)

<details>
   <summary> Examples: </summary>
    
### 8:00AM to 4:00PM:
```json
"time": {
   "min": 2000
   "max": 10000
}
```

### 0:00AM to 7:00AM:
```json
"time": {
  "min": 1000
  "max": 18000
  "invert": true
} 
```   
</details>

---

### `moon_phase`
- **Required:** No
- **Type:** [[GenericIntRange]]
- **Default:** Every moon phase
- **Description:** Defines an interval of moon-phases the pet can spawn in.
    - Values are in [Minecraft's 8 moon phases](https://minecraft.wiki/w/Moon#Phases)
    - 0-indexed, so start counting from 0 instead of 1

<details>
   <summary> Examples: </summary>

### Waning Crescent to Waxing Crescent:
```json
"time": {
   "min": 3
   "max": 5
}
```

### Waxing Gibbous to Waning Gibbous:
```json
"time": {
   "min": 1
   "max": 7
   "invert": true
}
```
</details>

---

### `light_level`
- **Required:** No
- **Type:** [[GenericIntRange]]
- **Default:** Every light-level
- **Description:** Defines an interval of light-levels the pet can spawn in.
    - Values are 0-15

---

### `height`
- **Required:** No
- **Type:** [[GenericIntRange]]
- **Default:** Every height
- **Description:** Defines an interval of height the pet can spawn in.
    - Make sure the interval makes sense for the dimension/biomes/structures you're expecting
    - ie you wouldn't get any spawns if the height was in the sky and the biome was DeepDark

---

### `prerequisite_pets`
- **Required:** No
- **Type:** [[PetDependencyData]]
- **Default:** No need to catch any pets before this one
- **Description:** Defines pets that have to be caught before this one.