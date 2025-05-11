# XP System Plugin Documentation

## Core Code Structure

### 1. Data Persistence Initialization
```lua
saver = create saver
saver.filepath = get_data_directory(xp_system_plugin)
```

---

### 2. Plugin Declaration
```lua
config = create xp_system_config
plugin = xp_system_plugin
```
- Registers plugin with EXILED's core system

---

### 3. Config loader
```lua
type xp_system_config
    level_on_kill: round_number
end

if get_config(plugin, config) is none then
    config.level_on_kill = 1

    load_config(plugin, config)
end
```
---

### 4. Core Functions

#### 4.1. Level Retrieval
```lua
function get_level(player)
    return saver.get(player.get_user_id())
end
```

#### 4.2. Level Update
```lua
function update_level(player, level)
    saver.set(player.get_user_id(), level)
    show_level(player, level)
end
```
1. Saves level to persistent storage  
2. Updates visual display

#### 4.3. Visual Display
```lua
function show_level(player, level)
    player.rank = "Level | " + (string) level
end
```
- **Format**: "Level | X" in player's badge  
- **Type Cast**: Explicit string conversion

---

### 5. Event Handlers

#### 5.1. Player Join
```lua
function set_level_on_verified(player)
    level = saver.get(player.get_user_id())
    
    if not level is none then
        show_level(player, level)
        return
    end
    
    update_level(player, 0)
end
```

#### 5.2. Player Death
```lua
function add_level_on_died(player, attacker)
    if attacker is none then
        return
    end

    level = get_level(attacker)
    update_level(attacker, level + config.level_on_kill)
end
```

### 6. Lifecycle Management

#### 6.1. Plugin Activation
```lua
function initialize_on_enabled()
    on_verified.subscribe(set_level_on_verified)
    on_died.subscribe(add_level_on_died)
end
```

#### 6.2. Plugin Deactivation
```lua
function deinitialize_on_disabled()
    on_verified.unsubscribe(set_level_on_verified)
    on_died.unsubscribe(add_level_on_died)
    
    plugin.on_enabled.unsubscribe(initialize_on_enabled)
    plugin.on_disabled.unsubscribe(deinitialize_on_disabled)
end
```

#### 6.3. Event Registration
```lua
plugin.on_enabled.subscribe(initialize_on_enabled)
plugin.on_disabled.subscribe(deinitialize_on_disabled)
```

---

## File Structure
```
EXILED/
└── Configs/
    └── Plugins/
        └── mpl/
            └── 7777.yml/
                └── scripts/
                    ├── xp_system.mpl  # Plugin code
                    └── data
                        └── xp_system.data # Player levels
                    └── config
                        └── xp_system.config  # Player levels
```

## Total code

```lua
type xp_system_config
    level_on_kill: round_number
end

config = create xp_system_config
plugin = xp_system_plugin

saver = create saver
saver.filepath = get_data_directory(xp_system_plugin)

if get_config(plugin, config) is none then
    config.level_on_kill = 1

    load_config(plugin, config)
end

function get_level(player)
    return saver.get(player.get_user_id())
end

function update_level(player, level)
    saver.set(player.get_user_id(), level)
    show_level(player, level)
end

function show_level(player, level)
    player.rank = "Level | " + (string) level
end

function set_level_on_verified(player)
    level = saver.get(player.get_user_id())

    if not level is none then
        show_level(player, level)

        return
    end

    update_level(player, 0)
end

function add_level_on_died(player, attacker)
    if attacker is none then
        return
    end

    level = get_level(attacker)
    update_level(attacker, level + config.level_on_kill)
end

function initialize_on_enabled()
    on_verified.subscribe(set_level_on_verified)
    on_died.subscribe(add_level_on_died)
end

function deinitialize_on_disabled()
    on_verified.unsubscribe(set_level_on_verified)
    on_died.unsubscribe(add_level_on_died)

    plugin.on_enabled.unsubscribe(initialize_on_enabled)
    plugin.on_disabled.unsubscribe(deinitialize_on_disabled)
end

plugin.on_enabled.subscribe(initialize_on_enabled)
plugin.on_disabled.subscribe(deinitialize_on_disabled)
```