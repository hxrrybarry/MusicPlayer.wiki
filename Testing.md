# ---Testing---

<html><body>
<!--StartFragment--><div dir="ltr" style="margin-left:0pt;" align="left" id="docs-internal-guid-275cb276-7fff-ef52-7711-02f9698fc635">

Test Num | Description | Type | Screenshot | Pass / Fail | Comment | Expected outcome
-- | -- | -- | -- | -- | -- | --
0 | Selecting a playlist | Menu selection |   | Pass | Works perfectly. | Displays the next menu item and allows the user to select a playlist.
1 | Displaying every song | Menu |   | Pass | Works perfectly. Only songs available are in the “Mac Demarco” and the views are just randomly generated. | Displays every song with the views.
2 | Adding a song given a file path | Menu |   | Pass | Works well. | Moves a file to a selected playlist path
3 | Deleting a song | Menu |   | Pass | Works well | Deletes a file in a selected playlist given the file-name and extension
4 | Shuffling a selected playlist | Menu |   | Pass | Works well, however there is no way to really validate this since it doesn’t actually play the songs | Shuffles a playlist
5 | Exits the program | Menu |   | Pass | Works | Exits the program
6 | Tests to see if the user has selected a playlist or not | Exception handling |   | Pass | Works | Sets the currentPlaylistName variable to “None” if the user has not yet selected one

</div><br /><!--EndFragment-->
</body>
</html>

