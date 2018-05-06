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