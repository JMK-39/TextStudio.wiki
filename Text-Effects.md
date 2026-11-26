**English** | [简体中文](文字效果)

# Build and reuse text effects

The editor combines effects rather than restricting each preset to a single animation:

| Effect family | Available examples |
| --- | --- |
| Color | Rainbow, custom palette, pulse, fade, neon flicker, shimmer, sparkle |
| Motion | Wave, bounce, shake, swing, pendulum, orbit, ripple, drift |
| Special animation | Typewriter, reverse erasing, glitch, signal loss, heartbeat, ECG sweep, note bounce |
| Extra rendering | Outline, glow, chromatic offsets, trails, extrusion, per-glyph scaling |

Preview your own text while adjusting supported speed, amplitude, width, color, or intensity controls. Presets can be created, selected, duplicated, reset, and deleted. Saving persists the preset collection and closes the editor.

### Try two animated effects on the same line

Type your announcement into the live preview. Select Elegant Wave, then Typewriter, and watch the same text change as each preset animates.

![Entering a sample line and switching the live preview from Elegant Wave to Typewriter](https://raw.githubusercontent.com/wiki/JMK-39/TextStudio/media/bilingual-editors/TextStudio/en.gif)

[Watch with English narration](https://raw.githubusercontent.com/wiki/JMK-39/TextStudio/media/bilingual-editors/TextStudio/en.mp4) · [Download English subtitles](https://raw.githubusercontent.com/wiki/JMK-39/TextStudio/media/bilingual-editors/TextStudio/en.srt)


The guide lets you select a preset and copy complete styled text, a prefix, or a stop code. A prefix affects following text until a stop code appears. The editor can copy effect parameters together with the preview text, making it useful for composing a specific visual result.

Use **Cancel** at the top left of the preset editor or **Back** at the top left of the guide. The preset lists, previews and effect fields keep their existing positions. Long header labels scroll beside the navigation button within their own space.

Effect codes use compact invisible control characters. Use the guide/editor copy buttons instead of manually typing markup. A copied preset reference depends on the corresponding local preset definition; a custom-parameter copy carries its effect parameters with the text.

Glow makes the text body full-bright and adds a stable outline. A large bloom halo depends on the shader pack rather than being guaranteed by the glow setting.
