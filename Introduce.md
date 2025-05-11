# EXILED MPL API Library Documentation

## Framework Overview
This library provides a interface for creating plugins for SCP: Secret Laboratory servers using the EXILED framework.  
Key architectural features:
- **Event-Driven Model** - React to in-game events
- **Scriptable Logic** - Write plugins in MPL
- **Persistent Storage** - Built-in data saving system
- **Core Integration** - Access to server base functions

## Core API Structure

### 1. Saver Module (Data Storage)
```lua
saver = create_saver()
saver.filepath = get_data_directory()

saver.get(uid) 
saver.set(uid, data)
saver.delete(uid)
```

### 2. Config
```lua
type plugin_config
    ...
end

config = create plugin_config
if get_config(plugin, config) is none then
    config.(...) = ...

    load_config(plugin, config)
end
```

### 3. Event system
```lua
function welcome_message_on_verified(player)
   player.broadcast("Welcome!")
end

on_verified.subscribe(welcome_message_on_verified)
```

### 4. Plugin lifecycle

```lua
function welcome_message_on_verified(player)
   player.broadcast("Welcome!")
end

function initialize_on_enabled()
    on_verified.subscribe(welcome_message_on_verified)
end

function deinitialize_on_disabled()
    on_verified.unsubscribe(welcome_message_on_verified)

    plugin.on_enabled.unsubscribe(initialize_on_enabled)
    plugin.on_disabled.unsubscribe(deinitialize_on_disabled)
end

plugin.on_enabled.subscribe(initialize_on_enabled)
plugin.on_disabled.subscribe(deinitialize_on_disabled)
```