# AlonsoRFTBAPI
AlonsoRFTBAPI can be used to make some checks.\
API hasn't been tested, so expect bugs. If any, report them.
## `com.alonsoaliaga.alonsorftb.api.AlonsoRFTBAPI`
## Available methods
### `boolean isLoaded(@Nonnull UUID uuid)`
+ Returns if player is loaded.
### `boolean isLoaded(@Nonnull Player player)`
+ Returns if player is loaded.

## Available events
### `AlonsoRFTBPlayerRegisterEvent`
+ Called when player is registered in database.
### `AlonsoRFTBArenaReadyEvent`
+ Called when arena is ready.
### `AlonsoRFTBChangeGameStateEvent`
+ Called when arena changes state.
### `AlonsoRFTBGameStartEvent`
+ Called when arena starts.
### `AlonsoRFTBGameEndEvent`
+ Called when game ends.
### `AlonsoRFTBJoinArenaEvent`
+ Called when player joins arena.
### `AlonsoRFTBLeaveArenaEvent`
+ Called when player leaves the arena.
### `AlonsoRFTBPlayerMountPlayerEvent`
+ Called when player mounts another player.
### `AlonsoRFTBPlayerDismountPlayerEvent`
+ Called when player unmounts a player.
### `AlonsoRFTBTeamReleaseEvent`
+ Called when a team is released (BEAST or RUNNER).
### `AlonsoRFTBSpectateArenaEvent`
+ Called when a player starts spectating an arena. (Do not rely on it)