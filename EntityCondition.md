`EntityCondition` can be thought of as pick-and-choose. You define the type of condition you want, and then only fill out the data relevant to that type.  
For example, if you want the buff to only apply to targets who are wet, there's no reason to also give a list of biomes.  

  #### Data Input
  - `type`: The name of the condition. [Full List](#Condition-Types)
  - `invert`: Whether to use the OPPOSITE of the condition check.
  - `min`: A minimum number, for tests like Height.
  - `max`: A maximum number, for tests like Height.
  - `status_effects`: A list of status effects.
  - `biomes`: A biome / biome-tag / list of biomes/biome-tags.
  - `blocks`: A block / block-tag / list of blocks/block-tags. 
  - `rarities`: A list of PixelPetRarity
  - `types`: A list of PixelPetType

  #### Condition Types
  Types with `pet` in the name are only compatible with PixelPets.  
  Types with `player` in the name are only compatible with players.  
  - `is_pet_ranged`
  - `is_pet_melee`
  - `is_pet_rarity`
  - `is_pet_any_types`
  - `is_pet_all_types`
  - `player_pets_equipped`
  - `always_true`
  - `health_percent`
  - `has_status_effect`
  - `has_negative_effect`
  - `in_biome`
  - `on_block`
  - `in_water`
  - `is_wet`
  - `is_day`
  - `is_swimming`
  - `is_sprinting`
  - `is_crouching`
  - `is_glowing`
  - `on_ground`
  - `on_fire`
  - `in_lava`
  - `is_raining`
  - `is_thundering`
  - `height`
  - `biome_temperature`