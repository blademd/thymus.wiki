## Main screen

The main screen supports the next hotkeys:

* `Ctrl`+`N` to toggle night mode (by default it is on).
* `Ctrl`+`O` to show the open dialog.
* `Ctrl`+`S` to show the context switch dialog.
* `Ctrl`+`L` to show the logs dialog.
* `Ctrl`+`C` to leave Thymus, a confirmation dialog will be shown.

## Confirmation and error dialogs

These dialogs have a message and one or two buttons. If there are two buttons the "Cancel" button is in the focus by default. The `Enter` key presses a selected button. The `Tab` key moves the focus between buttons. The `Shift`+`Tab` does it backward. The error dialog has only one button.

## Any input field

The input field of the open dialog and the working screen support the next:

* `Ctrl`+`Arrow Left` to move the cursor one word to the left.
* `Ctrl`+`Arrow Right` to move the cursor one word to the right.
* `Backspace` to delete the character to the left of the cursor.
* `Home`, and `Ctrl`+`A` to go to the beginning of the input.
* `End`, and `Ctrl`+`E` to go to the end of the input.
* `Delete`, and `Ctrl`+`D` to delete the character to the right of the cursor.
* `Enter` to submit the current value of the input.
* `Ctrl`+`W` to delete the word to the left of the cursor.
* `Ctrl`+`U` to delete everything to the left of the cursor.
* `Ctrl`+`F` to delete the word to the right of the cursor.
* `Ctrl`+`K` to delete everything to the right of the cursor.

## Open dialog

The open dialog **does not** support any hotkeys from the main screen list. There are other options:

* `Tab` to move the focus further among the elements.
* `Shift`+`Tab` to move it backward.
* `Arrow Up`, and `Arrow Down` to move a selection inside the directory tree and both selectors.
* `Enter` to either expand any folder or copy a filename to the input field in the directory field.
* `Escape` to silently close the dialog.

## Switch contexts dialog

The `Arrow Up` and `Arrow Down` keys move the selection up and down respectively. The `Enter` key switches to a selected context. The `Escape` key closes this dialog silently.

## Logs dialog

This dialog supports only the `Escape` key to silently exit.

## Working screen

This screen supports all the hotkeys of the main screen and additional ones:

* `Ctrl`+`B` to toggle the left sidebar.
* `Escape`, and `Ctrl`+`;` to close this screen with a confirmation dialog.

The input field supports all the default keys and additional ones:
* `Arrow Up`, and `Arrow Down` to move a selection inside the left sidebar up and down respectively.
* `Tab` to accept the completion suggestion from the left sidebar if there is such a suggestion or to do nothing. It does not move the focus!

## Selecting and copying the text

From the Textual documentation:

	Running a Textual app puts your terminal in to application mode which disables clicking and dragging to select text.
	Most terminal emulators offer a modifier key which you can hold while you click and drag to restore the behavior you
	may expect from the command line. The exact modifier key depends on the terminal and platform you are running on.

	- iTerm: Hold the OPTION key.
	- Gnome Terminal: Hold the SHIFT key.
	- Windows Terminal: Hold the SHIFT key.

	Refer to the documentation for your terminal emulator, if it is not listed above.


