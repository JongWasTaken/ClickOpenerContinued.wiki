## `whitelist` - List of allowed items
Valid entries:
- Id: minecraft:crafting_table
- Item tag: item#minecraft:anvil
- Or block tag: block#minecraft:shulker_boxes
  
Tags without prefix are treated as item and block tags.
  
## `blacklist` - List of disallowed items
Useful for excluding a single item from a tag like `minecraft:damaged_anvil`.


## `defaultClickType`
The default `clickType` in new player configs.
  
Can be:
- `LEFT`
- `RIGHT`
- `SHIFT_LEFT`
- `SHIFT_RIGHT`
- `DROP`
- `CTRL_DROP`
- `NONE`
  
Default: RIGHT
