```js
{
    entities: {
        users: {
            1: {
                id: 1,
                username: 'shabadoo',
                email: 'shabadoo@gmail.com',
                uploadedVideos: [1, 2],
                ownedChannels: [1],
                playlists: []
            },
            2: {
                id: 2,
                username: 'Xx360noscopexX',
                email: 'blazeit@gmail.com',
                uploadedVideos: [],
                ownedChannels: [],
                playlists: [3]
            },
            3: {
                id: 3,
                username: 'sam',
                email: 'sam@gmail.com',
                uploadedVideos: [3, 4],
                ownedChannels: [2, 3],
                playlists: []
            }
        },
        videos: {
            1: {
                id: 1,
                title: 'Top 10 anime betrayals',
                description: 'The best you\'ll ever see.',
                views: 500,
                likes: 4,
                dislikes: 0
            },
            2: {
                id: 2,
                title: 'Top 10 makeup tutorials',
                description: 'Gotta list em all',
                views: 218,
                likes: 0,
                dislikes: 100
            },
            3: {
                id: 3,
                title: 'How to make a sample state for your FSP',
                description: 'In 10 easy steps',
                views: 10000,
                likes: 10001,
                dislikes: 0
            },
            4: {
                id: 4,
                title: 'Fallout 76 Let\'s Play',
                description: 'It\'s a good game, trust me!',
                views: 1,
                likes: 0,
                dislikes: 1004
            },
            5: {
                id: 5,
                title: 'Old Town Road',
                description: 'no description',
                views: 100,
                likes: 521,
                dislikes: 2
            }
        },
        comments: {
            1: {
                id: 1,
                body: 'This is the best I have ever seen',
                userId: 2,
                videoId: 1,
                likes: 5,
                dislikes: 2
            },
            2: {
                id: 2,
                body: 'This is not my favorite',
                userId: 2,
                videoId: 2,
                likes: 100,
                dislikes: 1
            },
            3: {
                id: 3,
                body: 'This was so helpful',
                userId: 1,
                videoId: 3,
                likes: 5,
                dislikes: 0
            },
            4: {
                id: 4,
                body: 'How could you do this to us',
                userId: 2,
                videoId: 4,
                likes: 10000,
                dislikes: 1
            },
        },
        likes: {
            1: {
                id: 1,
                liked: true,
                userId: 2,
                likeableId: 1,
                likeableType: 'video',
            },
            2: {
                id: 2,
                liked: true,
                userId: 1,
                likeableId: 1,
                likeableType: 'comment'
            },
            3: {
                id: 3,
                liked: false,
                userId: 2,
                likeableId: 2,
                likeableType: 'video'
            },
            4: {
                id: 4,
                liked: false,
                userId: 2,
                likeableId: 4,
                likeableType: 'video'
            }
        },
        channels: {
            1: {
                id: 1,
                owner_id: 1,
                title: 'ShabaDoo',
                description: 'The main channel of shabadoo',
                playlists: [1],
                subscribers: [2]
            },
            2: {
                id: 2,
                owner_id: 3,
                title: 'Helpful Tutorials',
                description: 'So many tutorials!',
                playlists: [2],
                subscribers: [1, 2]
            },
            3: {
                id: 3,
                owner_id: 3,
                title: 'Let\'s Plays',
                description: 'Only the best',
                playlists: [],
                subscribers: []
            }
        },
        subscriptions: {
            1: {
                subscriberId: 2,
                channelId: 1
            },
            2: {
                subscriberId: 1,
                channelId: 2
            },
            3: {
                subscriberId: 2,
                channelId: 2
            }
        },
        playlists: {
            1: {
                id: 1,
                title: 'Betrayals',
                storedVideos: [1, 2],
                channelId: 1,
                userId: null,
            },
            2: {
                id: 2,
                title: 'Tutorials',
                storedVideos: [3],
                channelId: 2,
                userId: null,
            },
            3: {
                id: 3,
                title: 'Music!',
                storedVideos: [5],
                channelId: null,
                userId: 2,
            }
        },
        playlistings: {
            1: {
                playlistId: 1,
                videoId: 1
            },
            2: {
                playlistId: 1,
                videoId: 2
            },
            3: {
                playlistId: 2,
                videoId: 3
            },
            4: {
                playlistId: 3,
                videoId: 5
            }
        }
    },
    ui: {
        videoUILoading: false,
        channelUILoading: false,
        userUILoading: false,
        commentUILoading: false
    },
    errors: {
        login: ["Incorrect email or password, please try again"]
    },
    session: { currentUserId: 3}
}
```

