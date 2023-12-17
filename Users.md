> [!NOTE]
> To make anything work in the plugin make sure to run
> ```gdscript
>func _process(_delta):
>     DiscordSDK.run_callbacks()
> ```
> This happens normaly inside the Autoload wich should be automatically added by the plugin. <br>
> Something that does **not get added automatically** is your `app_id`. It is also mandatory to be able to use anything in the plugin.
> ```gdscript
> DiscordSDK.app_id = #<your Application ID>
> ```

# Methods

### Get current user
Fetch information about the currently to the Discord client connected user account.<br>
Note: This doesn't return the proper values when the game is not fully connected to the Discord client. Give it its time!
```gdscript
DiscordSDK.get_current_user()
```

Returns `Dictionary current_user`
| **Key** | Type | Description |
| --- | --- | --- |
| avatar | String | The avatar hash of the Discord user |
| is_bot | bool | If the user is a bot (when does this happen?) |
| discriminator | int | The "#1234" number after the name from a user |
| id | int | The user's unique ID |
| username | String | The Discord username (without discriminator) |
| avatar_url | String | <details><summary>The url of the user's avatar</summary>also returns the correct url for the [default avatar](https://cdn.discordapp.com/embed/avatars/5.png).<br>When `avatar` is empty a url will be generated out of `discriminator % 5`. The user avatars are 512x512px and the default avatars 256x256px </details> |