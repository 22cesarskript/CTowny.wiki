# 📜 CTowny Commands
### Town Commands
Base Command: `/town`
| Subcommand | Usage | Description | Permission |
| :--- | :--- | :--- | :--- |
| **create** | `/town create <name>` | Creates a new town. | Member |
| **invite** | `/town invite <player>` | Invites a player to your town. | Assistant+ |
| **join** | `/town join <town>` | Joins a town you have been invited to. | None |
| **claim** | `/town claim` | Claims the chunk you are standing in (Cost: 1 Iron Nugget). | Assistant+ |
| **unclaim** | `/town unclaim` | Unclaims the chunk you are standing in. | Assistant+ |
| **setspawn** | `/town setspawn` | Sets the town spawn point. | Mayor |
| **spawn** | `/town spawn` | Teleports to your town's spawn. | Member |
| **list** | `/town list [type]` | Lists all towns. Sort by `balance`, `kills`, or default (name). | None |
| **info** | `/town info` | Shows details about your town. | None |
| **togglepvp**| `/town togglepvp` | Toggles PVP in your town. | Mayor |
| **outpost** | `/town outpost <add/remove/tp/list>` | Manage town outposts. | Mayor |
| **rename** | `/town rename <new_name>` | Renames the town. | Mayor |
| **district** | `/town district <type>` | Sets the district type of the current chunk. | Mayor |
| **bank** | `/town bank <deposit/withdraw> <amount>` | Deposit or withdraw money from town bank. | Member (Deposit), Mayor (Withdraw) |
| **minimap** | `/town minimap` | Toggles the HUD minimap. | None |
### Nation Commands
Base Command: `/nation`
| Subcommand | Usage | Description | Permission |
| :--- | :--- | :--- | :--- |
| **create** | `/nation create <name>` | Creates a new nation (Must be a Town Mayor). | Mayor |
| **invite** | `/nation invite <town>` | Invites a town to your nation. | Nation Leader |
| **join** | `/nation join <nation>` | Joins a nation you have been invited to. | Mayor |
### Admin Commands
Base Command: `/townadmin` (Requires `ctowny.admin`)
| Subcommand | Usage | Description |
| :--- | :--- | :--- |
| **war** | `/townadmin war <start/stop>` | Manually starts or stops a war event. |
| **reload** | `/townadmin reload` | Reloads the plugin configuration. |