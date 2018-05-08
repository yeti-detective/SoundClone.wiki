# Tables
* Users
* Songs
* Comments
* Playlists (join table?)
* Albums (join table? Could be same table as Playlists with just an album flag?)

# Schema
#### please infer that all tables have an integer id column
## Users
| username | password_digest | session_token | logo_url | background_url |
| ------------- |-------------| -----| --- | --- | 
***
## Songs
| song_file_url | song_image_url | user_id | song_title |
| --- | --- | --- | --- |
***
## Comments
| comment_body | user_id | song_id | time_sig_in_song |
| --- | --- | --- | --- |
*** 
# Playlists
| user_id | playlist_title |
| --- | --- |
*** 
# PlaylistSongs *(join table)*
| playlist_id | song_id |
| --- | --- |