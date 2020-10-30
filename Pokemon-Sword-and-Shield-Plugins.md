# BuyBargains Plugin

This plugin automatically buy items from the bargain shop in Stow on the Side.

## Usage:

1. Play the online ranked battle to avoid time skip penalties.
1. Go to Bargain Shop in Stow on the Side.
1. Run the script in front of clerk.

```sh
$ sudo joycontrol-pluginloader -r <Switch Bluetooth Mac address> plugins/pokemon-swsh/TimeSkipGlitch/BuyBargains.py
```

# ChangeRaidPokemon Plugin

This plugin shuffles the Pokemon infinitely in the Max Raid Battle.  
It resets every three days so you can use it to find the seed value for Pokemon RNG.

This plugin was created by [Zobio](https://github.com/Zobio).

## Requirements:

- The date on the Nintendo switch must not be 29, 30, or 31 days.
- The date format is YYYY/MM/DD (e.g. 2020/08/20).  
  If the date format is different, change the language of the Nintendo switch to Japanese, Chinese, or Korean.

## Usage:

1. Active a Pokemon den using a Wishing Piece.
1. Get a watt.
1. Save the game.
1. Run the script in front of a Pokemon den.

```sh
$ sudo joycontrol-pluginloader -r <Switch Bluetooth Mac address> plugins/pokemon-swsh/TimeSkipGlitch/ChangeRaidPokemon.py
```

# GetBerries Plugin

This plugin automatically shake the tree and collect the berries.

## Usage:

1. Play the online ranked battle to avoid time skip penalties.
1. Run the script in front of the tree.

```sh
$ sudo joycontrol-pluginloader -r <Switch Bluetooth Mac address> plugins/pokemon-swsh/TimeSkipGlitch/GetBerries.py
```

# GetFeathers Plugin

This plugin automatically collect feathers on the bridge in route 5.

## Usage:

1. Play the online ranked battle to avoid time skip penalties.
1. Go to a Pokemon Nursery in Route 5.
1. Run the script.

```sh
$ sudo joycontrol-pluginloader -r <Switch Bluetooth Mac address> plugins/pokemon-swsh/TimeSkipGlitch/GetFeathers.py
```

# GetWatts Plugin

This plugin automatically collect watts.

## Usage:

1. Play the online ranked battle to avoid time skip penalties.
1. Active a Pokemon den using a Wishing Piece.
1. Run the script.

```sh
$ sudo joycontrol-pluginloader -r <Switch Bluetooth Mac address> plugins/pokemon-swsh/TimeSkipGlitch/GetWatts.py
```

# TryLotoID Plugin

This plugin automatically tries the Loto-ID.

## Usage:

1. Play the online ranked battle to avoid time skip penalties.
1. Run the script in front of Rotomi in Pokemon Center.

```sh
$ sudo joycontrol-pluginloader -r <Switch Bluetooth Mac address> plugins/pokemon-swsh/TimeSkipGlitch/TryLotoID.py
```

# AutoRaid Plugin

This plugin automatically conduct Max Raid Battles.

## Requirements:

- A lot of Pokemon Balls
- A lot of Wishing Pieces
- Set the "Send to Boxes" option to "Automatic"
- Set the "Give Nicknames" option to "Don't give"
- A Pokemon with only one move.

## Usage:

1. Have a Pokemon with only one move.
1. Run the script in front of a Pokemon den.

```sh
$ sudo joycontrol-pluginloader -r <Switch Bluetooth Mac address> plugins/pokemon-swsh/AutoRaid.py
```

# CombineHoneyAndCandy Plugin

This plugin automatically combines three Honey and a Rare Candy to create a Wishing Piece.

## Usage:

1. Use the Cram-o-Matic to combine the three Honeys and a Rare Candy.
1. Run the script specifing the current number of Honey and Rare Candy.

```sh
$ sudo joycontrol-pluginloader -r <Switch Bluetooth Mac address> plugins/pokemon-swsh/CombineHoneyAndCandy.py --plugin-options <Number of Honeys> <Number of Rare Candies>
```

# DistributeRaid Plugin

This plugin distributes a Pokemon in max raid battle.
1. Set a password (link code) to join the Raid Battle and wait for 1 minute.
1. After 1 minute, start the raid battle and reset the game immediately.
1. Repeat the above.

This plugin was created by [Zobio](https://github.com/Zobio).

## Usage:

1. Save the game in front of the Pokemon den you want to distribute.
1. Open the "Home" menu and close the game.
1. Run the script.

```sh
$ sudo joycontrol-pluginloader -r <Switch Bluetooth Mac address> plugins/pokemon-swsh/DistributeRaid.py --plugin-options <8-digit link code>
```

If you want to boot from backup, specify "backup".

```sh
$ sudo joycontrol-pluginloader -r <Switch Bluetooth Mac address> plugins/pokemon-swsh/DistributeRaid.py --plugin-options <8-digit link code> backup
```

# HatchEggs Plugin

This plugin can automatically hatch up to max 960 eggs.

## Requirements:

- Upgreded Rotom Bike
- Oval Charm
- Pokemon with "Flame Body" (Coalossal, Chandelure, etc.)

## Usage:

1. Move "POKEMON" menu icon to the upper left.
1. Disconnect from the Internet.
1. Empty a pokemon box.
1. Have a Pokemon With "Flame Body".
1. Go to a Pokemon Nursery in Wild Area.
1. Run the script.

```sh
$ sudo joycontrol-pluginloader -r <Switch Bluetooth Mac address> plugins/pokemon-swsh/HatchEggs.py --plugin-options <egg cycle> <Number of Pokemon you want to hatch>
```

For example, if you want to hatch 30 Eevees:

```sh
$ sudo joycontrol-pluginloader -r <Switch Bluetooth Mac address> plugins/pokemon-swsh/HatchEggs.py --plugin-options 35 30 
```

About the "egg cycle", please see [here](https://bulbapedia.bulbagarden.net/wiki/List_of_Pok%C3%A9mon_by_base_Egg_cycles).

# LoopBattleTower Plugin

This plugin can win the "Battle Tower" automatically.

## Usage:

1. Rent a team for the battle tower (TEAM ID: 0000-0006-15Y4-3R).
1. Join the single battle with the team you rented.
1. Run the script.

```sh
$ sudo joycontrol-pluginloader -r <Switch Bluetooth Mac address> plugins/pokemon-swsh/LoopBattleTower.py
```

## References:

- https://twitter.com/satoon_sugar/status/1208248084653674496 (Japanese)
- https://twitter.com/satoon_sugar/status/1208253657470226432 (Japanese)

# LoopTournament Plugin

This plugin can win the "Champion Tournaments" automatically.

## Usage:

1. Have a Pokemon with one move (e.g. Zacian who only learns "Iron Head").
1. Go to the reception of Shoot Stadium.
1. Run the script.

```sh
$ sudo joycontrol-pluginloader -r <Switch Bluetooth Mac address> plugins/pokemon-swsh/LoopTournament.py
```

## Reference:

- http://niwaka-syndrome.blog.jp/archives/20509394.html (Japanese)

# ReleasePokemons Plugin

This plugin automatically release Pokemons in a specified number of boxes.

## Usage:

1. Open the box with Pokemons you want to release.
1. Run the script specifing the number of boxes you want to release.

```sh
$ sudo joycontrol-pluginloader -r <Switch Bluetooth Mac address> plugins/pokemon-swsh/ReleasePokemons.py --plugin-options <Number of boxes>
```

# SkipDays Plugin

This plugin advances the number of days specified for the Pokemon RNG.  
This plugin was created by [Zobio](https://github.com/Zobio).

## Caution:

This plugin is possible that cause missing input. It's not recommended if you need to advance many days for the Pokemon RNG.

## Requirements:

- The date on the Nintendo Switch is the first day of the month with 31 days.
- The date format is YYYY/MM/DD (e.g. 2020/08/01).  
  If the date format is different, change the language of the Nintendo switch to Japanese, Chinese, or Korean.

## Usage:

1. Open the "Home > System Settings > System > Date and Time"
1. Place the cursor on the bottom "Date and Time".
1. Run the script specifying the number of days you want to advance.

```sh
$ sudo joycontrol-pluginloader -r <Switch Bluetooth Mac address> plugins/pokemon-swsh/SkipDays.py --plugin-options <days>
```