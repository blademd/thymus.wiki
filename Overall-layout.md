> This guide is based on versions before 0.1.8!

## Main screen

The main screen is just a bootstrap field, it does not contain any active elements. It is always present in the background of Thymus.

<details>
	<summary>Screenshot</summary>
	<hr>

 ![thymus_default_screen](https://github.com/blademd/thymus/assets/1499024/2561662f-89c8-44f6-8ec1-55166b65ebc9)

</details>

## Open dialog (modal)

The open dialog contains:
* Directory tree.
* Platform selector
* Encoding selector
* Input field
* "Up" button
* "Open" button
* "Refresh" button

The directory tree helps you to choose a target configuration file whose path will be copied to the input field. It is focused by default, so you can navigate through with the Arrow keys and select elements with the Enter key.

The platform selector sets a type of network OS for a desired configuration file. If you choose an incorrect file Thymus will notify you during the opening of the file.

The encoding selector sets an encoding of a desired configuration file.

The input field is the place where the directory tree sets a path for the selected file. Alternatively, you can write a full path in the input field by yourselves. The input field supports the Enter key which helps you to open the file faster.

The directory tree opens in the Thymus folder by default, so the "Up" button allows you to navigate beyond this catalog.

The "Open" button opens a file whose path was placed in the input field. If the open process fails there will be an error alert and the open dialog will remain on the screen. If everything is ok, the open dialog will be closed.

Sometimes there are changes inside folders on a disk. Let's say, you want to dump some part of a working configuration on a disk. The "Refresh" button updates the directory tree with new elements from the disk.

Due to the open dialog being modal, you can't open it several times. Also, there is only one key supported, the Escape. The rest hotkeys are not available on modal screens!

<details>
	<summary>Screenshot</summary>
	<hr>

 
 ![thymus_open_dialog](https://github.com/blademd/thymus/assets/1499024/f0e51bdd-a7bd-4cea-9b03-a18b71402e5c)


</details>

## Context switch dialog (modal)

The context switch dialog offers you a list of already opened contexts (working screens), you can use the Up and Down Arrow keys to navigate over the list, and the Enter key to select a context. The Escape key closes the dialog.

Due to the context switch dialog being modal, you can't open it several times. Also, there is only one key supported, the Escape. The rest hotkeys are not available on modal screens!

<details>
	<summary>Screenshot</summary>
	<hr>
 
 ![thymus_context_switch_dialog](https://github.com/blademd/thymus/assets/1499024/1551f4d2-6c03-4f85-b1f3-024454026a1f)

</details>

## Logs dialog (modal)

To facilitate the troubleshooting of any issues there is the logs dialog. For example, it shows all failed attempts to open files if their type was incorrectly chosen in the platform selector. By default, the log system saves messages up to the INFO level.

Due to the logs dialog being modal, you can't open it several times. Also, there is only one key supported, the Escape. The rest hotkeys are not available on modal screens!

<details>
	<summary>Screenshot</summary>
	<hr>
  
 ![thymus_logs_dialog](https://github.com/blademd/thymus/assets/1499024/8c0fe61c-aeeb-4b62-9bc8-38212d51b9e7)

</details>

## Working screen

The working screen is the most important element of Thymus. It consists of several elements:

* Text field.
* Path bar.
* Input field.
* Left sidebar.
* Status bar.

The text field is scrollable in two dimensions area. It contains Thymus' output (e.g., a part of the configuration) or nothing. There are some important moments connected with this field.

First, huge outputs are not shown at once, instead, Thymus send them piece by piece during scrolling the text field by mouse down. This is due to the current limitation of Textual, it can not handle huge outputs without a noticeable lag. To reduce the load on a user's CPU Thymus sends a new piece only each fourth scroll-down event. Scrolling text down with the Arrow key does not produce the same effect. This is by design to allow a user to reach the end of the current output without any updates of the text field.

Second, the night and day modes switch the background colors of all visible elements on the screen. There is some limitation for already shown text. It will contain the previous background color until the next "show". For a long text, the new background color will be set after several screens during the scrolling down. We will try to fix that in upcoming releases.

The path bar contains a current path in terms of a selected platform. In general, all platforms have some tree of paths, the path bar depicts the current working path selected by a user from this tree. It adapts to the screen width and may be varied in length.

The input field is the main working element. Users put their commands here to see some results in the text field. For every symbol sent by a user, Thymus tries to sum them together and find possible options for auto-complete. These options are immediately shown in the left sidebar updating the content of this bar again and again. This matching is case-insensitive. The user can select a single option among several options right from the input field by the Up and Down Arrow keys. So, there is no need to switch the focus from the input field to the sidebar. The Tab key allows the user to complete the input to a value of the selected option from the sidebar.

It is worth mentioning that the Tab key for the input field does not move the focus further to the next element of the working screen. It is by design. You can avoid this artificial limitation by using the Shift+Tab combo.

It is possible to hide/show the left sidebar by Ctrl+B. Obviously, the auto-complete won't be available if there is no sidebar.

The status bar shows some current meta information for the opened configuration. You can find here a platform type, how many spaces it uses for indentation, how many lines there are, the theme for highlighting, the file encoding, and its path. If a user sets a name for the context it will be in the status bar too.

The working screen supports all hotkeys and can show any modal dialogs on top of it. You can open other files from this screen, switch to another context, close the current one, show logs, or leave the application.

<details>
	<summary>Screenshots</summary>
	<hr>
  
 ![thymus_working_screen](https://github.com/blademd/thymus/assets/1499024/e6bcd416-2318-4797-890c-d8e247ab6030)

 ![thymus_working_screen_no_sidebar](https://github.com/blademd/thymus/assets/1499024/738a78b3-e7d4-48b7-b74a-7efc1ae6d6aa)

</details>