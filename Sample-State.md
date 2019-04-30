```js
{
    entities: {
        users: {
            1: {
                id: 1, 
                email: 'janedoe1442@aol.com'
            }
        },
        movies: {
            1: {
                id: 1, 
                title: 'Pineapple Express', 
                description: '.....', 
                image_url: `.....`,
                video_url: `.....`,
            }, 
            9: {
                id: 9, 
                title: 'Pulp Fiction', 
                description: '.....',
                image_url: `.....`,
                video_url: `.....`,
            }, 
            79: {
                id: 79, 
                title: 'Mulan', 
                description: '.....',
                image_url: `.....`,
                video_url: `.....`,
            }, 
            375: {
                id: 375, 
                title: 'Watchmen', 
                description: '.....',
                image_url: `.....`,
                video_url: `.....`,
            }
        },
        listMovies: {
            1: {
                id: 1, 
                listId: 3, 
                movieId: 9
            }, 
            12: {
                id: 12, 
                listId: 5, 
                movieId: 19
            }
        }
        genres: {
            1: {
                id: 1, 
                type: "Drama"
            },
            34: {
                id: 34, 
                type: "Comedy"
            }
        },
        moviesByGenre: {
            1: {
                id: 1,
                movieId: 1,
                genreId: 34
            }, 
            11: {
                id: 11,
                movieId: 3,
                genreId: 12
            }
        },
        ui: {
            loading: true/false
        },
        errors: {
            login: ["Incorrect username/password"]
        },
        session: { currentUserId: 2 }
    }
}