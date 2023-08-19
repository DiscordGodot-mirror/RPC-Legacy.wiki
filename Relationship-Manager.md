UNDER CONSTRUCTION
# Variables

### relationship
Type: `Dictionary`
| Key | Type | Description |
| --- | --- | --- |
| "type" | String | <details><summary>The type of relationship the current user has with the given user. These are:</summary> `"None"` user has no intrinsic relationship<br>`"Friend"` user is a friend<br>`"Blocked"` user is blocked<br>`"PendingIncoming"` user has a pending incoming friend request to connected user<br>`"PendingOutgoing"` current user has a pending outgoing friend request to user<br>`"Implicit"` user is not friends, but interacts with current user often (frequency + recency)<br>`"NotAvailable"` relationship is unknown<br></details>  |
| "user" | Dictionary | https://github.com/vaporvee/discord-sdk-godot/wiki/Users#get-current-user |
| "presence" | Dictionary | Will be described below. |

### presence
Type: `Dictionary`
| Name | Type | Description |
| --- | --- | --- |
| "status" | String | <details><summary>The user status:</summary>`"Offline"`<br>`"Online"`<br>`"Idle"`<br>`"DoNotDisturb"`<br>`"NotAvailable"`<br>
| "activity" | Dictionary | All [activity](https://github.com/vaporvee/discord-sdk-godot/wiki/Activities) values and the `"name"` of the activity |
</details> |