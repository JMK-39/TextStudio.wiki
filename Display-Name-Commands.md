**English** | [简体中文](显示名称命令)

# Player display-name commands

Open **F6 → TextStudio → Colorful player names** to control how this client renders TextStudio player-name effects. The switch starts on. When you turn it off, chat names, overhead name tags and the Tab list use their regular game or team styling. Custom names and effects on other text remain visible.

These commands act on the executing player; they are not account-name changes.

| Command | Action |
| --- | --- |
| `/kt font` | Open the effect guide |
| `/kt font guide` or `/kt font help` | Open the same guide |
| `/kt font editor` | Open the visual preset editor |
| `/kt font name` or `/kt font name help` | Show display-name command help |
| `/kt font name set <name>` | Set your custom display name |
| `/kt font rename <name>` | Alias for setting your display name |
| `/kt font name effect <id>` | Select a valid configured name-effect preset |
| `/kt font name toggle rainbow <true/false>` | Toggle the rainbow name flag |
| `/kt font name toggle bold <true/false>` | Toggle bold names |
| `/kt font name toggle strike <true/false>` | Toggle strikethrough names |
| `/kt font name clear` | Clear the custom display name |

Names are limited to 24 visible Unicode code points after supported formatting controls are removed. Accepted visible characters include Han characters, Latin letters, digits, spaces, `_`, and `-`. Reserved names and names already used by another online player are rejected as applicable.

Some name effects have a specific restriction: `jitter`, `glitch`, and the special author effect are limited to the author UUIDs built into the mod. Advanced components of ordinary players' selected name presets are filtered. Operator status alone does not grant that author identity. This restriction concerns player-name styling, not the ability to explore the visual editor.
