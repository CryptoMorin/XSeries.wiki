```rb
name: Text # The name of the item.
lore: Text or [Text] # The lore of the item. You can use this differently. A single text for a single line of lore or
                     # a list of text (optionally also separated by newline \n characters) for multiple lines.
material: Text # https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html
amount: Number # The item amount.
damage: Decimal # The item's damage (durability).

skull: Text
"Text The item's skull texture This can be a player's name, UUID, a "textures.minecraft.com" link or a Base64."  \
"The recommended value is always Base64 as it doesn't require encoding and connections."                         \
"A good website to get skull textures from that also supports Base64 is "minecraft-heads.com/custom-heads"       \
"The value preference for this option from best to worst is as follows: #{Base64 then URL then UUID then Name}"  \
"Note that you need to set the material to "PLAYER_HEAD" for this to work."

unbreakable: Boolean # Whether this item should have an unbreakable attribute.
model-data: Number # The 1.14 custom data models feature.

enchants: [Enchant]
class Enchant
  EnchantmentName: Number # The level of the enchantment.
end

# Example:
enchants:
  ARROW_FIRE: 2
  DURABILITY: 3


flags: Flag or [Flag] # Item flags in Minecraft are badly named, so it might not do the exact thing you're looking for.
                      # In this case, you might want to try other flags. 
alias Flag: for Text
  ALL              # Includes all these flags.
  HIDE_ATTRIBUTES  # Setting to show/hide attributes. (Read further for attributes)
  HIDE_DESTROYS    # Setting to show/hide what the item can break/destroy.
  HIDE_DYE         # Setting to show/hide dyes from colored leather armor.
  HIDE_ENCHANTS    # Setting to show/hide enchants.
  HIDE_PLACED_ON   # Setting to show/hide where this item can be build/placed on.
  HIDE_UNBREAKABLE # Setting to show/hide the unbreakable state. (This is not the same as unbreaking enchant)
  HIDE_POTION_EFFECTS # Setting to show/hide potion effects, book and firework information, map tooltips, and enchantments of enchanted books.
alias end

# E.g.
flags: [HIDE_ATTRIBUTES, HIDE_POTION_EFFECTS]


attributes: [Attribute] # Item attributes are the numbers shown in the bottom of the item's description under the item's lore. You can hide these with item flags but you can also change them with attributes.\

class Attribute
  AttributeName: Text # https://hub.spigotmc.org/javadocs/spigot/org/bukkit/attribute/Attribute.html
    name: Text # https://minecraft.gamepedia.com/Attribute
    amount: Decimal # The modifier's number.
    operation: Text # https://hub.spigotmc.org/javadocs/spigot/org/bukkit/attribute/AttributeModifier.Operation.html
    slot: Slot # The attribute will only take effect if this item is placed in this particular slot.
end

alias Slot: for Text    HEAD or CHEST or LEGS or FEET or HAND or OFF_HAND

case
when { material: any BANNER } then patterns: [Pattern] () as the key and [Dye Color](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/DyeColor.html) as the value.

when { material: any LEATHER_ARMOR } then color: Color

when { material: SPAWNER } then spawner: Text # https://hub.spigotmc.org/javadocs/spigot/org/bukkit/entity/EntityType.html

when { material: CROSSBOW } then projectiles: [Item] # A list of items for charged projectiles of a crossbow.
when { material: SUSPICIOUS_STEW } then effects: [Potion]
when { material: TROPICAL_FISH } then color and pattern-color # [Dye Color](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/DyeColor.html) used for tropical fish and [pattern](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/entity/TropicalFish.Pattern.html) used for the pattern.
when { material: FIREWORK } then
  power: Decimal # The power of a firework.
  firework:
    flicker: Boolean # Firework should flicker
    trial: Boolean # Firework should have trial.
    colors: [Color]
    fade-colors: [Color]
    type: Text # The firework https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/FireworkEffect.Type.html
end

alias Color: for Text "red, green, blue" or "hex color"
```

Out of all these values, only the `material` option is required.