# Component Hierarchy:
## New Session (log in) page
* App
    * Header (visible on search results page)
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
### Header *(when not signed in)*
* ![Header when not logged into SoundCloud](https://dl.dropbox.com/s/e1969mwh22whude/HeaderNotSignedIn.png?dl=0)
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
***
## Song Show Page
* App
    * Header
        * Header Left
            * Logo
            * Left Header Nav
                * Home Link ('/')
                * Collection Link ('/you/collection')
        * Header Middle
            * Search Bar
        * Header Right
            * Upsell Link
            * Upload Link
            * Current User navigation menu (drops down on click)
            * Notifications
            * Messages
            * Further Nav menu (drops down on click)
    * Content
        * Listen Hero
            * Hero Foreground
                * Hero Artwork
                * Player Area
                    * Waveform
                    * Comment Popover
                        * Small Comment Components
                        * Comment Popover Transition (appears when small comments are hovered)
        * Listen Wrapper
### Song Show Component
* ![Song Show Component](https://dl.dropbox.com/s/3o7k1m20urqalwr/SongShow.png?dl=0)
### Header Bar
* ![Header Bar](https://dl.dropbox.com/s/3jwhrgkpat1le3g/HeaderBar.png?dl=0)
### Small comment component *(on hover displays <a>username</a> and text preview)*
* ![Small Comment Component](https://dl.dropbox.com/s/jpuc5ihz9tyh5c9/CommentComponentSmallHover.png?dl=0)
***
### User UL from Header Bar:
* ![user UL from header bar](https://dl.dropbox.com/s/c5kysdzsglaqh7h/UserNav.png?dl=0)
### Further Links from Header Bar:
* ![further links from header bar](https://dl.dropbox.com/s/p1t8q3zqega3bx5/FurtherLinks.png?dl=0)
