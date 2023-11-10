# **Music Player App**

## **Parameters / Requirements:**

The program is a console-based application that mimics spotify-like features in a basic manner.

### _Requirements_:
* Add songs from a file path to a selected playlist
* Remove songs from a selected playlist
* Randomly generates views
* Displays all songs from every playlist
* Shuffle the currently selected playlist
* Error checking

## **Methods And Classes:**
## _Classes_:
### **Main.java:**
### _Methods:_
String GetInput(String prompt) =>:

Prompts the user with the 'prompt' variable and returns what a user-given input. Returns a String.


String PickPlaylistChoice(SongPlayer musicPlayer) =>:

Displays ever playlist with an ID for the user to choose from and prompts them to select one using the GetInput() method. Has some error checking for determining whether or not that playlist ID exists or not. Eventually, it will update the musicPlayer.currentPlaylist property with the user chosen one and return a String informing the user that the playlist selection was success.