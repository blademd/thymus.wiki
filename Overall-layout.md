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