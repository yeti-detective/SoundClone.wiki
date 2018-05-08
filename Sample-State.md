```javascript
{
  users: {
    1: {
      id: 1,
      username: 'sampleUnclickedUser',
      img_url: '/images/userPic1.png',
      numberOfFollowers: 224,
      numberOfUploads: 47
    },
    2: {
      id: 2,
      username: 'sampleClickedUser',
      img_url: '/images/logos/userPic2.png',
      backgroundImageUrl: '/images/backgrounds/backgroundPic2.png',
      topTracks: [1, 2, 3],
      playlists: [7, 8, 9, 10],
      numberOfFollowers: 101,
      numberOfFollowings: 80,
      numberOfUploads: 124
    }
  },
  songs: {
    1: {
      id: 1,
      uploaderId: 2,
      title: 'sampleSongTitle',
      fileLocation: '/songs/1',
      comments: [1, 2, 3, 4, 5]
    }
  },
  comments: {
    1: {
      id: 1,
      user: 1,
      body: 'woah what a good song'
    },
    2: {
      id: 2,
      user: 3,
      body: 'this song is not so good'
    }
  },
  playlists: {
    9: {
      id: 9,
      playlistTitle: 'Cool music, bro',
      user_id: 3,
      songs: [100, 101, 114, 225]
    }
  },
  session: {id: 1}
}
