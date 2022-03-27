Route for interacting with a user's audio files.

***

#### `GET /audio/{id}/{file}`

*Retrieve an audio file from a user's library.*

**Authorization:** Bearer {JWT}

**{id}:** The user's id to retrieve files from. Requires authorization through JWT.

**{file}:** The name of the file to retrieve.

***

#### `POST /audio/{id}/{file}`

*Upload a song to a user's library.*

**Authorization:** Bearer {JWT}

**{id}:** The user's id to upload files to. Requires authorization through JWT.

**{file}:** The name the file should be uploaded with.

#### Body: form-data

*file:* The file to upload.
