# Components
## Model
* Profile JSON Object
  * Contains:
    * all playlists
    * avatar
    * email
* Search Results Object
  * Contains:
    * Spotify songs
    * SoundCloud songs
## Services
* DataRequester
  * Gets data from Spotify, SoundCloud, and Firebase via their respective APIs
  * Returns the data to the component that asked for it
* SongAggregator
  * Takes data from DataRequester
  * Formats data into a common structure
  * Adds formatted data to the model
* ProfileAggregator
  * Takes data from the DataRequester and LoginService
  * Adds data to the model
* ProfileSaver
  * When any part of the profile is changed, save changes to Firebase
* SearchService
  * Takes a String input and pass it to the SongAggregator
  * Adds results to the model
* PlaylistCreator
  * Adds a playlist to the current profile
  * Generates a unique id for the playlist and stores it in Firebase
* PlaylistRemover
  * Removes a playlist from the current profile
  * Removes the id for that playlist
* PlaylistUpdater
  * Adds or removes a given song from a playlist
## Views
* Login
  * email input box
  * password input box
  * log in button
* CreateAccount
  * email input box
  * password input box
  * confirm password input box
  * select avatar (from a list)
  * create account button
* Header
  * logo
  * search bar
  * search filters (drop down menu)
  * sign up/log in/log out buttons
  * avatar picture (links to profile page)
* MainPlayer
  * MediaPlayer
    * album art
    * song name
    * source of song
  * CurrentPlaylist (User's own playlist)
    * title of playlist
    * shuffle icon (toggle)
    * repeat icon (toggle)
    * list of tracks in order they were added
    * current playing track is highlighted in the list
    * **share button (generates url)**
  * CurrentPlaylist (Shared playlist)
    * title of playlist
    * shuffle icon (toggle)
    * repeat icon (toggle)
    * list of tracks in order they were added
    * current playing track is highlighted in the list
    * **"add to my profile" button**
* SearchResults
  * shows Spotify results on the left and SoundCloud results on the right
  * each result includes title, artist, album, and album art
  * "add to current playlist" button
* CreateNewPlaylist
  * name of playlist input box
* ProfilePage
  * user's avatar
  * user's playlists
  * Header view
## Back-End Diagram
* [Lucidchart of back-end components](https://www.lucidchart.com/documents/edit/9967cf1c-8db6-4e4c-a6f4-01dfe7d43018?shared=true&)
* Diagram Notes:
  * Search Service
    * AJAX helper that makes requests to external APIs
  * SoundCloud Formatter
    * Formats search results from SoundCloud into a general form
  * Spotify Formatter
    * Formats search results from Spotify into a general form
  * SearchCallback
    * adds formatted results to the model
  * SearchHandler
    * validates user input, sends a query to SearchService
  * ProfileService
    * moderates communication from font-end user input to Firebase API when fetching or saving user profile information
  * AddPlaylistHandler
    * adds playlist title to the model
  * RemoveSongHandler
    * removes selected song from the current playlist
  * AddSongHandler
    * appends song to the end of the current playlist
  * LoginHandler
    * validates correct login information and returns access to account
  * SignUpHandler
    * creates a new profile object
  * ProfileCallback
    * when a profile is loaded it adds it to the model