(should convert to selenium at some point)

----
Type command: '1 2 + .'
Ensure '3' is printed in the console output
----
Select file 'quadblox.fth'. Ensure it loads and plays okay
----
Click the 'Source' pane
Add ( foo  ) to the end of the file.
Ensure the '*' appears in the title bar
Press Ctrl + S
A prompt should come up asking for a file name
Type 'foo'
The * should disappear and the title bar should change to 'foo.fth'
Ensure there is a file called 'foo.fth' in the source directory.
Close the window.
Ensure it doesn't present a prompt.
----
Reopen the window and select 'foo.fth' from the drop down.
Ensure 'foo.fth' is in title bar and there is no asterisk after it.
Enter editor and add ( bar ) to the end of the file
Ensure asterisk is next to title.
Hit cancel
Go to the output tab and press 'new'.
Ensure it warns that you will lose unsaved changes.
Press 'cancel'.
Ensure the file still contains your changes.
From the dropdown, select 'pong.fth'
Ensure it pops up a dialog warning you
Hit cancel
Ensure it still has your changes.
Attempt to close page.
Ensure it pops up a dialog warning you will lose unsaved changes.
Hit okay
Open the file on the local filesystem and ensure it does not have the ( bar ) you added at the end.
----




