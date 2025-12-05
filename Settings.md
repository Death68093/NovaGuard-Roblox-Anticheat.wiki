# NovaGuard Configuration Guide

# **1. Config Basics**

NovaGuard’s configuration is stored in a single Lua table called `Config`. Each entry uses one of four value types:

### **Boolean (true/false)**

Used to toggle checks on or off.

```lua
Config.CheckSpeed = true
```

### **Number**

Values representing limits, thresholds, or timing.

```lua
Config.MaxSpeed = 16
```

### **String**

Text values. Strings must always use quotes.

```lua
Config.LogPrefix = "[NovaGuard]"
```

### **Table/Object**

Used for lists or structured settings.

```lua
Config.Admins = {
    123456789,
    987654321
}
```

---

# **2. Editing Settings**

Most options can be changed freely as long as the **value type stays the same**.

Example disabling a check:

```lua
Config.CheckSpeed = false
```

Do **not** turn numbers into strings or booleans into numbers.

---

# **3. Thresholds**

Thresholds determine how sensitive NovaGuard is. Adjust with caution.

* Lower values = triggers earlier (more strict)
* Higher values = triggers later (more lenient)

Example:

```lua
Config.MaxSpeed = 8   -- More strict
Config.MaxSpeed = 20  -- More lenient
```

Incorrect threshold values can produce false positives.

---

# **4. Admins & Whitelists**

## Whitelisted Users

Whitelisted players can be ignored completely, or only for specific checks.

Example:

```lua
Config.WhitelistedUserIds = {
    [123456789] = {
        Reason = "Owner"
    },
    [987654321] = {
        Reason = "Trusted",
        checks = { "CheckSpeed", "CheckJump", "CheckForFly" }
    }
}
```

Leaving out the `checks` list whitelists them from **all** checks.

## Admins

Admins have access to the NovaGuard admin panel.

```lua
Config.Admins = {
    123456789,
    987654321
}
```

Admin UI keybind:

```lua
Config.AdminKeybind = Enum.KeyCode.Z
```

---

# **5. Punishments**

Automatic punishment settings:

```lua
Config.AutoKick = true
```
If enabled, the player is automatically kicked upon a failed check.


```lua
Config.FailEvent = true
```
If enabled, a special server-side **bindable** event will be executed to allow you to run custom code!

Use this code block wherever you want to listen for the event!

```lua
local fail = game.ReplicatedStorage.NG_Remotes.fail

fail.Event:Connect(function(player, reason)
    -- Run your Code here...
end)

```

---

# **6. Logging**

Controls what logs look like.

```lua
Config.LogPrefix = "[NovaGuard]"
```

You may change the prefix, but keep it a string.

---

# **7. Misc Settings**

Other global options:

### Watermark

```lua
Config.ShowWaterMark = true
```

Shows the "Protected By: NovaGuard" watermark.

### Gravity Settings

```lua
Config.UseServerGravity = true
Config.DefaultGravity = 196.2
```

Used to detect altered client gravity values.

---

# **8. Full Config Reference**

```lua
-- Config for NovaGuard

local Config = {}

Config.CheckInterval = 5 -- How often to run checks (seconds)
Config.CheckTimeout = 3 -- Timeout if client fails to respond

-- Thresholds
Config.MaxSpeed = 16
Config.SpeedBuffer = 1.1
Config.MaxJumpHeight = 7.2
Config.MaxJumpPower = 50
Config.CheckCooldown = 5
Config.MinFOV = 70
Config.MaxFOV = 70
Config.MinGravity = 196.2
Config.MaxGravity = 196.2
Config.UseServerGravity = true
Config.DefaultGravity = 196.2

-- Checks
guards
Config.CheckHumanoid = true
Config.CheckSpeed = true
Config.CheckJump = true
Config.CheckCoreGui = true
Config.CheckPlayerGui = true
Config.CheckForLocalScript = true
Config.CheckForTP = true
Config.CheckForFly = true
Config.CheckForFOV = true
Config.CheckForGravity = true
Config.CheckForInfiniteJump = true
Config.CheckForNoclip = true
Config.CheckForSpider = true
Config.CheckForPlatform = true

-- Check settings
Config.CheckFlyState = true

-- Whitelist
Config.WhitelistedUserIds = {}

-- Admins
Config.Admins = {}

-- Punishments
Config.AutoKick = true

-- Logging
Config.LogPrefix = "[NovaGuard]"

-- Misc
Config.ShowWaterMark = true
Config.AdminKeybind = Enum.KeyCode.Z

return Config
```