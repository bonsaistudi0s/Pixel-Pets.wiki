TargetCondition is a generic object that can be used to test if an entity meets a specific condition. There are many conditions you might want to use, and they all might want/need different information. For example, if you want to test if an entity is in a certain biome, the TargetCondition you use will need to be given the biome information in the PixelPetData JSON. This information would be irrelevant though if you wanted to test if the entity was underwater though.

To accommodate such varied data requirements, TargetCondition follows a similar pattern to Minecraft's [PlacementModifier](https://minecraft.wiki/w/Placed_feature#Placement_modifiers), which looks like this:
```json
{
  "type":"pixepets:example_target_condition"
  "example_data_1": ...
  ...
}
```

For a more complex example, let's make a list of conditions for a [[buff|LeveledBuffData]]:
```json
"conditions": [
   {
     "type":"pixelpets:in_water",
   },
   {
     "type":"pixelpets:in_biome",
     "biomes": "minecraft:jungle"
   },
   {
     "type":"pixelpets:pet_rarity",
     "rarities": [
        "common"
     ]
   }
]
```

# Built-in TargetConditions

## Generic
Should work on any entity

### `pixelpets:always_true`
- **Description:** True. Useful if you want to go from conditional to unconditional on level-up

### `pixelpets:in_water`
- **Description:** True if the entity is in water

### `pixelpets:is_wet`
- **Description:** True if the entity is wet (from water / rain)

### `pixelpets:in_lava`
- **Description:** True if the entity is in lava

### `pixelpets:on_fire`
- **Description:** True if the entity is on fire

### `pixelpets:is_swimming`
- **Description:** True if the entity is swimming

### `pixelpets:is_crouching`
- **Description:** True if the entity is crouching

### `pixelpets:is_sprinting`
- **Description:** True if the entity is sprinting

### `pixelpets:has_status_effect`
- **Description:** True if the entity has any/all listed status effects
- **Input Data:**:  
   `"status_effects"`: `ResourceLocation`/`Identifier` | `Tag` | List of either   
   `"all"`: [`true` | `false`] (default `true`)

### `pixelpets:has_negative_effect`
- **Description:** True if the entity has at least 1 negative status effect

### `pixelpets:health_percent`
- **Description:** True if the entity health as a percentage `X` of max HP is `min` <= `X` <= `max`
- **Input Data:**:  
   `"min"`: `int` (default `0`)   
   `"max"`: `int` (default `100`) 

### `pixelpets:on_block`
- **Description:** True if the entity is on one of these blocks
- **Input Data:**:  
   `"blocks"`: `ResourceLocation`/`Identifier` | `Tag` | List of either   

### `pixelpets:is_raining`
- **Description:** True if it's raining

### `pixelpets:is_thundering`
- **Description:** True if it's thundering

### `pixelpets:is_day`
- **Description:** True if it's day (time < 12000)

### `pixelpets:is_night`
- **Description:** True if it's night (time > 12000)

### `pixelpets:is_time`
- **Description:** True if `min` <= `time` <= `max`
- **Input Data:**:  
   `"min"`: `int` (default `0`)   
   `"max"`: `int` (default `24000`) 

### `pixelpets:is_height`
- **Description:** True if `min` <= `height (y)` <= `max`
- **Input Data:**:  
   `"min"`: `int` (default `-1024`)   
   `"max"`: `int` (default `1024`) 

### `pixelpets:in_biome`
- **Description:** True if the entity is in one of these biomes
- **Input Data:**:  
   `"biomes"`: `ResourceLocation`/`Identifier` | `Tag` | List of either   

### `pixelpets:in_hot_biome`
- **Description:** True if the entity is in a biome with temperature >= 0.9

### `pixelpets:in_cold_biome`
- **Description:** True if the entity is in a biome with temperature <= 0.2


## Pet Specific
Will only work on pets, false otherwise

### `pixelpets:is_pet_ranged`
- **Description:** True if the entity is a pet and has a ranged attack

### `pixelpets:is_pet_melee`
- **Description:** True if the entity is a pet and has a melee attack

### `pixelpets:is_pet_rarity`
- **Description:** True if the entity is a pet and has any of the listed rarities
- **Input Data:**:  
   `"rarities"`: List of `PixelPetRarity`

### `pixelpets:is_pet_type`
- **Description:** True if the entity is a pet and has any/all of the listed types
- **Input Data:**:  
   `"types"`: List of `PixelPetType`  
   `"all"`: [`true` | `false`] (default `true`)


## Player Specific
Will only work on players, false otherwise

### `pixelpets:player_pets_equipped`
- **Description:** True if the entity is a player and has `min` <= X <= `max` pets equipped
- **Input Data:**:  
   `"min"`: `int` (default `0`)   
   `"max"`: `int` (default `4`) 


# Custom TargetConditions
If you have an idea for a condition you think would be good to add to the base mod, consider submitting a [feature request](https://github.com/bonsaistudi0s/Pixel-Pets/issues)!  

If you're making an addon for PixelPets, you can create your own TargetConditions. This is useful if there are hyper specific conditions you want, or conditions that rely on other mods.

Here is a simple example. Notice that it is a record, this is to make equality checks easier.
```java
public record InWaterCondition() implements TargetCondition {
    
    // This is where you load your custom data if needed
    public static final MapCodec<InWaterCondition> CODEC = MapCodec.unit(new InWaterCondition());

    // Links to where you register your TargetConditions
    @Override
    public TargetConditionType<?> type() {
        return ModTargetConditions.IN_WATER.get();
    }

    // The actual test function that will be called
    @Override
    public boolean test(LivingEntity entity) {
        return entity.isInWater();
    }

    // Used when generating pet ability descriptions
    // Should be more complex than this if you're passing in extra data
    // Ideally should be a translation key, but it's up to you
    @Override
    public Component describe() {
        return Component.translatable("pixelpets.target_conditions.in_water");
    }
}
```

You'll need to register any TargetConditions you create, which is where you assign a `ResourceLocation`/`Identifier` that your pet JSONs will use.

Here is an example of that (using ResourcefulLib, other registration methods are available):
```java
public class ModTargetConditions {

    public static final ResourcefulRegistry<TargetConditionType<?>> TYPES =
            ResourcefulRegistries.create(PixelPets.TARGET_CONDITION_TYPES, PixelPets.MOD_ID);

    public static final RegistryEntry<TargetConditionType<InWaterCondition>> IN_WATER =
            TYPES.register("in_water", () -> new TargetConditionType<>(InWaterCondition.CODEC));

}
```