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
* String GetInput(String prompt) =>: 

Prompts the user with the 'prompt' variable and returns what a user-given input. Returns a String.
***
* String PickPlaylistChoice(SongPlayer musicPlayer) =>:

Displays ever playlist with an ID for the user to choose from and prompts them to select one using the GetInput() method. Has some error checking for determining whether or not that playlist ID exists or not. Eventually, it will update the musicPlayer.currentPlaylist property with the user chosen one and return a String informing the user that the playlist selection was success.
***
* String AddSongChoice(SongPlayer musicPlayer) =>:

Initially checks to see if the user has selected a playlist and if not will return a String informing the user of such. If the user has selected a playlist, it will prompt user asking for a filepath corresponding to a song and move that file to the currently selected playlist directory.
***
* String DeleteSongChoice(SongPlayer musicPlayer) =>:

Similarly to the AddSongChoice() method, it checks to see if there is a playlist currently selected and will then delete the song (given the user inputted name) from said selected playlist.
***
* void main(String[] args) =>:

The entry method for the program. It simply prompts user with a menu, asks for a choice and then links to the previously mentioned methods.
***
***
### **SongPlayer.java:**
### Properties:
* File currentPlaylist =>:

Holds the currently selected playlist as determined by the user.
***
* String playlistDirectoryPath =>:

(Constant) Holds the irectory holding all the playlists.
***
* Map<String, File> playlists =>:

(Constant) Holds the ID corresponding to the playlist file.
***
### Methods:
* Map<String, File> GetPlaylists() =>:

Simply retrieves all the detected playlist folders within the playlistDirectoryPath directory. This is used to return the playlists to the SongPlayer.playlists property.
***
* void PrintPlaylists() =>:

Displays all the detected playlists with their corresponding ID for user selection.
***
* String GetAllSongs() =>:

Displays every single song by having a nested for loop go through every playlist with every song in it. It splits the song with the delimeter '-' to acquire the artist name and the song name. After that, it will generate a random number to get the amount of views.
***
* String AddSong(String songPath) =>:

Attempts to move the file at songPath to the current selected playlist. It generates a boolean corresponding to whether or not that operation was a success, and returns a String informing the user of whether or not it was a success.
***
* String RemoveSong(String songName) =>:

Works similarly to the AddSong() method, however it takes in a song name and attempts to find it in the selected playlist. Also returns a boolean to inform the user of its success.
***
* File[] ShuffleCurrentPlaylist() =>:

Works by generating a placeholder playlist to retrieve random indexes, delete them and add them to another array. Since you cannot "remove" an item in an array, we have to replace the item with null and then check if the random index selected is null so we do not choose it again by accident. Eventually, we end up with a shuffled playlist.
***

## Evaluation

### Strengths:
* Well written
* Well commented
* Nice looking menu system
* User friendly
* Efficiently written
* Has error checking where an error is likely to made
***
### Weaknesses / Wannabe Improvements:
* Some places do not have error checking where an error could potentially arrise
* Does not actually play music
* Can be "finicky" in some places
* Somewhat buggy
* Upon playlist shuffle, it does work but there is no real way to validate it (due to it not actually playing music)
* Complex code can induce clutter
***
### Overall personal idea:

I think overall I did well with the project in terms of how it is written and executed. However in regards to the weaknesses I do believe a lot of them could have been ironed out if I would have managed my time more efficiently.