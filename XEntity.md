This document will use a similar syntax to YAML as a specification of how XEntity sections work.

# How to read this document? 
Imagine this as your `config.yml` and these are all the option names you can choose.\
Right in front of the options there are some words like `Text` and `Number` these are the types-the values that can be used for those options.

## Types
```yml
Text: This means it's a normal text. You can put whatever you want, but some of them have a link right after them and you can only choose one of those words from the link.
Boolean: Either 'true' or 'false'
Number: A positive integer. 0, 1, 2 etc (but not for example 1.455 or 56.434, 3.5)
        Note that this option is mainly used for specifying "ticks" of something. 20 ticks in Minecraft is 1 second.
        If you're interested about ticks, visit https://minecraft.fandom.com/wiki/Tick
Decimal: A positive decimal. 0, 1, 2, 1.455, 4.345, 4.5, 777.55 etc

# More complex types:
Item: https://github.com/CryptoMorin/XSeries/wiki/XItemStack
Potion: https://github.com/CryptoMorin/XSeries/wiki/XPotion
Entity: https://github.com/CryptoMorin/XSeries/wiki/XEntity
List: A list of text
```

`Number` and `Decimal` might be followed by `; Min - Max` for the minimum and maximum values (inclusive) that you can use for this option. E.g.
```ruby
option: Number ; 0 - 10
```
It means you can only choose a number between `0` and `10` (including 0 and 10)


## Conditional Options
```ruby
case # ignore this line
when { type: Something } then option: ...
```

It's just simple English! It says **only** when the option `type` has value `Something` then the option named `option` is useful.\
So for example
```ruby
case # ignore this line
when { type: BOAT } then tree-species: Text
```

Means that `tree-species` option is a text option that is only useful if the `type` option is set to `BOAT`

Similarly something like
```ruby
case option: Something
  when { someOtherOption: Sth } then           # Options
  when { someOtherOption: SomethingElse } then # Options2
end case
```

Means that `option` should have values specified in the `# Options` part if `someOtherOption` is `Sth`
and it should have values specified in the `# Options2` part if `someOtherOption` is `SomethingElse`

## Type Definitions

Sometimes to avoid repeating the same thing over and over again you'll see that instead of the normal types like `Text` and `Number` there's a word in ALL CAPS written instead. These are called `type definitions`. So if you see something like
```ruby
start-loot: LOOT
end-loot:   LOOT
...

# It means look for something like:

def LOOT
  chance: Number
  rarity: Text
end
```

To understand this, all you have to do is to replace the options between `def` (definition) and `end` where you saw `SOMETHING`
```ruby
start-loot:
  chance: Number
  rarity: Text
end-loot:
  chance: Number
  rarity: Text
```

<br><br>
___

```ruby
case while # ignore this line

type: Text # https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/entity/EntityType.html
name: Text # The name displayed above the entity head. Supports colors.
health: Decimal ; 0 - 2048
glowing: Boolean # https://minecraft.fandom.com/wiki/Glowing
gravity: Boolean # Won't be able to fall down.
silent:  Boolean # Won't make any passive noise.
AI:      Boolean # Whether the entity can move on its own. true by default.
can-pickup-items: Boolean
collidable: Boolean # Can other players push this entity?
gliding:  Boolean # Is the entity gliding?
swimming: Boolean # Is the entity swimming?
remove-when-far-away: Boolean # Despawn the entity when no player can see it?

max-air: Number # Maximum ticks this entity can stay alive before taking damage under water.
remaining-air: Number # Remaining ticks until the entity start to drown.
no-damage-ticks: Number # Hit cooldown (If set to 1 for example, you can spam hit)
fire-ticks: Number # The amount of ticks that the entity will be on fire.
fall-distance: Number # Rarely used. The distance that the entity fell until it hit the block. Usually used for calculating damage.
invulnerable: Boolean # The entity will not receive any damage at all.
ticks-lived: Number # Age of this entity since it spawned.
portal-cooldown: Number # Gets the period of time (in ticks) before this entity can use a portal.

# e.g. 
# effects:
#  - "SLOW, 10, 2"
#  - "NAUSEA, 10, 2"
effects: List # of Potion

case color: Text
  when { type: LLAMA } then # https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/entity/Llama.Color.html#enum-constant-summary
  when { type: WOLF  } then # https://hub.spigotmc.org/javadocs/spigot/org/bukkit/DyeColor.html#enum-constant-summary
end case

when { type: BOAT       } then tree-species: Text # https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/TreeSpecies.html
when { type: AXOLOTL    } then playing-dead: Boolean
when { type: GOAT       } then screaming: Boolean
when { type: GLOW_SQUID } then dark-ticks-remaining: Number # Number of dark ticks remaining for this squid. Bravo Six will go dark for 100 ticks (5 seconds) if damaged.

equipment:
  main-hand:  EQUIPMENT_ITEM
  off-hand:   EQUIPMENT_ITEM
  helmet:     EQUIPMENT_ITEM
  chestplate: EQUIPMENT_ITEM
  leggings:   EQUIPMENT_ITEM
  boots:      EQUIPMENT_ITEM

  def EQUIPMENT_ITEM
    drop-chance: Decimal ; 0.0 - 1.0 # So for example 50% would be 0.5
    item: Item
  end
```