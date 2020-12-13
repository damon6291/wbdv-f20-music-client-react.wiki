Welcome to the wbdv-f20-music-client-react wiki!

Heroku(client): https://wbdv-f20-music.herokuapp.com/

Heroku(server): https://wbdv-f20-music-server.herokuapp.com/

Client: https://github.com/damon6291/wbdv-f20-music-client-react

Server: https://github.com/damon6291/wbdv-f20-music-server-express-v2

API: We are using Spotify developer API with one of our teammate's access code.

Register & Login: All fields must be filled with at least 2 characters. Password should include at least one number and should be at least 5 characters long. Duplicate username is not allowed. Our app alerts the user in these scenarios. When successfully registering, our app takes the user to the Spotify authentication page, where the user needs to login with Spotify. After, the user will be directed to the login page to log in with the created credentials. 

Search Functionality: Users can search for playlists from the Spotify API. For example, if the user types "Workout" and press enter, our app will show the top 20 playlists that best match the search query. When the user clicks on the name of the playlist, our app will take the user to the details page of the specific playlist that the user clicked. The details page will render with tracks for the playlist.
Also, users can search for other users. We have regex implemented where it searches for similar matches. Clicking on the Users will lead to other user's profiles. 

Home: User gets top-recommended playlists from Spotify. User can also see their latest search result if they are logged in. Users can see what other users posts, where a post is a combination of a text and a playlist. 

Profile: Users can edit and change their fields except for their password. Users can click on the pencil button on the right to change the information (The pencil button is visible to only my profile). User can see their followers and followings. Users can remove the following if they are looking at my profile. 

Admin: Username aaa, password aaa is our admin. Admin has access to the admin page. Admin page shows you all users using our app and lets the admin edit and delete the user.