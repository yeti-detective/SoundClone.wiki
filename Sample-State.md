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
      topTracks: ['song1', 'song2', 'song3'],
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
      fileLocation: '/songs/1'
    }
  }
}
