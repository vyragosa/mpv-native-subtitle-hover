# Native Subtitle Hover

Press **Ctrl+I** and hover over a word in mpv's subtitles to see its translation.
Press **F5** for the whole line or **Alt+I** to toggle pause on hover.

**[Download ZIP](https://github.com/vyragosa/mpv-native-subtitle-hover/releases/latest/download/mpv-native-subtitle-hover.zip)** · [Settings](script-opts/native-subtitle-hover.conf) · [Key bindings](input.conf.example)

<p align="center">
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="docs/word.jpg">
    <img src="docs/hover.gif" width="800" alt="Hovering over dawn highlights the word and shows its Russian meanings. F5 translates the sentence above the original.">
  </picture>
</p>

Subtitles keep their position, font and size. **Esc** closes the translation. [Word lookup screenshot](docs/word.jpg)

Requires mpv and curl. Tested with mpv 0.42 on Windows x64. The default target
language is Russian. With lookup enabled, the script sends individual words
from visible subtitles to Google Translate. [Use on-demand lookup](#translation-and-privacy)
to send only the words you select.

## Install

1. Extract the ZIP. Open `%APPDATA%\mpv` on Windows. For a portable installation,
   use the existing `portable_config` directory next to `mpv.exe`.
2. Copy [native-subtitle-hover.lua](scripts/native-subtitle-hover.lua) into
   `scripts`. Create the folder if necessary. To customize the script, copy
   [native-subtitle-hover.conf](script-opts/native-subtitle-hover.conf) into `script-opts`.
3. Merge the bindings you want from [input.conf.example](input.conf.example)
   into `input.conf`. If you have no bindings yet, copy the example as `input.conf`.
   Check for shortcuts already in use.
4. Restart mpv, open a video with text subtitles and press **Ctrl+I**.

## Controls

| Key | Action |
|---|---|
| Ctrl+I | Toggle word lookup. The example also supports the Russian keyboard layout. |
| Alt+I | Toggle pause on hover for this session. Off by default. |
| F5 | Translate the visible line, dismiss the result or retry a failed request. |
| Ctrl+F5 / Ctrl+Shift+F5 | Select the next or previous word. |
| Esc | Dismiss the translation. |
| F8 | Show shortcut help in Russian. |

<p align="center">
  <img src="docs/line.jpg" width="800" alt="F5 displays the Russian translation above the English subtitle “The lake was perfectly still.”">
</p>

If the player controls cover the last line, try `sub-margin-y=90` in `mpv.conf`.
With heavily styled ASS subtitles, the highlight may be slightly out of position.
Image subtitles such as PGS and VobSub provide no text for the script to translate.

## Pause on hover

Press **Ctrl+I** to enable lookup, then **Alt+I**. Move the pointer onto a
subtitle to pause immediately. You can move between words without restarting
playback. Move off the subtitle to resume.

If you paused the video yourself, it stays paused. If you press **Space** to
resume while reading, the script waits until you leave and return before
pausing again. Keyboard lookup alone never pauses the video.

Press **Alt+I** again to turn this off. To start each session with the option
on, set `pause_on_hover=yes` in [settings](script-opts/native-subtitle-hover.conf).
When upgrading, replace the Lua script and merge the new `ALT+` bindings from
[input.conf.example](input.conf.example) into `input.conf`.

## Translation and privacy

Lookup starts off. Press **Ctrl+I** to start fetching translations of individual
words as each subtitle appears. Each request sends one word to Google Translate.
Only **F5** sends the complete line. Turn lookup off to cancel pending requests.

Hover over a word to see a cached translation immediately. If the word is
already loading, the script uses the existing request. A **⋯** appears on
slower connections. A new line under a stationary pointer can load translations
without selecting a word or pausing playback.

In [settings](script-opts/native-subtitle-hover.conf), set `prefetch=no` to
send only the words you select. This restores the 180 ms hover delay
(`debounce=0.18`). To limit background requests, set `prefetch_concurrency`
to a value from 1 to 3. The default is 3. A selected word or **F5** takes priority.

For English, the script uses the previous word locally to rank dictionary
matches. For example, it favors the noun in *the train* and the verb in
*we train* when the dictionary returns both. It caches up to 512 responses
in memory until you close mpv.

Use `target_lang=ru` and `source_lang=auto` to configure the languages.
You can also change the highlight color. Shortcut hints are hidden by default.
Use `show_shortcuts=yes` only with the full profile that includes bookmarks.

## Related projects

- [uosc Bookmarks](https://github.com/vyragosa/mpv-uosc-bookmarks) saves the
  translation, subtitle text and timestamp when you press **F6**.
- The [mpv profile for Windows](https://github.com/vyragosa/mpv-config) includes
  both plugins and an adaptation of [mpvacious](https://github.com/Ajatt-Tools/mpvacious)
  for Anki flashcards. Translation is already configured there.

To uninstall, remove the script, its settings file and the bindings you added.

[MIT](LICENSE) · vyragosa
