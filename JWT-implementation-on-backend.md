In order to implement the [[JWT authentication mechanism]], We need to implement it in two stages, the backend, and the front end.

Here is the documentation for building the backend on the rails side:

## Helpers

We use two Helpers to maintain the functionality of authorization and authentication through the applications:
- The `TokenHelper` is used to encode and decode the JWT token, and to generate payloads.
- The `AuthHelper` is used to login a user, refresh their token, and log a user out.

These helpers are in the `app\helpers\auth_helper.rb` and `app\helpers\token_helper.rb`

#### TokenHelper (code: [token_helper.rb](https://github.com/AlyBadawy/ReactRailsify/blob/main/app/helpers/token_helper.rb))
The `TokenHelper` has the following methods and are accessible throughout the application: 
- `payload_from_session`
  - Params  : `session` object
  - Returns `payload` object as:
    - `data`: A hash of the user ID, and the username
    - `exp` : A timestamp of the JWT token expiration
    - `iss` : A string containing the issuer of the token
    - `jti` : An identifier of the session (same as the session ID)
- `jwt_from_payload`:
  - Params  : `payload` object
  - Returns a JWT token (an encoded version of the payload)
- `session_from_valid_jti`:
  - Params  : `jti` a token (session) identidier
  - Returns : `session` object or `nil`
  - Notes:  :  To return a session, the session must not be marked as logged out
- `session_from_valid_refresh_token`
  - Params  : `jwt` and `refresh_token`
  - Returns : `session obecjt` or `nil`
  - Note    :  To return a session:
    - The provided `jwt` token must be decodable (_see `decode_expired_token` below_)
    - The provided `jwt` token must belong to a session that is is not logged out
    - The provided `refresh_token` must not be expired and should belong to the same valid session
- `decode_token`:
  - Params  : `jwt` token
  - Returns : `payload` object
  - Note    : The `jwt` token must be valid, not expired. Otherwise, this will raise an error
- decode_expired_token:
  - Params  : `jwt` token
  - Returns : `payload` object
  - Note    : The `jwt` token must be valid (but _can be expired_). Otherwise, this will raise an error

#### AuthHelper (code: [auth_helper.rb](https://github.com/AlyBadawy/ReactRailsify/blob/main/app/helpers/auth_helper.rb))
The `AuthHelper` has the following methods and are accessible throughout the application: 
- login:
  - Params  : `username`, `password`, optional `ip`, and optional `user_agent`
  - Returns : Login information as: `jwt`, `refresh_token` and `exp`
  - Note    : If the `username` and `password` combination don't validate to a valid `User` object, this will raise an error.
- refresh:
  - Params  : `jwt`, `refresh_token`, optional `ip`, and optional `user_agent`
  - Returns : Login information as: `jwt`, `refresh_token` and `exp`
  - Note    : This utilizes `TokenHelper.session_from_valid_refresh_token` and would raise an error if no session is valid.
- logout:
  - Params  : `jwt` token
  - Returns : `true`
  - Note    : This utilizes `TokenHelper.decode_token` and would update the session to `logged_out: true` if a `session` exists and returns `true`. Otherwise will raise an error

## Concerns
We also use the following concerns which are available for all controllers:
- The `JwtAuthenticatable` concern provide methods to authenticate users before accessing a given action in the controller
- The `RecordExceptionHandler` concern handles returning a JSON format for invalid records
- The `JwtExceptionHandler` concern handles exceptions for the JWT authentication mechanism
- The `AuthExceptionHandler` concern handles errors with use signing in and up

#### JwtAuthenticatable
This concern provides the following methods across the `controllers` to be used as `before_action` or `prepend_before_action` filters
- `authenticate_user!`
  - This filter requires a valid request `Authorization` header in the format `Authorization Bearer <jwt-token>`
  - It will stop the request and return a `401 Unauthorized` status if the `jwt-token` is invalid
  - Other, it sets a `current_user` and `current_session` variables for the `user` and `session` corresponding to the token
- `authenticate_user!`
  - This filter requires a valid request `Authorization` header in the format `Authorization Bearer <jwt-token>`
  - It will stop the request and return a `401 Unauthorized` status if the `jwt-token` is invalid
  - It will stop the request and return a `403 Forbidden` status if the user is not an admin
  - Other, it sets a `current_user` and `current_session` variables for the `user` and `session` corresponding to the token