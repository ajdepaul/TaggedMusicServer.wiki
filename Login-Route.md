Route for creating JSON web tokens that provide access to a user's library.

***

#### `POST /login`

*Retrieve a JSON web token according to user credentials.*

**Body: JSON**
- *username:* The username of the account.  
  - *type:* string
- *password:* The password of the account.  
  - *type:* string

**Response: JSON**

- *token:* JWT Token  
  - *type:* string
- *id:* User's id  
  - *type:* integer
