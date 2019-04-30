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
        list: {
            1: {
                id: 1, 
                user_id: 7,  
                content_id: 81, 
            }, 
            19: {
                id: 19, 
                user_id: 89, 
                content_id: 355, 
            }, 
            620: {
                id: 620, 
                user_id: 153, 
                content_id: 776, 
            }
        },
        listMovies: {
            1: {
                id: 1, 
                list_id: 3, 
                movie_id: 9
            }, 
            12: {
                id: 12, 
                list_id: 5, 
                movie_id: 19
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
                movie_id: 1,
                genre_id: 34
            }, 
            11: {
                id: 11,
                movie_id: 3,
                genre_id: 12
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