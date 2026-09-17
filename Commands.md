# AvA Anti-Cheat Commands!

The main admin command is `/ac`. You need the `ava.admin` permission to use it.

Use these commands to control the anti-cheat, inspect players, and reload config without restarting the server.

## Quick list

- `/ac status`  
  Shows whether the anti-cheat is active, the current mode, version, hardware profile, active checks, and update status.

- `/ac start <1|2|3|4>`  
  Turns the anti-cheat on with a preset mode.
  - `1` = all checks
  - `2` = flight / movement checks
  - `3` = PvP checks
  - `4` = chat spam checks

- `/ac stop`  
  Temporarily disables the anti-cheat.

- `/ac perf <high|light|auto>`  
  Changes the performance profile for the plugin.
  - `high` = strict math / max performance
  - `light` = optimized light mode
  - `auto` = automatic detection

- `/ac mods <player>`  
  Lists plugin channels the player is listening to. This can help identify fake clients or modded clients.

- `/ac info <player> <true|false>`  
  Shows detailed player info, including UUID, platform, client brand, ping, and listening channels.  
  Add `true` to also show permissions.

- `/ac debug`  
  Toggles debug logging in the console.

- `/ac kick <player> [reason]`  
  Kicks a player and optionally gives a reason.

- `/ac checkop <player>`  
  Checks whether the target player is an operator.

- `/ac reload`  
  Reloads the plugin config after edits.

## Example usage

```text
/ac status
/ac start 2
/ac stop
/ac info Notch true
/ac kick Steve Cheating
/ac reload
```
## Notes
* Only staff with ava.admin can use the /ac commands.
* /secretdisable is a hidden testing command for admins and is meant for temporary testing only.
* If a command is used incorrectly, the plugin will print the proper syntax in chat.

## Permission 
```
ava.admin
```
This permission is required for all `/ac` admin commands.