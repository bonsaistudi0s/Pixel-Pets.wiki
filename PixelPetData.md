PixelPets is data driven, meaning new pets can very easily be added just be providing the model/texture/animation you want and creating a JSON describing the pet. Pets can be quite complex, so this section will focus on the format of how to create this JSON.

## `entity_type`
- **Required:** Yes
- **Type:** `ResourceLocation` / `Identifier`
- **Description:** Defines the pet's movement behaviour and generic immunities.

<details>
  <summary> Accepted values: </summary>

| Value                      | Description                   |
|----------------------------|-------------------------------|
| `pixelpets:walking_pet`    | Walking movement behaviour    |
| `pixelpets:swimming_pet`   | Swimming movement behaviour   |
| `pixelpets:amphibious_pet` | Amphibious movement behaviour |
| `pixelpets:flying_pet`     | Flying movement behaviour     |
</details>

---

## `generic_name`
- **Required:** No
- **Type:** `String`
- **Default:** `"Unnamed"`
- **Description:** The display name of the pet.

---

## `base_health`
- **Required:** No
- **Type:** `int`
- **Default:** `20`
- **Description:** Base amount of health.

---

## `rarity`
- **Required:** No
- **Type:** `PixelPetRarity`
- **Default:** `common`
- **Description:** Rarity of the pet.

<details>
  <summary> Accepted values: </summary>

- `common`
- `uncommon`
- `rare`
- `epic`
- `legendary`

</details>

---

## `typings`
- **Required:** No
- **Type:** List of `PixelPetTyping`
- **Default:** Empty list
- **Description:** List of typings that define this pet and allow other pets to target it.

<details>
  <summary> Accepted values: </summary>

- `mythical`
- `flying`
- `land`
- `aquatic`
- `arctic`

</details>

---

## `animation_id`
- **Required:** No
- **Type:** `ResourceLocation` / `Identifier`
- **Default:** `"pixelpets:default_pet"`
- **Description:** Geckolib animation file to use.
    - If using a custom animation, make sure it uses the same animation names as `"pixelpets:default_pet"`

---

## `tame_chance`
- **Required:** No
- **Type:** `int`
- **Default:** `25`
- **Description:** Percentage chance to tame pet per item use.

---

## `tame_item`
- **Required:** No
- **Type:** `Ingredient`
- **Default:** `"minecraft:apple"`
- **Description:** Items that can be used to tame the pet.
  - This is the same datatype used in [vanilla recipes](https://minecraft.wiki/w/Recipe_(Java_Edition)#JSON_format)

<details>
  <summary> Example values: </summary>

| Value                                                                                                      | Description                           |
|------------------------------------------------------------------------------------------------------------|---------------------------------------|
| "tame_item": {<br/> &emsp; "item":"minecraft:apple"<br/>}                                                  | Tame with just an apple               |
| "tame_item": {<br/> &emsp; "tag":"minecraft:anvil"<br/>}                                                   | Tame with any type of anvil           |
| "tame_item": [<br/>&emsp;{ "item":"minecraft:sweet_berries" },<br/>&emsp;{ "tag":"minecraft:anvil" }<br/>] | Tame with apples or any type of anvil |

</details>

---

## `scares`
- **Required:** No
- **Type:** `List of EntityType / EntityTypeTag`
- **Default:** `None`
- **Description:** Entities this pet will scare away.

<details>
    <summary> Example values: </summary>

| Value                                                                          | Description                             |
|--------------------------------------------------------------------------------|-----------------------------------------|
| "scares": [<br/>&emsp;"minecraft:wolf"<br/>]                                   | Scares wolves                           |
| "scares": [<br/>&emsp;"#minecraft:skeletons"<br/>]                             | Scares all types of skeleton            |
| "scares": [<br/>&emsp;"minecraft:wolf",<br/>&emsp;"#minecraft:skeletons"<br/>] | Scares wolves and all types of skeleton |

</details>

---

## `projectile_render`
- **Required:** No
- **Type:** [[ProjectileRenderData]]
- **Default:** `Snowball`
- **Description:** Defines how projectiles shot from this pet should look.

---

## `spawn_data`
- **Required:** No
- **Type:** [[SpawnData]]
- **Default:** Spawn anywhere, anyhow
- **Description:** Defines conditions required for a pet to spawn.

---

## `attack`
- **Required:** No
- **Type:** [[LeveledAttackData]]
- **Default:** No attacks
- **Description:** Defines how the pet attacks, and how their attacks change as they level
  - Pets can be melee or ranged focused, but if you want to change that between levels then be aware that pets can only switch from melee to ranged
  - Likewise, a pet with attacks cannot lose them at higher levels
  - The visuals of the projectile are defined above by `projectile_render`

---

## `buff`
- **Required:** No
- **Type:** [[LeveledBuffData]]
- **Default:** No buffs
- **Description:** Defines how the pet buff, and how their buffs change as they level