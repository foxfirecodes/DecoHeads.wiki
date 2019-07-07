# Commands

## User

All user commands require the `decoheads.use` permission.

### `/decoheads`
> Aliased to `/dh`. The user command for DecoHeads. Opens the category selector if no arguments are supplied.

### `/decoheads <page #>`
> Opens the heads menu to a specific page. *(deprecated)*

### `/decoheads search|find <query>`
> Searches for a specific head based on name.

### `/decoheads get <username>`
Permission: `decoheads.use.custom`
> Gets the head of the player with the given username.

## Admin

All admin commands require the `decoheads.admin` permission.

### `/decoheadsadmin`
Permission: `decoheads.admin`
> Aliased to `/dha`. The admin command for DecoHeads.

### `/decoheadsadmin reload`
Permission: `decoheads.admin.reload`
> Reloads the DecoHeads config files.

### `/decoheadsadmin settings`
Permission: `decoheads.admin.settings`
> Opens the settings editor GUI.

### `/decoheadsadmin editor`
Permission: `decoheads.admin.editor`
> Opens the head editor GUI.

### `/decoheadsadmin add <name> <category> [cost]`
Permission: `decoheads.admin.add`
> Adds the head you're currently holding in your hand as a custom head in the given category, with the optional given cost.

> **Warning:** if this command fails, it may be because the server has yet to cache the skin of the skull. An easy way to fix this is to place the head on the ground, toss out the item in your hand, and then pick it up again.

### `/decoheadsadmin remove <name>`
Permission: `decoheads.admin.remove`
> Removes the head with the given name from DecoHeads.

### `/decoheadsadmin disable <name>`
Permission: `decoheads.admin.disable`
> Disables the head with the given name from being purchased or obtained.

### `/decoheadsadmin enable <name>`
Permission: `decoheads.admin.enable`
> Allows the head with the given name to be purchased or obtained again.

# Permissions

## `decoheads.category.<name>`
> Gives you access to a certain category. Category names are: `food`, `tech`, `letters`, `mini-blocks`, `household-items`, `colors`, `mobs`, `characters`, `pokemon`, `flags`, `emoji`, `misc`.

## `decoheads.head.<name>`
> Gives you access to a certain head. The permission is the name of the head in all lower case, with all spaces and special characters replaced with `-`.

## `decoheads.free.<name>`
> Allows you to get the head with the given name for free. The permission is the name of the head in all lower case, with all spaces and special characters replaced with `-`. (Same as above)
