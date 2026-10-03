**English** | [简体中文](存储与性能)

# Persistence and performance

| Location | Stored data |
| --- | --- |
| `config/kineticcore/textstudio_effects.toml` | Local effect presets and rendering performance settings |
| `config/kineticcore/chat.toml` | Server chat settings and local display preferences, on their respective instance |
| World saved data `textstudio_chat_history` | Per-player persistent chat and input history in the overworld data storage |
| Player NBT | Custom display name, selected effect, and style flags |

History storage has an additional **8 MiB per-player encoded-data budget** and discards the oldest chat records when limits are exceeded. Displayed history is therefore bounded even when the line limit is large.

Rendering settings include `performance_refresh_ms`, `performance_max_animated_glyphs`, and `performance_extra_pass_budget`. They let pack authors control animation update frequency, animated character count, and extra rendering passes. If many animated labels are visible, adjust these alongside the visual effects.

Presets are local definitions. Ship the intended preset configuration with a client pack when you rely on shared preset IDs. Player name state is synchronized separately from the local preset collection.

The style-prefix control characters (`U+2061..U+2064` and `U+FE00..U+FE0F`) are internal identifiers that only drive the effect colors. They are never drawn and never take up width: the font layer turns them into zero-width empty glyphs, so even where a prefix is not parsed or gets split (tooltip wrapping, toasts, other mods' own text drawing) no placeholder boxes appear.
