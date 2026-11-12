### `scale`
- **Required:** No
- **Type:** `float`
- **Default:** `1.0`
- **Description:** Size multiplier.

---

### `full_bright`
- **Required:** No
- **Type:** `boolean`
- **Default:** `false`
- **Description:** Whether to render with full-bright.

---

### `particle_trail`
- **Required:** No
- **Type:** [[ParticleData]]
- **Default:** None
- **Description:** Trail of particles, `count` is treated as ticks between each particle spawn
  - I recommend setting `count` to 1 or 2 for nicer trails

---

### `type`
- **Required:** Yes
- **Type:** `String`
- **Values:** `item` | `model`
- **Description:** Whether to use a custom model, or an item.

    <details>
        <summary> Item format: </summary>
  
    ### `item`
    - **Required:** No
    - **Type:** `ResourceLocation` / `Identifier`
    - **Default:** `minecraft:snowball`
    - **Description:** Item to render as the projectile.
  
    </details>

    <details>
        <summary> Model format: </summary>

    ### `model`
    - **Required:** No
    - **Type:** `ResourceLocation` / `Identifier`
    - **Default:** `"pixelpets:empty_pet_projectile"`
    - **Description:** Geckolib model file.

    ### `texture`
    - **Required:** No
    - **Type:** `ResourceLocation` / `Identifier`
    - **Default:** `"pixelpets:empty_pet_projectile"`
    - **Description:** Texture file.

    ### `animation`
    - **Required:** No
    - **Type:** `ResourceLocation` / `Identifier`
    - **Default:** `"pixelpets:empty_pet_projectile"`
    - **Description:** Geckolib animation file.
  
    </details>

</details>