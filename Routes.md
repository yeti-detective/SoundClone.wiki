# Frontend Routes
* '/' (on SoundCloud the landing page is at "/" when not logged in & redirects to "/stream" when logged in)
* '/stream'
* '/:username || you' (A user's show page. On SoundCloud the "/:username" changes to "you" when in a nested route and :username == current user.)
* '/:username/tracks' (lists a user's uploads)
* '/:username/:song_title' (the show page for a song)
* '/:username/sets' (index of user's playlists)
* '/:username/albums'
* '/:username/reposts'
***
# Backend Routes
* GET '/' to: 'static_pages#root'
***
* GET 'api/users/:id' to: 'users#show'
* PATCH 'api/users/:id' to: 'users#update'
* POST 'api/users' to: 'users#create'
***
* GET 'api/songs/:id' to: 'songs#show'
* POST 'api/songs' to: 'songs#create'
* DELETE 'api/songs/:id' to: 'songs#destroy'
***
* I think that's it?
    * no wait
***
* GET 'api/images/icons/:user_id'
* POST 'api/images/icons/:user_id'
* DELETE 'api/images/icons/:user_id'

* GET 'api/images/songs/:song_id'
* POST 'api/images/songs/:song_id'
* DELETE 'api/images/songs/:song_id'

* GET 'api/images/playlists/:playlist_id'
* POST 'api/images/playlists/:playlist_id'
* DELETE 'api/images/playlists/:playlist_id'