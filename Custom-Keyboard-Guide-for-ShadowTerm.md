# Custom Keyboard Guide for ShadowTerm

This guide explains how to use escape sequences and special keys in ShadowTerm's customizable keyboard feature.

## Table of Contents
- [Overview](#overview)
- [Key Types](#key-types)
- [Escape Sequences](#escape-sequences)
- [Common Use Cases](#common-use-cases)
- [Tips & Tricks](#tips--tricks)

## Overview

ShadowTerm's custom keyboard allows you to add personalized keys for:
- Frequently used text
- Escape sequences for terminal control
- Snippets with complex commands
- Modifier keys (Ctrl, Alt, Shift)
- Special terminal commands

### Keyboard Emulation Feature

As of the latest update, each snippet and custom key can be configured to either:
- **Emulate Keyboard** (default): Types character-by-character, allowing backspace editing
- **Instant Send**: Sends all text at once for faster execution (cannot be edited with backspace)

## Key Types

When adding a custom key, you can choose from the following types:

### 1. Text Keys
Simple text that gets inserted at the cursor position.
- **Example**: `ls -la`, `cd ..`, `git status`
- **Use Case**: Common commands you type frequently

### 2. Escape Sequence Keys
Special control sequences for terminal operations. Must be Base64 encoded.
- **Format**: Base64 encoded string
- **Use Case**: Arrow keys, function keys, special terminal controls

### 3. Snippet Keys
Links to saved command snippets that can contain multiple lines.
- **Use Case**: Complex multi-line scripts or command sequences

### 4. Modifier Keys
Keys that modify the next key pressed (Ctrl, Alt, Shift).
- **Behavior**: Stays active until a non-modifier key is pressed

### 5. Command Keys
Special terminal commands.
- **Options**: `clear`, `enter`, `backspace`

## Escape Sequences

### How to Use Escape Sequences

Escape sequences must be Base64 encoded when added to custom keys. Here's a reference table:

| Key | Escape Sequence | Base64 Encoded | Description |
|-----|----------------|----------------|-------------|
| **Arrow Keys** ||||
| Up Arrow | `ESC[A` | `G1tB` | Move cursor up |
| Down Arrow | `ESC[B` | `G1tC` | Move cursor down |
| Left Arrow | `ESC[D` | `G1tE` | Move cursor left |
| Right Arrow | `ESC[C` | `G1tD` | Move cursor right |
| **Function Keys** ||||
| F1 | `ESCOP` | `G09Q` | Function key F1 |
| F2 | `ESCOQ` | `G09R` | Function key F2 |
| F3 | `ESCOR` | `G09S` | Function key F3 |
| F4 | `ESCOS` | `G09T` | Function key F4 |
| F5 | `ESC[15~` | `G1sxNX4=` | Function key F5 |
| F6 | `ESC[17~` | `G1sxN34=` | Function key F6 |
| F7 | `ESC[18~` | `G1sxOH4=` | Function key F7 |
| F8 | `ESC[19~` | `G1sxOX4=` | Function key F8 |
| F9 | `ESC[20~` | `G1syMH4=` | Function key F9 |
| F10 | `ESC[21~` | `G1syMX4=` | Function key F10 |
| F11 | `ESC[23~` | `G1syM34=` | Function key F11 |
| F12 | `ESC[24~` | `G1syNH4=` | Function key F12 |
| **Navigation Keys** ||||
| Home | `ESC[H` | `G1tI` | Move to beginning of line |
| End | `ESC[F` | `G1tG` | Move to end of line |
| Page Up | `ESC[5~` | `G1s1fg==` | Scroll up one page |
| Page Down | `ESC[6~` | `G1s2fg==` | Scroll down one page |
| Insert | `ESC[2~` | `G1syfw==` | Toggle insert mode |
| Delete | `ESC[3~` | `G1szfw==` | Delete character forward |
| **Special Keys** ||||
| Tab | `TAB` | `CQ==` | Tab character |
| Escape | `ESC` | `Gw==` | Escape key |
| Backspace | `BS` | `CA==` | Delete character backward |
| Enter/Return | `CR` | `DQ==` | Carriage return |
| Delete Forward | `DEL` | `fw==` | Delete forward |

### Control Key Combinations

Control key combinations are handled automatically when you:
1. Add a modifier key with value `ctrl`
2. Press it followed by a letter key

Common control combinations:
- **Ctrl+C**: Interrupt current process
- **Ctrl+D**: End of file (logout)
- **Ctrl+Z**: Suspend process
- **Ctrl+L**: Clear screen
- **Ctrl+A**: Move to beginning of line
- **Ctrl+E**: Move to end of line
- **Ctrl+K**: Kill line from cursor to end
- **Ctrl+U**: Kill line from beginning to cursor
- **Ctrl+W**: Delete word backward
- **Ctrl+R**: Reverse history search

### Alt Key Combinations

Alt (Meta) key combinations work similarly:
1. Add a modifier key with value `alt`
2. Press it followed by another key

Common alt combinations:
- **Alt+B**: Move backward one word
- **Alt+F**: Move forward one word
- **Alt+D**: Delete word forward
- **Alt+Backspace**: Delete word backward
- **Alt+.**: Insert last argument from previous command

## Common Use Cases

### 1. Navigation Row
Create a row of arrow keys for easy navigation:
```json
[
  {"type": "escape", "label": "↑", "value": "G1tB", "width": 1},
  {"type": "escape", "label": "↓", "value": "G1tC", "width": 1},
  {"type": "escape", "label": "←", "value": "G1tE", "width": 1},
  {"type": "escape", "label": "→", "value": "G1tD", "width": 1}
]
```

### 2. Quick Commands Row
Add frequently used commands:
```json
[
  {"type": "text", "label": "ls", "value": "ls -la", "width": 1},
  {"type": "text", "label": "pwd", "value": "pwd", "width": 1},
  {"type": "text", "label": "git", "value": "git status", "width": 1.5},
  {"type": "command", "label": "clear", "value": "clear", "width": 1}
]
```

### 3. Vim Navigation
For vim users:
```json
[
  {"type": "escape", "label": "ESC", "value": "Gw==", "width": 1},
  {"type": "text", "label": ":", "value": ":", "width": 0.5},
  {"type": "text", "label": ":w", "value": ":w", "width": 1},
  {"type": "text", "label": ":q", "value": ":q", "width": 1},
  {"type": "text", "label": ":wq", "value": ":wq", "width": 1}
]
```

### 4. SSH Session Management
```json
[
  {"type": "text", "label": "exit", "value": "exit", "width": 1},
  {"type": "text", "label": "screen", "value": "screen -r", "width": 1.5},
  {"type": "text", "label": "tmux", "value": "tmux attach", "width": 1.5}
]
```

### 5. Docker Commands
```json
[
  {"type": "text", "label": "dps", "value": "docker ps", "width": 1},
  {"type": "text", "label": "dimg", "value": "docker images", "width": 1.5},
  {"type": "text", "label": "dlogs", "value": "docker logs -f ", "width": 1.5}
]
```

## Creating Your Own Escape Sequences

### Converting to Base64

To create your own escape sequences:

1. **Using Terminal (macOS/Linux):**
   ```bash
   # For simple escape sequences
   echo -n $'\e[A' | base64
   # Output: G1tB
   
   # For function keys
   echo -n $'\e[24~' | base64
   # Output: G1syNH4=
   ```

2. **Using Online Tool:**
   - Go to any Base64 encoder
   - Enter the escape sequence (replace ESC with actual escape character `\x1b`)
   - Copy the encoded result

3. **Common Patterns:**
   - Arrow keys: `ESC[` + letter (A/B/C/D)
   - Function keys: `ESC[` + number + `~`
   - Special keys: Single control character

## Tips & Tricks

### 1. Key Width
Adjust key width for better layout:
- `0.5`: Half width (good for single characters)
- `1.0`: Standard width (default)
- `1.5`: Wide keys (good for longer labels)
- `2.0`: Extra wide (for important commands)

### 2. Key Colors
Customize key colors using hex values:
```json
{
  "type": "text",
  "label": "PROD",
  "value": "ssh production",
  "color": "#FF0000",  // Red for production
  "width": 1.5
}
```

### 3. Organizing Keys
- Group related commands together
- Put most-used keys in easy-to-reach positions
- Use colors to distinguish different command categories
- Add snippets for complex multi-line operations

### 4. Snippet Best Practices
- Enable "Emulate Keyboard" for short snippets you might want to edit
- Disable it for long scripts that should run quickly
- Use the auto-enter feature for commands that should execute immediately
- Add descriptive names and comments to your snippets

### 5. Modifier Key Usage
- Tap modifier keys (Ctrl/Alt) to toggle them on
- They remain active until you press a non-modifier key
- Visual indicator shows when modifiers are active
- Modifiers auto-clear after sending a modified character

## Troubleshooting

### Keys Not Working?
1. **Check Base64 encoding**: Ensure escape sequences are properly encoded
2. **Test in terminal first**: Try the actual command in terminal before adding to keyboard
3. **Check terminal compatibility**: Some escape sequences may vary by terminal type

### Backspace Not Working on Snippets?
- Enable "Emulate Keyboard" option in snippet settings
- This sends text character-by-character, allowing editing
- Trade-off: Slower for long snippets

### Modifiers Not Working?
- Ensure modifier keys are added with type `modifier`
- Check that the value is exactly `ctrl`, `alt`, or `shift`
- Look for the visual indicator when modifier is active

## Example Complete Layout

Here's a complete example of a productivity-focused custom keyboard:

```json
{
  "keys": [
    // Row 1: Navigation
    {"type": "escape", "label": "ESC", "value": "Gw==", "width": 1},
    {"type": "escape", "label": "↑", "value": "G1tB", "width": 1},
    {"type": "escape", "label": "↓", "value": "G1tC", "width": 1},
    {"type": "escape", "label": "←", "value": "G1tE", "width": 1},
    {"type": "escape", "label": "→", "value": "G1tD", "width": 1},
    {"type": "escape", "label": "TAB", "value": "CQ==", "width": 1},
    
    // Row 2: Modifiers and special
    {"type": "modifier", "label": "Ctrl", "value": "ctrl", "width": 1},
    {"type": "modifier", "label": "Alt", "value": "alt", "width": 1},
    {"type": "command", "label": "⌫", "value": "backspace", "width": 1},
    {"type": "command", "label": "↵", "value": "enter", "width": 1},
    {"type": "command", "label": "Clear", "value": "clear", "width": 1},
    
    // Row 3: Common commands
    {"type": "text", "label": "ls", "value": "ls -la", "width": 1},
    {"type": "text", "label": "cd..", "value": "cd ..", "width": 1},
    {"type": "text", "label": "git", "value": "git status", "width": 1.5},
    {"type": "text", "label": "docker", "value": "docker ps", "width": 1.5},
    
    // Row 4: Custom snippets
    {"type": "snippet", "label": "Deploy", "value": "<snippet-uuid>", "width": 1.5},
    {"type": "snippet", "label": "Backup", "value": "<snippet-uuid>", "width": 1.5},
    {"type": "snippet", "label": "Monitor", "value": "<snippet-uuid>", "width": 1.5}
  ]
}
```

## Contributing

Have suggestions for improving the custom keyboard? Found useful escape sequences not listed here? Please contribute by:
1. Opening an issue with your suggestion
2. Submitting a pull request with documentation updates
3. Sharing your custom keyboard layouts in the discussions

---

*Last updated: [Current Date]*
*ShadowTerm Version: Compatible with all versions supporting custom keyboard*
No newline at end of file
