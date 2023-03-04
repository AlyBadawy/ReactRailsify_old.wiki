In [ReactRailsify](https://github.com/AlyBadawy/ReactRailsify), we utilize the JWT standard as the authentication mechanism for providing response to the API calls.

#### About JWT
JSON Web Token (JWT) is an open standard ([RFC 7519](https://tools.ietf.org/html/rfc7519)) that defines a compact and self-contained way for securely transmitting information between parties as a JSON object.

Read more: [About JWT](https://jwt.io/introduction)

## Implemented Mechanism

- The user Signs up to create an account, and provide a username, email, and a password.
  - This creates a record for the user in the `users` table
  - _Note:_ The user password is never saved in the database in plain text. Instead, a hash (a password digest) is generated from the password using a private key that is only accessible by the application and is never exposed to the user.
- The user uses their username/password combination to sign_in
  - Once the user verifies their identity using the correct credential, a JWT token is generated and is encoded and sent to them in `Access-Token` header. This token is valid for only one hour.
  - A new record in the `sessions` table is created, with a refresh-token that can be used to refresh the JWT token; that `Refresh-Token` is valid for 7 days.
  - The `Refresh-Token` is also sent in a header for the login request, along with being saved in the database.
  - _Note:_ It's the user/client responsibility to define a mechanism to renew the `Access-Token` when it expires.
- Once the `Access-Token` expires, but not the `Refresh-Token`:
  - A user can request a new JWT `Access-Token` using an expired one along with the refresh token.
  - This will update the record in the `sessions` table with a new `Refresh-Token` and generates a new `Access-Token` and resets the timer for the 7 days period
  - This allows the user to stay signed in indefinetly and keep their session running, as long as they don't lapse the 7 days period.
  - If the Refresh-token expires (after the 7 days period), the user will have to create a new session by signing in again with their username/password combination.
- The user can log out:
  - The user can log out their current session, or any other active session.
  - This will mark the given session as `logged_out`, and invalidate their `Refresh-Token` and `Access-Token`


## Used APIs

### User' Self-Serve Account API

|Usage| HTTP Verb & End point | params | returns | Notes|
|-----|-----------------------|--------|---------|------------|
|Sign up| `POST /api/account` | `username`, `email`, `password` | A `user` object | |
|Update Account| `PUT /api/account` | `user` object | A `user` object |<sup>1</sup>|
|Delete Account| `DELETE /api/account` | Headers: `Access-Token` | |<sup>1</sup>|
|Sign in| `POST /api/sessions`| `username`, `password`| |<sup>2</sup>|
|Refresh Token| `PUT /api/sessions/` | `Access-Token`, `Refresh-Token`| |<sup>2, 3</sup>|
|Log out| `DELETE api/sessions/:id` | | |<sup>1, 4</sup>|
|List sessions| `GET /api/sessions` | | `session` objects Array |<sup>1</sup>|
|Show session| `GET /api/sessions/:id` | |A `session` object |<sup>1, 4</sup>|

#### Notes:
- Note<sup>1</sup> : Requests requires the user to be authenticated:
  - The user/client must send a valid JWT Token in the request header as an `Authorization` header. 
  - The header should look something like `Authorization: Bearer <token>` where `<token>` is the actual `Access-Token` provided by the application when signed in, or renewed the token.
- Note<sup>2</sup> : The server responses with the following values in response headers:
  - `Access-Token`: 
    - This is the JWT token that will be used to validate all upcoming requests.
    - The user/client should save this token locally
    - The user should send this for all upcoming requests that require authorization as mentions in <sup>2</sup>
  - `Refresh-token`: This is the token used to refresh an expired JWT `Access-Token`
  - `Expire-At`: This is a timestamp for when the `Access-Token` will be expired and will require a renewal. This is set to be an hour from creating the `Access-token`
- Note<sup>3</sup> : Refreshing an expired token:
  - The user/client sends the following params:
    - `Access-Token`: This is expired token whose session is requested to be refreshed.
    - `Refresh-token`: This is a valid refresh token (not logged out, or expired) that belongs to the session that is requested to be refreshed.
- Note<sup>4</sup> : Session ID can be `current`:
  - The user/client can use the keyword `current` for the Session ID to reefer to the current session.
  - The end point will simply become `/api/sessions/current`

#### Objects:
- Example of a `user` object:
  ```
  {
    "data": {
      "id": "81c67483-69bc-4335-a3ac-0e92643f8974",
      "type": "user",
      "attributes": {
        "username": "Jsmith",
        "email": "john.smith@example.com",
        "created_at": "2022-07-09T21:56:34.181Z",
        "updated_at": "2022-07-09T21:56:34.181Z"
      }
    },
    "meta": {
      "provider": "Aly Badawy"
    }
  }
  ```
- Example of a `session` object
  ```
  {
    "data": {
      "id": "b1a842df-cdfa-4e25-afcf-c9eeb8c144fa",
      "type": "session",
      "attributes": {
        "ip": "127.0.0.1",
        "user_agent": "Thunder Client (https://www.thunderclient.com)",
        "logged_out": false,
        "created_at": "2022-07-09T22:05:27.298Z",
        "updated_at": "2022-07-09T22:05:27.298Z"
      },
      "relationships": {
        "user": {
          "data": {
            "id": "81c67483-69bc-4335-a3ac-0e92643f8974",
            "type": "user"
          }
        }
      }
    },
    "meta": {
      "provider": "Aly Badawy"
    }
  }
  ```
## Implementation: 
- [[JWT implementation on backend]]
- [[JWT implementation on frontend]]