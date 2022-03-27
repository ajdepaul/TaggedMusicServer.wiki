Route used for creating JSON web tokens that provide access to a user's library.

***

#### `POST /login`

**Content-Type:** application/json

#### Body: JSON

*username:* the username of the account to sign into  
*type:* string

*password:* the password of the account  
*type:* string

#### Response: JSON

*token:* JWT Token  
*type:* string

*id:* User's id  
*type:* integer
