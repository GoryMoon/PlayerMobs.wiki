You can add a resource pack to add/override skin textures of the player mobs/capes and elytras.

The files must be in the `player_mobs` namespace and be in one of three folders, `skins`/`capes`/`elytra`.

## Skins
To set a custom texture add a file with the player's name in **lowercase** ending with `.png`, like `gory_moon.png`.

These files need to be in a 1:1 aspect ratio, like 64x64, not the legacy 64x32 format.

Examples can be found here: [Default template](http://assets.mojang.com/SkinTemplates/4px_reference.png) [Slim template](http://assets.mojang.com/SkinTemplates/3px_reference.png)

The account or the UUID determines the model used. Make sure you match the skin design to the model the player is using.

## Capes
Adding a texture either overrides or gives the mob a cape with that texture.

Adding a cape texture also enables the same texture for elytras by default.

#### To disable
Add a file with the player's name in **lowercase** ending with `.txt`, like `gory_moon.txt`.

#### To set a custom texture
Add a file with the player's name in **lowercase** ending with `.png`, like `gory_moon.png`.

## Elytra
Giving a player mod an elytra doesn't have any other effect than cosmetics, as the mobs can't use it.
But you can still customize the looks with it, either disabling the texture from the cape or adding a different custom look.

#### To disable
Add a file with the player's name in **lowercase** ending with `.txt`, like `gory_moon.txt`.

#### To set a custom texture
Add a file with the player's name in **lowercase** ending with `.png`, like `gory_moon.png`.
This uses the same file as the capes for the texture.


## Example of resource pack structure:
```
<Resource Pack>/
├─ assets/
│  ├─ player_mobs/
│  │  ├─ skins/
│  │  │  ├─ player_name.png
│  │  │  ├─ other_player.png
│  │  ├─ capes/
│  │  │  ├─ player_name.png
│  │  │  ├─ other_player.txt
│  │  ├─ elytra/
│  │  │  ├─ player_name.txt
│  │  │  ├─ other_player.png
```