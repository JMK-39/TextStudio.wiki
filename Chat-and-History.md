**English** | [简体中文](聊天界面与历史)

# Chat interface and history

- Increase chat/command input length beyond vanilla's 256-character limit.
- Retain a larger chat history and restore saved chat plus input history when rejoining a world.
- Display millisecond timestamps in `[HH:mm:ss.SSS]` format.
- Combine consecutive identical messages with a repetition counter.
- Show a draggable scrollbar and skin avatars beside player messages.
- Open the chat copy canvas to scroll, select, and copy text from the full retained history.

The server chat page controls the following settings; defaults are shown here, rather than assumed for every server:

| Setting | Default | Configurable range/behavior |
| --- | --- | --- |
| Chat and command length | 16,384 | 256–32,767 |
| Retained history lines | 10,000 | 100–100,000; also subject to storage size limits |
| Persistent history | Enabled | Disabling stops new recording/synchronization without deleting existing saved history |
| Signature stripping | Enabled | Removes chat signatures before message broadcast |

Signature stripping changes how chat messages are sent; it does not remove server logs or guarantee that conversations cannot be recorded. Timestamps, duplicate compaction, scrollbars, and avatars are separate client-local preferences.

The copy canvas places **Back** at the top left above the history frame, followed by search and previous/next match controls. The history frame keeps its existing position. Long control labels and match counts scroll within their own space; buttons keep their fixed widths.
