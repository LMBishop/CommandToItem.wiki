# Fields
### Valid fields for each item
Field|Required|Notes|Example
:--|:--|:--|:--
`name`|**true**|Supports colour.|todo
`item`|**true**|Full list of supported items [here](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html).|
`lore`|false|Supports colour.|
`enchantments`|false|Full list of supported enchantments [here](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/enchantments/Enchantment.html).|
`unbreakable`|false|-|
`itemflags`|false|Full list of supported itemflags [here](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/inventory/ItemFlag.html).|
`custommodeldata`|false|-|
`attributemodifiers`|false|The UUID should always be specified otherwise the server will randomly generate one on each restart causing items already existing in the world to not be recognised by the plugin.|
`on-use.commands`|**true**|-|
`on-use.consume`|false|Will consume by if unspecified.|
`on-use.cooldown`|false|Not recommended for long cooldowns as they do not persist through restarts.|
`on-use.messages`|false|Supports colour.|
`on-use.sound`|false|Full list of supported sounds [here](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Sound.html)|
### Config layout
```yaml
items:
  super-cool-item: # item ID - must be unique
    name: "&6&lSuper Cool Stick"
    item: STICK
    lore: 
     - "&7Really cool lore."
    # field4: value4
    # etc.
    on-use:
      commands: 
        - "kill %player%"
      cooldown: 25
      # on-use.field3: value3
      # etc.
  # super-cool-item-2: ...
```
# Examples
#### `name` [(return)](https://github.com/LMBishop/CommandToItem/wiki/Configuration#valid-fields-for-each-item)
```yaml
items:
  item-id:
    name: "&2&lSuper Cool Name"
    ...
```
#### `item` [(return)](https://github.com/LMBishop/CommandToItem/wiki/Configuration#valid-fields-for-each-item)
```yaml
items:
  item-id:
    item: "WHEAT"
    ...
```
#### `lore` [(return)](https://github.com/LMBishop/CommandToItem/wiki/Configuration#valid-fields-for-each-item)
```yaml
items:
  item-id:
    lore:
     - "Line 1"
     - "Line 2"
    ...
```
#### `enchantments` [(return)](https://github.com/LMBishop/CommandToItem/wiki/Configuration#valid-fields-for-each-item)
```yaml
items:
  item-id:
    enchantments:
      - "ARROW_INFINITE:1"
    ...
```
#### `unbreakable` [(return)](https://github.com/LMBishop/CommandToItem/wiki/Configuration#valid-fields-for-each-item)
```yaml
items:
  item-id:
    unbreakable: true
    ...
```
#### `itemflags` [(return)](https://github.com/LMBishop/CommandToItem/wiki/Configuration#valid-fields-for-each-item)
```yaml
items:
  item-id:
    itemflags:
     - ""
    ...
```