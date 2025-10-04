# Privileges

Every player has `default` permissions by default. If an admin needs permission they can use `/privileges` to gain `*` privileges for 15 minutes.
This is indicated by the `[super]` prefix.

* `/privileges` grants/revokes privileges to/from self for 15 minutes.
* `/privileges [player]` grants/revokes privileges to/from `[player]` for 15 minutes.
* `/privileges [player] [time]` grants/revokes privileges to/from `[player]` for `[time]` minute/s.

> [!NOTE]
> You can only take privileges from yourself and players **you** granted permission. 
> Example: _AdminA_ grants privileges to _UserA_, _UserA_ cannot revoke privileges from _AdminA_ because _UserA_ did not grant privileges to _AdminA_