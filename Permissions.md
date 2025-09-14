# 🔒 Permissions

This is a list of permission nodes that may be used to limit features to a specific player or groups of players.

> [!TIP]
> The use of a permission plugin like [LuckPerms](https://luckperms.net/) is recommended.

## Admin Permissions

| Node                 | Default | Description |
| -------------------- | ------- | ----------- |
| `ecs.admin`          | `op`    | Parent node to control other admin permissions.           |
| `ecs.admin.create`   | `op`    | Controls access to create admin shop with infinite stock. |
| `ecs.admin.remove`   | `op`    | Controls access to remove others shops.                   |
| `ecs.admin.reload`   | `op`    | Controls access to reload plugin configuration.           |
| `ecs.admin.view`     | `op`    | Controls access to view shop stock as admin.              |
| `ecs.admin.transfer` | `op`    | Controls access to transfer ownership of a shop.          |
| `ecs.version.notify` | `op`    | Controls access to plugin update notifications.           |


## Command Permissions

| Node               | Default | Description                                            |
| ------------------ | ------- | ------------------------------------------------------ |
| `ecs.checkprofits` | `op`    | Controls access to the `/checkprofits [<page>]` command. |


## Limit Permissions

These are permission nodes used to control limits for a user or group of users.

> [!NOTE]
> `<N>` is an integer representing the limit value.
> 
> `<W>` represents the name of a specific world.

| Node                                    | Description |
| --------------------------------------- | ----------- |
| `ecs.shops.hologram.messages.limit.<N>` | Limit the number of custom holograms a player may have at the same time (`N`).        |
| `ecs.shops.hologram.messages.lines.<N>` | Limit the number of hologram lines (`N`). Must be 1-4. The default value is 1.       |
| `ecs.shops.limit.<N>`                   | Limit the maximum number of shops (`N`) a player may have.                           |
| `ecs.shops.limit.<W>.<N>`               | Limit the maximum number of shops (`N`) a player may have in a specific world (`W`). |
