# Components
## Model
* P_Track JSON Object (How tracks will be represented in our database)
  * Contains:
    * Track name
    * Artist name
    * Album image url
    * Source (SoundCloud or Spotify)
    * Song length
    * Track_id (from SoundCloud or Spotify)
    * Song_id (unique id in Firebase)
* Playlist Object
  * Contains:
    * List of P_Track objects
* Profile JSON Object
  * Contains:
    * All playlists
    * Avatar (png image)
    * Email
* Search Results Object
  * Contains:
    * Array of Spotify “track” JSON objects (from the Spotify search API)
    * Array of SoundCloud “track” JSON objects (from the SoundCloud search API)
## Services
* DataRequester
  * Gets data from Spotify, SoundCloud, and Firebase via their respective APIs
  * Returns the data to the component that asked for it
* SongAggregator
  * Takes the “search results object” from SoundCloud and Spotify gathered in the DataRequester
  * Converts each “track” object from the search results and formats them into a “P_Track” object
  * Adds data to the model
* ProfileAggregator
  * Takes data from the DataRequester and LoginService
  * Adds data to the model
* ProfileSaver
  * When any part of the profile is changed (e.g., avatar image, deletion of a playlist, creation of a new playlist) save changes to Firebase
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
  * Functions:
    * Allows users to login into their personal profile page. It will get data from the LoginHandler to verify the login status and account information
* CreateAccount
  * email input box
  * password input box
  * confirm password input box
  * select avatar (from a list)
  * create account button
  * Function:
    * Interact with the SignUpHandler to create a new account into the Firebase
* Header
  * logo
  * search bar
  * search filters (drop down menu)
  * sign up/log in/log out buttons
  * avatar picture (links to profile page)
  * Functions:
    * Contains the search function, interact with the SearchHandler and Search Service. Gets and validates with user input.
    * Clicking the avatar picture goes to the user profile. Interact with profile service
    * Logout button logs the user out and returns them to the login page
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
  * Functions:
    * Plays tracks and allows the user to interact with the current playlist by selecting and deleting songs
    * Interacts with the Playlist object
* SearchResults
  * shows Spotify results on the left and SoundCloud results on the right
  * each result includes title, artist, album, and album art
  * "add to current playlist" button
  * Functions:
    * Show the data from SearchService according to different APIs (Spotify/ SoundCloud)
    * Allows users to add songs to the current playlist
* ProfilePage
  * user's avatar
  * user's playlists
  * Header view
  * "Create New Playlist" button
    * Functions:
      * Brings up a pop up screen with an input box for the playlist’s name
      * Creates a new playlist and saves that data into AddPlaylistHandler
      * User is brought to a new empty MainPlayer view after playlist is saved
  * Function:
    * For user to check all the playlists and log out
    * Interacts with ProfileService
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