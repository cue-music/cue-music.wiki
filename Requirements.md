### Landing Page ###   
* When user enters page they are greeted with a login form with email (this is the unique identifier for their account) and password fields.   
* If the user does not already have an account they can click the “create new account” button.  
* Clicking on the “create new account” will change the view on this page to a form for creating a new account.  
* Creating a new account will require the user to input a unique user email and password. They can also choose an avatar picture from a curated list.   
* Signing in or finishing a new account creation will bring the user to their profile page.   
* During login or signup, users also log in to their Spotify account.   
* If the user does not have an account and does not wish to create one, they can click the “Enter as Guest” button and get directly transferred the main playlist page.     

### Main Player View ###   
* The main playlist page will consist of the current playlist and a basic media player.   
* The basic media player will show the current playing song’s album art and have controls to play/pause, skip the song, or go play the previous song. It will also show a scrubber for the song which users can use to navigate the song.  
* Users search for songs to add to the playlist using the search bar on the top of the page.  
* Adding songs will only add them to the current playlist which is static on the right side of the page. The same song can be added multiple times to the playlist.  
* When user adds a song, it appears on the bottom of the playlist.   
* The playlist will show and play songs in the order that they were added.   
* Playlist items (i.e., songs) will show the title of the song, the artist of that song, the length of the song, and their order number in the playlist.   
* The user can shuffle the order of the playlist by toggling the shuffle button. This rearranges the elements in the playlist to reflect the order that they will be played in. When they untoggle, the playlist returns to its original order.   
* Users can have the playlist start restart automatically by having the replay icon toggled.   
* When a playlist is done, player queues up the first song on the playlist (if replay toggle is off).  
* Don’t have to login Spotify account every time when they open the page.  
* Users can modify the order of the playlist by clicking up and down arrows which will be hidden in a three dot menu.   
* Users delete a playlist item by clicking the “delete” option within the three dot menu.  
* Playlists for logged in users will be saved automatically. Non-logged-in users will be able to click a “Save” button which will prompt them to log in or create an account. If users are viewing a playlist which they do not own, they have the option to save it which will create a copy to their own account allowing them to edit this new copied playlist.  
* Users can share their current playlist by clicking the “Share” button. This will generate a url which they can send to other users.  
* Users can navigate to their profile page by clicking on their “profile” icon on the top of the page.  
* Users can sign out of their account by clicking on the “sign out” button on the top of the page.  

### Search Result View (In Main Player View) ###   
* Current playlist remains static on the right.   
* The media player will resize and be shown on the bottom of this view. Music won’t stop playing.  
* Users can choose to search just SoundCloud or Spotify; by default both will be searched.  
* If both services are searched, results will be shown in separate sections.   
* Search results will have a plus icon which will append the song to the playlist when clicked.  

### User Profile View ###   
* Songs will keep playing when user navigates to their profile page; media player will resize to be shown at the bottom of the screen.   
* Users will be able to see all of their saved playlists; clicking a playlist will render the main media player view populated with that playlist. The first song in this playlist will begin playing.  
* Playlists can be deleted by clicking the delete icon.  
* Users can create a new playlist by clicking the “create new playlist” button. This will prompt them to enter a title for the playlist. Once that is submitted, an empty main player view will be rendered with the title of the playlist.  