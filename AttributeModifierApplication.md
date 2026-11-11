### `attribute`
- **Required:** Yes
- **Type:** `Attribute`
- **Default:** None
- **Description:** The attribute to affect.
   - Be aware that attribute names changed in 1.21.2
   - Old MC wiki page: https://minecraft.wiki/w/Attribute?oldid=2663201
   - 1.21.1 MC Code: https://mcsrc.dev/2/1.21.1/net/minecraft/world/entity/ai/attributes/Attributes

---

### `modifier`
- **Required:** Yes
- **Type:** `AttributeModifier`
- **Default:** None
- **Description:** The custom name, value, and operation to use.
  
<details>
    <summary> AttributeModifier example: </summary>
        
Worth reading this: https://minecraft.wiki/w/Attribute#Modifiers.  
The `id` is custom, and should be made unique to your pet/buff.  
The `amount` is `float` value, note that each attribute has a range of valid values.  
The `operation` is how the modifier should be applied to the attribute and other modifiers.
```json
"modifier": {
  "id": "pixelpets:platypus.scale",
  "amount": 1.0,
  "operation": "add_value"
}
```

</details>