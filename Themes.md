The themes for RDE are stored in `~/.local/share/rde/themes`. Themes can override different things in RDE like the startup programs, wallpaper, GTK+ theme, conky configuration, panel configuration, sounds, and PulseAudio configuration. Themes can also have an `index.js` file with an exported function called `init()` and that allows the theme to run some code. Changing the theme is done by editing the theme property in `~/.config/rde/rde.json` to the name of the theme directory.

# Theme layout
* `theme.json`: Stores the information about the theme.
* `config/`: Stores the configuration files.
* `images/`: The directory of the images.
* `sounds/`: Stores the sounds the theme uses.

# theme.json
* `name`: The name of the theme.
* `description`: The description of the theme.
* `overrides`: An array of things the theme overrides (Items can be: `wallpaper`, `sounds`, `pulseaudio`, `conky`, `fbpanel`, `rde-panel`, `startup`, and `wm`)
* `sounds`: An object of the sound files (Keys can be: `startup`)
* `images`: An object of the image files (Keys can be: `wallpaper`)
* `config`: An object of the config files (Keys can be: `pulseaudio`, `conky`, `fbpanel`, and `rde-panel`)
* `startup`: An array of the programs that will start up instead of some of the original ones.
* `wm`: Set this to the command used for the window manager if the `wm` override is set.