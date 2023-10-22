## General Info

Thymus supports two ways of configuring: configuration files, and the command line. The configuration files allow a user to configure Thymus and its log system. They are available in the "settings/" folder. Whereas CLI is only for the application settings, you can't configure the logging system via CLI.

## thymus.json

All settings are stored inside the "settings/thymus.json" file. There is a structure where global settings are at the first level of a file's hierarchy, and platform settings are at the second. Every platform has its own key at the global level.

> Changes made in the file are applicable only for the next run of Thymus. CLI can make them in runtime.

### Global settings

* `theme` key has a string-based value that sets a highlighting theme for all working screens (their text field to be precise).
* `night_mode` key has a value from [0, 1, "0", "1", "on", "off"]. By default, it is off. Specifies whether the App is run in night mode or not. It is automatically saved by `Ctrl+N` hotkey.
* `filename_len` key has either an integer-based or string-based **numerical** value that sets the maximum length of a filename on the status bar of a working screen. When a filename (including its path) is longer than this value, it is reduced from the beginning (Screenshot #1). Sometimes filenames are too long, and Thymus will evict them from the status bar. A user can configure some value to be always sure that a filename is shown.
* `sidebar_limit` key has either an integer-based or string-based **numerical** value that sets the maximum length of the left sidebar of a working screen (Screenshot #2). Too many elements may influence your experience! *Frankly speaking, there is no good reason to have a really big value for this setting. Every next symbol will reduce the list narrowing the scope for more precise completions.*
* `sidebar_strict_on_tab` key has a value from [0, 1, "0", "1", "on", "off"]. By default, it is on. Enables the Enhanced Tab mode. In this mode, the auto-completion engine tries to find the most common part for all elements of the Left sidebar. After that, the user`s input is awaited.
* `open_dialog_platform` key has a string-based value that sets a default platform for the Platform switch of the Open dialog. By default, it is JUNOS. It is automatically saved during the platforms` switching.

### JUNOS

* `spaces` key has either an integer-based or string-based **numerical** value that sets the number of spaces for a text indentation. By default, it is 2.

### IOS/EOS/NXOS

* `spaces` key has either an integer-based or string-based **numerical** value that sets the number of spaces for a text indentation. By default, it is 1.
* `heuristics` key has a value from [0, 1, "0", "1", "on", "off"]. This option toggles the heuristics mechanism for a platform's parser (refer to the documentation of a selected platform). By default, it is off.
* `base_heuristics` key has a value from [0, 1, "0", "1", "on", "off"]. This option toggles the base heuristics mechanism for a platform's parser (refer to the documentation of a selected platform). By default, it is on.
* `crop` key has a value from [0, 1, "0", "1", "on", "off"]. This option allows a parser to crop lines from the beginning (refer to the documentation of a selected platform). It requires the heuristics mode to be enabled first! By default, it is off.
* `promisc` key has a value from [0, 1, "0", "1", "on", "off"]. This option checks the config to have the "end" keyword at the bottom. By default, it is off.

## logging.conf

This file has a well-known structure. You can find the extensive description in the [Python documentation](https://docs.python.org/3/library/logging.config.html#configuration-file-format). By default, the log system uses a file-rotating mechanism that creates no more than 5 log files each of which is not bigger than 5 megabytes. The logs can be found in the "log/thymus.log" file.

## Command Line

Every working context has an input field. This field is capable not only of working with a network configuration file. With the prefix `global` a user can change any settings in the "thymus.json", and also in runtime.

The `global` prefix has two commands: `show` and `set`. Their meaning is self-evident.

The show commands:

* `global show themes` returns a list with all available themes, and marks the current one with the asterisk symbol. Watch your input, themes are plural!
* `global show filename_len`, `global show sidebar_limit`, and other global settings return just values for the respective settings.
* `global show platform` returns all running values for a selected platform (e.g., `global show ios`).
* `global show platform defaults` returns all defaults for a selected platform, the values that Thymus internally stores, and uses in any emergency cases. It is also convenient to know them if you want to roll back some values to their defaults.

The set commands:

* `global set theme` to set a highlighting theme. The theme is singular!
* `global set filename_len`, `global set sidebar_limit`, and other global settings to set respective global values.
* `global set platform key value` to alter the key of the platform with the value (e.g., `global set junos spaces 4`, `global set eos heuristics on`, etc.).

> `global set ...` updates the content of the "thymus.json"!

<details>
   <summary>Screenshots</summary>
   <hr>

 Screenshot #1

 ![thymus_status_bar_limited_filename](https://github.com/blademd/thymus/assets/1499024/0c098662-d7ec-4c52-9fe5-04c969b8d14a)

 Screenshot #2

 ![thymus_sidebar_limited](https://github.com/blademd/thymus/assets/1499024/71f5a97a-4825-4858-8f86-52daa1a6cd69)

</details> 

