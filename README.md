
# aerospace_setup

This repository contains my **personalized AeroSpace configuration for macOS**, designed to bring a smooth **Hyprland/i3-style tiling experience** into the macOS environment.  
It includes intelligent window management, workspace switching, floating layouts, and multi-monitor support all fine-tuned to my workflow.


## Global Settings

| Setting | Description |
|----------|--------------|
| `after-startup-command = []` | Run nothing on startup |
| `start-at-login = true` | Start AeroSpace automatically |
| `enable-normalization-flatten-containers = true` | Auto-normalize layout |
| `enable-normalization-opposite-orientation-for-nested-containers = true` | Smart orientation for nested layouts |
| `default-root-container-layout = 'tiles'` | Default layout type |
| `default-root-container-orientation = 'auto'` | Auto-detect monitor orientation |
| `gaps.inner/outer.* = 8` | Creates subtle borders and breathing space |
| `on-focused-monitor-changed = ['move-mouse monitor-lazy-center']` | Auto-center cursor when monitor focus changes |

---

##Main Mode Bindings (`[mode.main.binding]`)

### Focus / Navigation
| Shortcut | Command | Description |
|-----------|----------|-------------|
| ⌘H | `focus left` | Focus window to the left |
| ⌘J | `focus down` | Focus window below |
| ⌘K | `focus up` | Focus window above |
| ⌘L | `focus right` | Focus window to the right |

---

### Move Windows
| Shortcut | Command | Description |
|-----------|----------|-------------|
| ⌘⇧H | `move left` | Move focused window left |
| ⌘⇧J | `move down` | Move focused window down |
| ⌘⇧K | `move up` | Move focused window up |
| ⌘⇧L | `move right` | Move focused window right |

---

### Swap Windows
| Shortcut | Command | Description |
|-----------|----------|-------------|
| ⌘⌥H | `swap left` | Swap with left window |
| ⌘⌥J | `swap down` | Swap with below window |
| ⌘⌥K | `swap up` | Swap with above window |
| ⌘⌥L | `swap right` | Swap with right window |

---

### Resize Windows
| Shortcut | Command | Description |
|-----------|----------|-------------|
| ⌘⌃← | `resize smart -100` | Shrink width |
| ⌘⌃→ | `resize smart +100` | Expand width |
| ⌘⌃↑ | `resize smart +100` | Expand height |
| ⌘⌃↓ | `resize smart -100` | Shrink height |

---

### Layout Control
| Shortcut | Command | Description |
|-----------|----------|-------------|
| ⌘⏎ | `layout tiles horizontal vertical` | Toggle layout orientation |
| ⌘⌥T | `layout floating tiling` | Toggle floating/tiling mode |

---

### Workspace Management
| Shortcut | Command | Description |
|-----------|----------|-------------|
| ⌘1–9 | `workspace N` | Switch to workspace N |
| ⌘⇧1–9 | `move-node-to-workspace N` | Move window to workspace N |

---

### Multi-Monitor Management
| Shortcut | Command | Description |
|-----------|----------|-------------|
| ⌘⌥← | `focus-monitor prev` | Focus previous monitor |
| ⌘⌥→ | `focus-monitor next` | Focus next monitor |
| ⌘⌃⇧← | `move-node-to-monitor --wrap-around prev` | Move window to previous monitor |
| ⌘⌃⇧→ | `move-node-to-monitor --wrap-around next` | Move window to next monitor |

---

### Window & Layout Actions
| Shortcut | Command | Description |
|-----------|----------|-------------|
| ⌘⇧F | `macos-native-fullscreen` | macOS native fullscreen |
| ⌘M | `macos-native-minimize` | Minimize window to Dock |
| ⌘Q | `close` | Close focused window |
| ⌘R | `reload-config` | Reload configuration file |
| ⌘P | `flatten-workspace-tree` | Normalize all windows in layout |

---

### Window Cycling
| Shortcut | Command | Description |
|-----------|----------|-------------|
| ⌘⇥ | `focus dfs-next` | Cycle forward through windows |
| ⌘⇧⇥ | `focus dfs-prev` | Cycle backward through windows |

---

## Service Mode Bindings (`[mode.service.binding]`)

| Shortcut | Command | Description |
|-----------|----------|-------------|
| Esc | `['reload-config', 'mode main']` | Reload config & exit service mode |
| R | `['flatten-workspace-tree', 'mode main']` | Reset layout |
| F | `['layout floating tiling', 'mode main']` | Toggle floating mode |
| Backspace | `['close-all-windows-but-current', 'mode main']` | Close all except focused |
| ⌥⇧H/J/K/L | `['join-with direction', 'mode main']` | Merge container in given direction |
| ↓ | `volume down` | Decrease volume |
| ↑ | `volume up` | Increase volume |
| ⇧↓ | `['volume set 0', 'mode main']` | Mute volume |

---

## Window Rules (`[[on-window-detected]]`)

| App | Behavior |
|------|-----------|
| `com.apple.systempreferences` | Floats automatically |
| `com.apple.Preview` | Floats automatically |
| `com.apple.AppStore` | Floats automatically |
| All others | Tile automatically |
