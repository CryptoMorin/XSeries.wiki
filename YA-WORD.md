# Yet Another Way Of Reading Documentations

Documentations written in **YAWORD** format use a mix of [YAML](https://yaml.org/) and [Ruby](https://ruby-doc.org/) syntax.\
This combination is useful on GitHub which allows authors to express their intent and available values for YAML config options in a compact and colorized way on GitHub with the least amount of syntax overhead.

### How to read this document? 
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