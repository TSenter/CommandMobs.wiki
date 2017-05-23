This page documents the available commands including their syntax and use.


Command List
-----
[New](#new)  
[Customizer](#customizer)  
[Mod](#mod)  


## New
This is the most basic and also most essential command inside CommandMobs. The **new** command creates a new CommandMob.  

### Syntax
`/cm new (type)`  


| Parameter |       Description        | Options | Example |
| :-------: | ------------------------ | ------- | ------- |
| `type`    | The type of mob to spawn | See [mob types](https://github.com/TSenter/CommandMobs/wiki/Customizer#mob-type) | `/cm new Sheep` |  


## Customizer
Give yourself (or another player) a [Customizer](https://github.com/TSenter/CommandMobs/wiki/Customizer).  

### Syntax  
`/cm customizer (player)`  

| Parameter |        Description       | Options | Example |
| :-------: | ------------------------ | ------- | ------- |
| `player`  | The player receiving the Customizer | N/A | `/cm customizer MisterIosa` |  


## Mod
**Warning:** the `mod` command is very powerful, and as such can have negative consequences if used incorrectly. 
***
The `mod` command is meant to be used only by CommandMobs, should you need to change the characteristics of one. Any trait, whether a customization or property, can be modified via this command.  

### Syntax  
`/cm mod [uuid] [path] [value]`  

The `mod` command functions by the following premise: a CommandMob is described by a collection of keys and values. A key corresponds to a certain value. As the `mod` command is intended to be used solely by CommandMobs, the `uuid` parameter should be filled through the `%u`. It is possible, albeit discouraged, to manually enter the 36-character [UUID](https://en.wikipedia.org/wiki/Universally_unique_identifier) of a mob, although this leaves room for error.  

### Properties  
The behavior of CommandMobs are defined by certain properties. Refer to the table below for a detailed list of all properties, as well as all valid values.  

|       Path        | Description | Values | Example |
| :---------------: | ----------- | ------ | ------- |
| `properties.type` | Type of mob | See [Mob Type](https://github.com/TSenter/CommandMobs/wiki/Customizer#mob-type) | `/cm mod %u properties.type OCELOT` |
| `properties.name` | Display name of mob | See [Renaming Tool](https://github.com/TSenter/CommandMobs/wiki/Customizer#renaming-tool) | `/cm mod %u properties.name %s&7Buy&8 1 Iron Sword&7 for &8$15` |
| `properties.price` | Price of a mob | See [Price](https://github.com/TSenter/CommandMobs/wiki/Customizer#price) | `/cm mod %u properties.price 15` |
| `properties.kill` | The [killability](https://github.com/TSenter/CommandMobs/wiki/Customizer#killability) of a mob | true<br>false | `/cm mod %u properties.kill true` |
| `properties.move` | See [Movement](https://github.com/TSenter/CommandMobs/wiki/Customizer#movement) | true<br>false | `/cm mod %u properties.move true` |

As of v2.2.0, commands and messages cannot be modified via command.  

### Customizations
The appearance of CommandMobs are defined by certain properties. Refer to the table below for a detailed list of all customizations, as well as all valid values.  

| Path | Description | Values | Example |
| :--: | ----------- | ------ | ------- |
| `customs.baby` | See [Baby](https://github.com/TSenter/CommandMobs/wiki/Mob-Customization#baby) | true<br>false | `/cm mod %u customs.baby true` |
| `customs.cat` | See [Cat Fur](https://github.com/TSenter/CommandMobs/wiki/Mob-Customization#cat-fur) | WILD<br>TUXEDO<br>ORANGE_TABBY<br>SIAMESE | `/cm mod %u customs.cat TUXEDO` |
| `customs.horseColor` | See [Horse Coats](https://github.com/TSenter/CommandMobs/wiki/Mob-Customization#colors) | WHITE<br>CREAMY<br>CHESTNUT<br>BROWN<br>BLACK<br>GRAY<br>DARK_BROWN | `/cm mod %u customs.horseColor CREAMY` |
| `customs.horseStyle` | See [Horse Styles](https://github.com/TSenter/CommandMobs/wiki/Mob-Customization#styles) | NONE<br>WHITE<br>WHITEFIELD<br>WHITE_DOTS<br>BLACK_DOTS<br> | `/cm mod %u customs.horseStyle WHITE_DOTS` |
| `customs.sheep` | See [Sheep Wool](https://github.com/TSenter/CommandMobs/wiki/Mob-Customization#sheep-wool) | WHITE<br>ORANGE<br>MAGENTA<br>LIGHT_BLUE<br>YELLOW<br>LIME<br>PINK<br>GRAY<br>SILVER<br>CYAN<br>PURPLE<br>BLUE<br>BROWN<br>GREEN<br>RED<br>BLACK | `/cm mod %u customs.sheep RED` |
| `customs.profession` | See [Villager Professions](https://github.com/TSenter/CommandMobs/wiki/Mob-Customization#villager-professions) | FARMER<br>LIBRARIAN<br>PRIEST<br>BLACKSMITH<br>BUTCHER<br>NITWIT | `/cm mod %u customs.profession NITWIT` |