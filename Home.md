This is a **Minecraft** mod which adds Wooden Shears to the game.

![Wooden Shears](https://raw.githubusercontent.com/cech12/WoodenShears/master/material/logo.png)

Wooden Shears act like vanilla Shears but have only a **durability of 50**. 

![Crafting recipe](https://raw.githubusercontent.com/cech12/WoodenShears/master/material/crafting.png)

Craftable with two Planks.

### Supported Behaviour

* shearing sheeps to get wool
* harvest leaves, cobweb, tall grass, seagrass, ferns (both normal and 2-high), dead bushes and vines
* shearing mooshrooms
* shearing a tripwire connected to a tripwire hook does not trigger it
* shearing pumpkins
* shearing snow golems
* shearing beehives or bee nests at honey level 5
* ... (everything vanilla shears can do)

## Dependencies

The Fabric / Quilt version needs the following mods:

- Fabric API ([Github](https://github.com/FabricMC/fabric), [Curseforge](https://www.curseforge.com/minecraft/mc-mods/fabric-api), [Modrinth](https://modrinth.com/mod/fabric-api)) 
- Cloth Config API ([Github](https://github.com/shedaniel/cloth-config), [Curseforge](https://www.curseforge.com/minecraft/mc-mods/cloth-config), [Modrinth](https://modrinth.com/mod/cloth-config))
- (for Minecraft 1.20.4) WSMLMB ([Github](https://github.com/AnAwesomGuy/wsmlmb), [Curseforge](https://www.curseforge.com/minecraft/mc-mods/wsmlmb), [Modrinth](https://modrinth.com/mod/wsmlmb))

## Configuration

Since mod version 1.2.0.0 there is a server config file, where you can configure preferences of the wooden shears. It lies in serverconfig directory of each savegame.

### durability

Defines the maximum durability of Wooden Shears.
* 50 - 50 shearing interactions (**default**)
* 0 - deactivates the durability