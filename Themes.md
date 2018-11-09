The themes for RDE are stored in `~/.local/share/rde/themes`. Themes can override different things in RDE like the startup programs, wallpaper, GTK+ theme, conky configuration, panel configuration, sounds, and PulseAudio configuration. Themes can also have an `index.js` file with an exported function called `init()` and that allows the theme to do some extra stuff.

Theme layout:
* `theme.json`: Stores the information about the theme.
* `config/`: Stores the configuration files.
* `images/`: The directory of the images.
* `sounds/`: Stores the sounds the theme uses.