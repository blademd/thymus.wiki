## General Info

Thymus supports two ways of configuring: configuration files, and the command line. The configuration files allow a user to configure Thymus and its log system. Whereas CLI is only for the application settings, you can't configure the logging system via CLI.

## Thymus.json

All settings are stored inside the "settings/thymus.json" file. There is a structure where global settings are at the first level of a file's hierarchy, and platform settings are at the second. Every platform has its own key at the global level.

> Changes made in the file are applicable only for the next run of Thymus. CLI can make them in runtime.

### Global settings

* `theme` key has a string-based value that sets a highlighting theme for all working screens (their text field to be precise).
* `filename_len` key has either an integer-based or string-based **numerical** value that sets a maximum length of a filename on the status bar of a working screen. When a filename (including its path) is longer than this value, it is reduced from the beginning (Screenshot #1). Sometimes filenames are too long, and Thymus will evict them from the status bar. A user can configure some value to be always sure that a filename is shown.
* `sidebar_limit` key has either an integer-based or string-based **numerical** value that sets the maximum length of the left sidebar of a working screen (Screenshot #2). Too many elements may influence your experience! *Frankly speaking, there is no good reason to have a really big value for this setting. Every next symbol will reduce the list narrowing the scope for more precise completions.*

### JUNOS

* `spaces` key has either an integer-based or string-based **numerical** value that sets the number of spaces for a text indentation.

### IOS/EOS

* `spaces` key has either an integer-based or string-based **numerical** value that sets the number of spaces for a text indentation.
* `heuristics` key has a value from [0, 1, "0", "1", "on", "off"]. This option toggles the heuristics mechanism for a platform's parser (refer to the documentation of a selected platform).
* `crop` key has a value from [0, 1, "0", "1", "on", "off"]. This option allows a parser to crop lines from the beginning (refer to the documentation of a selected platform). It requires the heuristics mode to be enabled first!
* `promisc` key has a value from [0, 1, "0", "1", "on", "off"]. This option checks the config to have the "end" keyword at the bottom.

## logging.conf

This file has a well-known structure. You can find the extensive description in the [Python documentation](https://docs.python.org/3/library/logging.config.html#configuration-file-format). By default, the log system uses a file-rotating mechanism that creates no more than 5 log files each of which is not bigger than 5 megabytes. The logs could be found in the "log/thymus.log" file.

<details>
   <summary>Screenshots</summary>
   <hr>

 Screenshot #1

 ![thymus_status_bar_limited_filename](https://github.com/blademd/thymus/assets/1499024/0c098662-d7ec-4c52-9fe5-04c969b8d14a)

 Screenshot #2

 ![thymus_sidebar_limited](https://github.com/blademd/thymus/assets/1499024/71f5a97a-4825-4858-8f86-52daa1a6cd69)

</details> 

