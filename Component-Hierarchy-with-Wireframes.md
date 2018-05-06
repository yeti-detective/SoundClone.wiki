# Component Hierarchy:
## New Session (log in) page
* App
    * Header (disabled on login page, but still visible in HTML
    * Content
        * FrontHero (has side-scrolling images & sign in / create account buttons)
            * Image carousel with SoundCloud Go+ ad, and 'Start uploading now' button, which triggers the Create Account modal
            * Sign In button
            * Create Account button
        * Front Content
            * Front Content Actions
                * Search Bar
                * Upload
            * Trending Tracks
                * Badge List
                * Badge List Items (A song)
                    * Cover Art
                    * Song description
                        * Song Title
                        * Username (of uploader)
    * Announcements (footer bar)
    * Player bar (comes up if a song is clicked on)


***
### App
* ![App component](https://dl.dropbox.com/s/kjyn65zxkm1gli5/App.png?dl=0)
### Sign In Button
* ![Sign In Button](https://dl.dropbox.com/s/p23h3pvg8470on7/Sign%20In%20Button.png?dl=0)
### Cool Wireframes, Bro
* ![SoundClone New Session page with wireframes drawn on](https://dl.dropbox.com/s/68zna8u8w42fim9/NewSession%20with%20WireFrames.png?dl=0)
### Badge List Item
* ![Badge List Item](https://dl.dropbox.com/s/w2l48nsx2z4gufj/BadgeListItem.png?dl=0)
### Log in / Sign Up modal
* ![Log in / sign up modal](https://dl.dropbox.com/s/t8pm3iso8vq6xau/Log%20in%20Sign%20Up%20Modal.png?dl=0)
### Song Component
* ![Song Component](https://dl.dropbox.com/s/2qe4dyjyuc6edr1/SongComponent.png?dl=0)
### Album Component (renders mini-song components)
* ![Album Component](https://dl.dropbox.com/s/py5t47u7qs0do0a/AlbumComponent.png?dl=0)