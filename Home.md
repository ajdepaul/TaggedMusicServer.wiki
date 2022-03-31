API reference for interacting with a Tagged Music Server.

## Routes
- [Login](https://github.com/ajdepaul/TaggedMusicServer/wiki/Login-Route)
- [Audio](https://github.com/ajdepaul/TaggedMusicServer/wiki/Audio-Route)
- Song
- Tag
- Tag Type
- Data

```
TODO

pagination?

needs a route?
    getVersion()

/login
    POST /login

/logout
    POST /logout

/audio
    GET /audio/{id}/{file}
        retrieve an audio file

    POST /audio/{id}/{file}
        add a new audio file

    PUT /audio/{id}/{file}
        update an audio file

/users
    GET /users
        getAllUsers()
    GET /users?username={}
        getUser()
    GET /users/{id}
        getUser()

    POST /users
        info in body
        addUser()

    PUT /users/{id}
        info in body
        updateUserName()
        updatePassword()
        updatePrivileges()
    
    DELETE /users/{id}
        removeUser()

/songs
    GET /songs/{id}
        getAllSongs()
    GET /songs/{id}?includeTags={}&excludeTags={}
        getSongsByTags()
    GET /songs/{id}/{song id}
        getSong()

    PUT /songs/{id}/{song id}
        info in body
        putSong()

    DELETE /songs/{id}/{song id}
        removeSong()

/tags
    GET /tags/{id}
        getAllTags()
    GET /tags/{id}/{name}
        getTag()

    PUT /tags/{id}/{name}
        info in body
        putTag()

    DELETE /tags/{id}/{name}
        removeTag()

/tagtypes
    GET /tagtypes/{id}
        getAllTagTypes()
    GET /tagtypes/{id}/{name}
        getTagType()

    PUT /tagtypes/{id}?default
        info in body
        setDefaultTagType()
    PUT /tagtypes/{id}/{name}
        info in body
        putTagType()

    DELETE /tagtypes/{id}/{name}
        removeTagType()

/data
    GET /data/{id}
        getAllData()
    GET /data/{id}/{key}
        getData()

    PUT /data/{id}/{key}
        info in body
        putData()
    
    DELETE /data/{id}/{key}
        removeData()
```