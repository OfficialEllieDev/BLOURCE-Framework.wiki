# OVERVIEW

In order to use the Blource framework, you must use the function `require()` and use `game:GetService("ReplicatedStorage").Blource_Main`

As for example:
```lua
local BLOURCE = game:GetService("ReplicatedStorage").BlourceMain()
```

This allows the script to use all functions inside the Blource_Main module.


The Blource_Main module contains a table that contains most of the game data, such as where the game resources are stored (`BLOURCE.GameResources`), the PlayerData table (`BLOURCE.PlayerData`, where all non-permanent data for the player are stored in, such as the currently used save module).

Opening the Blource_Main module shows this table:

```lua
local blource = {
	PlayerData = {
		Player = game.Players.LocalPlayer,
		Health = 100,
		Armor = 0,
		Inventory = {},
		CurrentWeapon = "",
		CanRun = false,
		IsLoaded = false,
		Map = "devtest",
		IsRunning = false,
		Language = "english";
		NewCharacterControllerEnabled = false;
		SaveFile = "basesave00"
	};
	WeaponList = {
	};
	GameRessources = game:GetService("ReplicatedStorage").Resources;
	LevelLoadConfig = {
		TextureLessWall = {
			"trigger";
			"dev_collider";
			"ai_node";
			"reverb_node"
		};
		InfoInstances = {
			"Info_PlayerSpawn";
			"Info_env_skybox"
		}
	};
}
```

This is the default config used for AP400 PART 1.

# METHODS

The Blource_Main module is quite complex, and contains many functions.

***

`BLOURCE:PlaySound(<SoundName:string?>,<Type:number?>,<Part:BasePart?>)`

This function allows you to directly play a sound located within `BLOURCE.GameResources.Sounds`. `Type` indicates how the sound will play, `1` will indicate that the sound will have to play globally (`game:GetService("SoundService")`), and `2` will indicate that the sound will be played within the `Part` value. If the sound `SoundName` does not exist at all, it will play the sound `BLOURCE.GameResources.Sounds.vc_error`

This function can also be ran ingame by running the command `playsound` into the devconsole.