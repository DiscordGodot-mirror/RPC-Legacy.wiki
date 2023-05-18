# Methods 
### Reload
After setting any variables you have to reload the SDK with this method
```gdscript
discord_sdk.reload()
```
### Clear
Disables the Activity comepletely and clears any discord_sdk related variables.
```gdscript
discord_sdk.clear()
```
## Register game
### Register Steam
Registers your game's Steam app id for the protocol `steam://run-game-id/<id>` when you are shipping your game on steam. Used when Discord wants to launch your game or to push the Discord overlay to your game.
```gdscript
discord_sdk.register_steam(1938123)
```
Requires a steamID `int` value
### Register command
Registers your game's launch command. Used when Discord wants to launch your game or to push the Discord overlay to your game. Only really makes sense when the command works on the given OS
```gdscript
discord_sdk.register_command("my-awesome-game://run --full-screen")
```
Requires a launch command `String` value