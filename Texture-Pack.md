Texture packs allows you to override the games default textures, and replace them with your own.
Maybe you don't like the default ore texture? or maybe the zombie is too scary? either way, texture packs are the way 
to go!

You can have multiple texture packs installed at once, but only one can be active at a time, this might change in the
future. To activate a texture, simply go into the settings, Idle Plus > Texture Pack, and select the texture pack you
want to use from the dropdown, after that restart your game and the texture pack will be activated.

> [!NOTE]
> There are some restrictions that are good to know about before starting:
> - The texture pack must be a folder, it can't be a zip file or any other type of file (will probably change in the future).
> - Only one texture pack can be active at a time.
> - Only items and combat enemies are supported as of right now, more will be added in the future.
> - You must restart the game for the texture pack to be enabled / disabled.

## Installing a Texture Pack
To install a texture pack, simply download the texture pack and place it inside the `texturepacks` folder 
(`BepInEx/plugins/IdlePlus/texturepacks`), after that, go in game and select it under settings, restart the game and 
the texture pack should be enabled.

## Creating a Texture Pack
To create a texture pack, go into the `texturepacks` and create a new folder, name it whatever you want, this
will be the folder containing your texture pack.

Next, create a text file inside the folder and name it `texturepack.txt`, this is metadata for your texture pack,
containing information about the pack, such as the name, author and pack version. To make it easier, you can just copy 
the following template and fill in the information:
```txt
name=<TEXTURE PACK NAME>
author=<NAME OF AUTHOR>
pack-version=1
```
* `name` is the name of your texture pack, this will be displayed in game in the texture pack dropdown. Due to how
the dropdown works, it's recommended to keep the name short. **This field is required.**
* `author` is the author of the texture pack, as of right now (1.2.0), this isn't actually used in game, but will be
added in the future. **This field is optional.**
* `pack-version` is the version the texture pack is made for, this is used to check if the texture pack is compatible
with the current version of Idle Plus. As of right now, the version is `1`, and will be updated when the texture pack
system is updated with new features or changes. **This field is required.**

Now that you have the metadata file, you can start adding textures to the texture pack, currently there are two types
of textures you can replace, items and combat enemies, and more will be added in the future.

An example texture pack can be downloaded from release [v1.2.0](https://github.com/Uraxys/IdlePlus/releases/tag/v1.2.0)
(the file called `example-texture-pack.zip`), or it can be viewed on GitHub [here](https://github.com/Uraxys/IdlePlus/tree/v1.2.0/ExampleTexturePack).

> [!WARNING]
> Textures larger than 2048x2048 aren't supported and won't be loaded.

### Item Textures
To replace an item texture, create a folder inside your texture pack called `items`, then place the item textures
you want to use inside the `items` folder. The textures must be in the `.png` format, and the name of the texture must 
be the same as the internal item name of the item you want to replace.

For example, if you want to replace the Refined Gemstone texture, you would create a texture called `refined_gemstone.png`
and place it inside the `items` folder. The result should be `<YOUR TEXTURE PACK>/items/refined_gemstone.png`.

> [!TIP]
> You can find the internal item name of an item by enabling the `Display the internal item name instead of the display name` setting in the Idle Plus tab.

### Combat Enemy Textures
To replace an enemy texture, create a folder inside your texture pack called `tasks`, inside that create another folder
called `combat`, this will be your combat texture folder. Now it's time to find the enemy you want to replace, for this 
example we'll replace the Zombie.

Next we'll need to create a folder for the "category" the enemy is in (basically the zone), in this case it's the
Haunted Graveyard, so create a folder called `haunted_graveyard`. Inside the `haunted_graveyard` folder, place your
enemy texture, it must be in the `.png` format, and the name of the texture must be the same as the internal task name,
in our case that's `zombie.png`.

If you want to replace the Ghost (also in the Haunted Graveyard), you would create a texture called `ghost.png` and
place it inside the `haunted_graveyard` folder, same as the Zombie, as they are both in the Haunted Graveyard zone.

The result should be `<YOUR TEXTURE PACK>/tasks/combat/haunted_graveyard/zombie.png`.

> [!TIP]
> Due to how the game handles combat texture, it's recommend to keep the texture size the same on each axis, meaning
> the width should match the height, if it doesn't, the texture will be stretched and look weird. The recommended size
> is 256x256, but there is nothing stopping you from going all the way up to 2048x2048.

> [!TIP]
> You can find a list of internal combat task names and their zone by checking out [this](https://github.com/Uraxys/IdlePlus/blob/master/ExampleTexturePack/tasks/combat/info.txt) file.