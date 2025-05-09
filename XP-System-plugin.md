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
plugin = xp_system_plugin
```
- Registers plugin with EXILED's core system

---

### 3. Core Functions

#### 3.1. Level Retrieval
```lua
function get_level(player)
    return saver.get(player.get_user_id())
end
```

#### 3.2. Level Update
```lua
function update_level(player, level)
    saver.set(player.get_user_id(), level)
    show_level(player, level)
end
```
1. Saves level to persistent storage  
2. Updates visual display

#### 3.3. Visual Display
```lua
function show_level(player, level)
    player.rank = "Level | " + (string) level
end
```
- **Format**: "Level | X" in player's badge  
- **Type Cast**: Explicit string conversion

---

### 4. Event Handlers

#### 4.1. Player Join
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

#### 4.2. Player Death
```lua
function add_level_on_died(player, attacker)
    if attacker is none then
        return
    end
    
    level = get_level(attacker)
    update_level(attacker, level + 1)
end
```

### 5. Lifecycle Management

#### 5.1. Plugin Activation
```lua
function initialize_on_enabled()
    on_verified.subscribe(set_level_on_verified)
    on_died.subscribe(add_level_on_died)
end
```

#### 5.2. Plugin Deactivation
```lua
function deinitialize_on_disabled()
    on_verified.unsubscribe(set_level_on_verified)
    on_died.unsubscribe(add_level_on_died)
    
    plugin.on_enabled.unsubscribe(initialize_on_enabled)
    plugin.on_disabled.unsubscribe(deinitialize_on_disabled)
end
```

#### 5.3. Event Registration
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
                    └── (Auto-created) 
                        └── xp_data.yml  # Player levels
```

## Total code

```lua
saver = create saver
saver.filepath = get_data_directory(xp_system_plugin)

plugin = xp_system_plugin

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
    update_level(attacker, level + 1)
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