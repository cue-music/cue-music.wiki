# Landing Page
* When user enters page they are greeted with a login form with email (this is the unique identifier for their account) and password fields.
  * View application on 5 different computers and make sure that the landing page for our URL shows a login form that contains email and password input fields.
* If the user does not already have an account they can click the “create new account” button.
  * View application on 5 different computers and make sure that the landing page for our URL shows a button to create a new account.
* Clicking on the “create new account” will change the view on this page to a form for creating a new account.
  * Click the “create new account” button 10 times and ensure that a new view which contains a signup form is displayed.
* Creating a new account will require the user to input a unique user email and password.
  * Verify that each of the 10 times we click signup the signup form contains email and password input fields.
* Signing in or finishing a new account creation will bring the user to their profile page.
  * Signup 10 new accounts and verify that the signup form disappears and that the user profile view is displayed. The user profile view should contain a user avatar and a list of all that user’s saved playlists.
# Main Player View
* The main playlist page will consist of the current playlist and a basic media player.
  * Sign up a new account. Create a new playlist. Add at least one song to this playlist. Play the playlist and verify that the view contains the current playlist and a basic media player which consists of play, pause, skip, and back controls. Do this once on at least 5 different computers.
* The basic media player will have controls to play/pause, skip the song, or go play the previous song.
  * Create a playlist that contains 2 songs. When in the media player view, ensure that there are visible controls to play, pause, skip, and go back to previous song. Press play, verify that the first song in the playlist starts playing. Press pause, verify that the current song stops playing. Press skip, verify that the next song in the playlist begins playing. Let play for 5 seconds. Press go back, verify that the song goes back to the beginning and remains in the play state (i.e. the media player should not pause). Press go back again right away, verify that the first song begins playing. Do this once on at least 5 different computers.
* Users search for songs to add to the playlist using the search bar on the top of the page.
  * Enter 10 search queries into the search bar. If the search results view gets pulled up populated with results from the corresponding query, this will indicate successful search functionality. If the entered search query is empty, a search will not be done.
* Adding songs will add them to the current playlist which is static on the right side of the page. When user adds a song, it appears on the bottom of the playlist.
  * Add a song to a playlist, verify that the song appears at the bottom of the current playlist being displayed in the media player view. Repeat this 5 times on 5 different computers.
* The playlist will show and play songs in the order that they were added.
  * Create a playlist with 3 songs. Log out then log back in and click on the playlist just created. Verify that the songs are in the order you added them to the playlist. Skip twice and ensure that the songs play in the right order as well. Do this once on at least 5 different computers.
* Playlist items (i.e., songs) will show the title of the song, the artist of that song, the length of the song, and their order number in the playlist.
  * Check all songs for 3 playlists and verify that title, artist, length, and order are all shown in the playlist.
* Users delete a playlist item by clicking the “delete” option within the three dot menu.
  * Delete 10 songs from 5 playlists and check that the songs get removed from the respective playlists
* Users can navigate to their profile page by clicking on their “profile” icon on the top of the page.
  * Click on the profile icon from every other possible view (saved playlists, search results) and check that the interface changes to the profile page
* Users can sign out of their account by clicking on the “sign out” button on the top of the page.
  * Click on the sign out button from every possible view (profile page, saved playlists, search results) and check that interface changes to the landing page and the user is signed out.
# Search Results View (In Main Player View)
* The media player will resize and be shown on the bottom of this view. Music won’t stop playing.
  * Search for 10 songs from both Spotify and SoundCloud
  * Check if music keeps playing
  * Check that the media player resizes and moves to the bottom of the view without interfering with interaction with the search results
* Users can choose to search just SoundCloud or Spotify; by default both will be searched. If both services are searched, results will be shown in separate sections.
  * Search for 10 songs and check if results show up from both SoundCloud and Spotify
  * Filter search to Spotify and search for 10 songs and check if results show up in the Spotify column
  * Filter search to SoundCloud and search for 10 songs and check if results show up in the SoundCloud column
* Search results will have a plus icon which will append the song to the playlist when clicked.
  * Click on 5 plus icons for SoundCloud songs and 5 for Spotify songs and check that the songs are added to the current playlist
# User Profile View
* Songs will keep playing when user navigates to their profile page; media player will resize to be shown at the bottom of the screen.
  * Verify 10 times, after selecting a random playlist to play songs, go to the user profile page. Make sure the media player resize at the bottom of the page and also keep playing the current track.
* Users will be able to see all of their saved playlists; clicking a playlist will render the main media player view populated with that playlist. The first song in this playlist will begin playing.
  * Verify 10 times that clicking on one playlist will go to the main media player view with the current playlists and start playing the first song in the playlist.
* Playlists can be deleted by clicking the delete icon.
  * Verify 5 times that clicking on the delete button will remove the playlist from the user profile page and also from the backend firebase.
* Users can create a new playlist by clicking the “create new playlist” button. This will prompt them to enter a title for the playlist. Once that is submitted, an empty main player view will be rendered with the title of the playlist. This title cannot be changed in the future.
  * Verify 10 times that clicking the “create new playlist” button will prompt to enter a title for the new playlist. After this submitted, go to the main player view with the title of the playlist.
# Critical Functions:
* Creating an account
* Logging in
* Creating a new playlist
* Searching for songs on both SoundCloud and Spotify
* Adding and deleting songs to a playlist
* Selecting songs to play next in the playlist
* Streaming songs from both services
* Basic media player functions
  * Play/Pause
  * Skip
  * Back
* Should show all of the playlists that the user has created