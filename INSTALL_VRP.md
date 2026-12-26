# rgarage_neons — Installation on vRP

Also covers **Creative Network** and **Creative V5** — set `Config.Framework` to
`"creative_network"` or `"creative_v5"`, everything else is identical.

---

## 1. Dependencies

Start these **before** `rgarage_neons` in `server.cfg`:

- `vrp`
- `oxmysql`
- `ox_lib` (notifications)

```cfg
ensure vrp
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
Config.Framework = "vrp"
Config.Language  = "pt_br"     -- "en", "pt_br", "es"
```

## 4. fxmanifest.lua — required for vRP

This line must be **uncommented** in `shared_scripts`:

```lua
'@vrp/lib/utils.lua'
```

Without it the bridge cannot reach vRP and the panel never opens.

> **Linux is case sensitive.** Some builds ship `lib/Utils.lua` with a capital U. Check
> the real filename in your `vrp/lib/` folder and match it exactly.

## 5. Command and permissions

```lua
Config.Commands = {
    enabled = true,
    name    = "neons",      -- /neons
    groups  = {}            -- empty = anyone can use
}
```

On vRP the key is a group or permission name, spelled exactly as in your `Groups.lua`:

```lua
groups = { ["Mechanic"] = 0, ["Admin"] = 0 }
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

Add `painelrgb` to your itemlist, and fire this from its use handler on the server:

```lua
TriggerClientEvent("rgarage_neons:useItem", source)
```

> The item itself is the restriction — it does **not** go through the group check. The
> `groups` list only gates the command.

## 7. Notifications

```lua
Config.Notify = {
    enabled = true,
    type    = "ryu",
}
```

`"ryu"` fires `ryu_hud:notification`. Use `"ox_lib"` for ox_lib, or `"custom"` with your own `CustomFunction`.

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
`Config.Framework` is not `"vrp"`, or `@vrp/lib/utils.lua` is still commented in the fxmanifest. The panel also only opens from the **driver's seat**.

**Permission always denied**
The key in `groups` is not a real group or permission on your base. Case matters.

**Settings are not saved**
`oxmysql` has to start before the resource. The table is created automatically — check
the server console on first start for the creation message.

**The UI looks unstyled**
The interface loads its fonts and icons from a CDN, so the client needs internet access.
