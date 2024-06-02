With 0.1.8 Thymus introduces the editor capabilities. Now there are two modes for a working context `view` and `edit`. The former is familiar to an experienced Thymus user, this mode is also by default. The latter is something new.

### Switching between modes

A working screen (or context) is in the `view` mode by default. One can notice a greenish label in the bottom right corner denotes the current mode. To enter the `edit` mode a user sends the `edit` command. We recommend visiting a specific path (a part of the configuration) before doing so. This is because displaying a large portion of text may be slow on some systems.

> The smaller a configuration block the faster the loading time.

After a user enters the `edit` mode, Thymus starts drawing the corresponding part of the configuration. If it is big enough, Thymus displays a special overlay widget. At the same time, the main screen is running the loading indicator instead of the text. This is to make the application more responsive during the loading.

![image](https://github.com/blademd/thymus/assets/1499024/e0ee0470-382c-4397-b3a5-973ead5478b4)

The overlay widget displays a count of loaded lines into the Editor widget and a count of total lines. Click on the widget to stop loading and back to the `view` mode.

Another option to leave the `edit` mode is the `exit` command.

> Exiting from the `editor` mode will silently discard any changes!

### Tuning the loading

One can slightly increase the drawing speed. First, it is important to know any speed-ups can lead to the hanging of the application. There are always some tradeoffs.

The `editor_frequency_factor` is the gap between two consecutive portions sent to the Editor widget. In other words, the data of a specific path, that must be loaded to the Editor, is split into chunks. These chunks are sent to the Editor one by one with the time gaps among them. The smaller gap the faster the completion time. At the same time, this gap is vital to the overall performance, it gives Thymus some time to react to other events (e.g., to refresh its UI).

There are four possible options for the `editor_frequency_factor`. By default, it is 4 which means 0.4 sec gap.

The `editor_scale_factor` is a dynamic count of lines sent to the Editor widget. This is the size of the chunk. This size depends on two factors. The first is a vertical window size. The second is the value of this setting itself. They produce the total number of lines in the chunk.

One can specify a value in the 1 to 4 range. By default, it is 2.

