# rgarage_neons — Installation on ESX

Covers both the **ESX built-in inventory** and **ox_inventory**.

---

## 1. Dependencies

Start these **before** `rgarage_neons` in `server.cfg`:

- `es_extended`
- `oxmysql`
- `ox_lib` (notifications)

```cfg
ensure es_extended
ensure oxmysql
ensure ox_lib
ensure rgarage_neons
```

The server also needs **OneSync** enabled and **GTA game build 1604 or newer**:

```cfg
set sv_enforceGameBuild 1604
```

A newer build than this one is fine: keep yours.

## 2. Database

**Nothing to run.** The `rgarage_neons` table is created on first start, and older
installs are migrated automatically. The `.sql` file in the resource is reference only.

## 3. config.lua

```lua
Config.Framework = "esx"
Config.Language  = "en"     -- "en", "pt_br", "es"
```

## 4. fxmanifest.lua — required on ESX

This line must stay **commented out** in `shared_scripts`:

```lua
-- '@vrp/lib/utils.lua'
```

There is no `vrp` resource on your server, so the path is invalid and the resource will
not start. It ships commented by default.

## 5. Command and permissions

```lua
Config.Commands = {
    enabled = true,
    name    = "neons",      -- /neons
    groups  = {}            -- empty = anyone can use
}
```

On ESX the key is matched against the permission group (`getGroup()`) **or** the job name — either one passing is enough:

```lua
groups = { ["mechanic"] = 0, ["admin"] = 0 }
```

Permission is validated **on the server**. An ACE `admin` always passes, whatever the
framework.

There is also a preset cycle key, default **O**, rebindable by the player in FiveM's
own key settings. It walks preset 1 through 4 and then all off, without opening the menu.

The key ships **off**. Each player turns it on in the panel (Presets tab), and the
choice is remembered for that player. `Config.Hotkey.defaultEnabled = true` makes it
start on; `Config.Hotkey.enabled = false` removes it, panel option included.

## 6. The item (optional)

The panel can be opened by an inventory item instead of the command. Suggested name:
`painelrgb`.

### ox_inventory

In `ox_inventory/data/items.lua`:

```lua
['painelrgb'] = {
    label = 'RGB Control Panel',
    weight = 500,
    stack = false,
    close = true,
    description = 'Control the neons and headlights of your vehicle',
    client = { export = 'rgarage_neons.OpenMenu' }
},
```

That is all — the export already exists.

### ESX built-in inventory

Add `painelrgb` to your `items` table, then in your own server file:

```lua
ESX = exports['es_extended']:getSharedObject()

ESX.RegisterUsableItem('painelrgb', function(src)
    TriggerClientEvent("rgarage_neons:useItem", src)
end)
```

> The item itself is the restriction — it does **not** go through the group check. The
> `groups` list only gates the command.

## 7. Notifications

```lua
Config.Notify = {
    enabled = true,
    type    = "ox_lib",
}
```

`"ox_lib"` is the right default on ESX. Use `"custom"` to call `esx:showNotification` instead.

To plug your own in from another resource, at runtime:

```lua
exports['rgarage_neons']:Notify(function(nType, message, duration)
    -- your notification here
end)
```

## 8. Panel size and camera

```lua
Config.Panel = {
    Layout      = "wide",   -- "wide" (large, with the live car) | "compact"
    AllowSwitch = true,     -- each player may switch between the two
    AutoCamera  = true,     -- the camera comes on with the large panel
}
Config.Camera = { AutoRotate = true, RotateSpeed = 12.0, ResumeAfter = 3.0, Collision = true }
```

---

## Troubleshooting

**The panel does not open**
`@vrp/lib/utils.lua` is still active in the fxmanifest — it must be commented out on ESX. The panel also only opens from the **driver's seat**.

**Permission always denied**
The key has to be the job name or the permission group, spelled as your server returns it.

**Settings are not saved**
`oxmysql` has to start before the resource. The table is created automatically — check
the server console on first start for the creation message.

**The UI looks unstyled**
The interface loads its fonts and icons from a CDN, so the client needs internet access.
