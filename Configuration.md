#### The default configuration can be found [here](https://github.com/LMBishop/CommandToItem/blob/master/src/main/resources/config.yml).
# Fields
### Valid fields for each item
Field|Required|Notes|Minecraft Version|Example
:--|:--|:--|:--|:--
`name`|✅|Supports colour.|-|[Jump](https://github.com/LMBishop/CommandToItem/wiki/Configuration#name-return)
`item`|✅|Full list of supported items [here](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html).|-|[Jump](https://github.com/LMBishop/CommandToItem/wiki/Configuration#item-return)
`lore`|❌|Supports colour.|1.8+|[Jump](https://github.com/LMBishop/CommandToItem/wiki/Configuration#lore-return)
`enchantments`|❌|For 1.13+, you must use the namespaced enchantment name (see example) in the format *"{namespace}:{name}:{level}"*. For pre-1.13, you must use the spigot name (list [here](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/enchantments/Enchantment.html)) in the format *"{name}:{level}"*.|1.8+|[Jump](https://github.com/LMBishop/CommandToItem/wiki/Configuration#enchantments-return)
`itemflags`|❌|Full list of supported itemflags [here](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/inventory/ItemFlag.html).|1.8+|[Jump](https://github.com/LMBishop/CommandToItem/wiki/Configuration#itemflags-return)
`unbreakable`|❌|-|1.13+|[Jump](https://github.com/LMBishop/CommandToItem/wiki/Configuration#unbreakable-return)
`attributemodifiers`|❌|The UUID should always be specified otherwise the server will randomly generate one on each restart causing items already existing in the world to not be recognised by the plugin. Full list of attributes [here](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/attribute/Attribute.html) and operations [here](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/attribute/AttributeModifier.Operation.html).|1.13+|[Jump](https://github.com/LMBishop/CommandToItem/wiki/Configuration#attributemodifiers-return)
`custommodeldata`|❌|-|1.14+|[Jump](https://github.com/LMBishop/CommandToItem/wiki/Configuration#custommodeldata-return)
`on-use.commands`|✅|If `%player%` is given, it will be replaced by the players name upon execution. You may specify `executeas:console` or `executeas:player` at the start of the command if you wish (will default to console if unspecified).|-|[Jump](https://github.com/LMBishop/CommandToItem/wiki/Configuration#on-usecommands-return)
`on-use.consume`|❌|Will consume by if unspecified.|-|[Jump](https://github.com/LMBishop/CommandToItem/wiki/Configuration#on-useconsume-return)
`on-use.cooldown`|❌|Measured in seconds. Not recommended for long cooldowns as they do not persist through restarts.|-|[Jump](https://github.com/LMBishop/CommandToItem/wiki/Configuration#on-usecooldown-return)
`on-use.messages`|❌|Supports colour.|-|[Jump](https://github.com/LMBishop/CommandToItem/wiki/Configuration#on-usemessages-return)
`on-use.sound`|❌|Full list of supported sounds [here](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Sound.html).|-|[Jump](https://github.com/LMBishop/CommandToItem/wiki/Configuration#on-usesound-return)
`options.permission-required`|❌|Permission will be "`commandtoitem.use.<item-id>`"|-|-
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
                  # (pre-1.13) USE SPIGOT NAMES -> format "{enchantment}:{level}" -> https://hub.spigotmc.org/javadocs/spigot/org/bukkit/enchantments/Enchantment.html
    enchantments: # (1.13+) USE VANILLA NAMES -> namespace for vanilla enchantments is "minecraft" -> format "{namespace}:{enchantment}:{level}"
      - "minecraft:infinity:1"
    ...
```
#### `itemflags` [(return)](https://github.com/LMBishop/CommandToItem/wiki/Configuration#valid-fields-for-each-item)
```yaml
items:
  item-id:
    itemflags:
     - "HIDE_ATTRIBUTES"
    ...
```
#### `unbreakable` [(return)](https://github.com/LMBishop/CommandToItem/wiki/Configuration#valid-fields-for-each-item)
```yaml
items:
  item-id:
    unbreakable: true
    ...
```
#### `attributemodifiers` [(return)](https://github.com/LMBishop/CommandToItem/wiki/Configuration#valid-fields-for-each-item)
```yaml
items:
  item-id:
    attributemodifiers:
      - attribute: GENERIC_MOVEMENT_SPEED
        modifier:
          uuid: "49dc07dc-bfdb-4dc7-85d3-66ef52b51858"
          name: "generic.movementSpeed"
          operation: ADD_NUMBER
          amount: 0.03
          equipmentslot: HAND
      - attribute: GENERIC_MOVEMENT_SPEED
        modifier:
          uuid: "e22513cf-b15f-4443-9e2f-103c0ff9731b"
          name: "generic.movementSpeed"
          operation: ADD_NUMBER
          amount: 0.01
          equipmentslot: OFF_HAND
    ...
```
#### `custommodeldata` [(return)](https://github.com/LMBishop/CommandToItem/wiki/Configuration#valid-fields-for-each-item)
```yaml
items:
  item-id:
    custommodeldata: 12345
    ...
```
#### `on-use.commands` [(return)](https://github.com/LMBishop/CommandToItem/wiki/Configuration#valid-fields-for-each-item)
```yaml
items:
  item-id:
    ...
    on-use:
      commands:
       - "kill %player%"
       - "executeas:player help"
```
#### `on-use.consume` [(return)](https://github.com/LMBishop/CommandToItem/wiki/Configuration#valid-fields-for-each-item)
```yaml
items:
  item-id:
    ...
    on-use:
      consume: false
```
#### `on-use.cooldown` [(return)](https://github.com/LMBishop/CommandToItem/wiki/Configuration#valid-fields-for-each-item)
```yaml
items:
  item-id:
    ...
    on-use:
      cooldown: 10
```
#### `on-use.messages` [(return)](https://github.com/LMBishop/CommandToItem/wiki/Configuration#valid-fields-for-each-item)
```yaml
items:
  item-id:
    ...
    on-use:
      messages:
       - "&cSome cool usage message here"
```
#### `on-use.sound` [(return)](https://github.com/LMBishop/CommandToItem/wiki/Configuration#valid-fields-for-each-item)
```yaml
items:
  item-id:
    ...
    on-use:
      sound: "BLOCK_ANVIL_HIT"
```