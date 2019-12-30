This page describes OMs configuration file. When opening the config file for the first time, you might have recognized the header of the configuration file is starting with something like `# OuroborosMinesv1.0.0-SNAPSHOT`. This is just an information on the version of OM that generated the configuration file.

## Default
Key: `default`

Description: When true every region will be handled as mine unless defined otherwise. This options is not recommended for the most cases and might affect the servers performance, as OM has to process every block change in detail.

## Chat
### Prefix
Key: `chat.prefix`

Description: This option defines the prefix used in player messages.

## Materials
Key: `materials`

The materials section contains the definitions of mineable materials. These definitions are structured as follows:
```yml
stone: <-- The key represents the mined material.
  replacements: <-- The replacements-list contains every material that will could replace the mined material.
    -cobblestone_block <-- In this case stone can be replaced with cobblestone-blocks.
  cooldown: 10 <-- The cooldown (in seconds) defines the time for the mined block to respawn.
```
by default the configuration looks like this:
```yml
materials:
  stone:
    replacements:
      - cobblestone
    cooldown: 10

  coal_ore:
    replacements:
      - stone
    cooldown: 20

  gold_ore:
    replacements:
      - stone
    cooldown: 30

  iron_ore:
    replacements:
      - stone
    cooldown:  40

  emerald_ore:
    replacements:
      - stone
    cooldown: 50

  diamond_ore:
    replacements:
      - stone
    cooldown: 120
```

### Additional customizations
#### Randomizing cooldowns:
Cooldowns can be randomized. Just use a range as cooldown. A cooldown with the value of "10-60" will generate
a random cooldown between ten and 60 seconds.
#### Rich deposits:
To make mining even more interesting it is possible to give regular ores a small chance to replace themselves withtheir own material. You can do so by adding the `rich-chance` and `rich-amount` property to a material defined in the configuration.
The property `rich-chance` accepts doubles as type, which means you're allowed to use frictional digits.
The property `rich-amount` accepts ranges, as well as single numbers as value with the first one being the minimum and the second one as maximum. If only one number is given, it will be used as fixed amount.
This is an example on how to use both of these customizations:
```yml
  gold_ore:
    replacements:
      - stone
    cooldown: 30-45
    rich-chance: 5
    rich-amount: 2-4
```
This exmaple shows a gold-ore configuration with a cooldown between 30 and 45 seconds and a chance of 5% of getting replaced by its original material with an amount of 2-4 meaning it can be mined betwenn two and four times, before it's respawning.
