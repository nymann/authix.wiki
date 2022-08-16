Notes based on: <https://www.youtube.com/watch?v=SLc3cTlypwM>

## Take aways

- JWT is pronounced 'jot'
- A JWT consists of header, body and signature separated by `.`'s, each "section" is base64 encoded.
- Store the token in the Authorization header as `JWT {encoded jwt token}`
  - _You could also use `Bearer` instead of `JWT` here, but using JWT signifies more clearly what it is._
- Use Refresh tokens, to generate new JWT's from.
  - Refresh tokens are meant to last week/months, JWT tokens only minutes (1 hour is a really long time).
- No reason to store JWT's in persistant storage.
- Store Refresh tokens in persistant storage.
- Encode the JWT with the user object including roles.
- Use RSA pub/private key pair as the algorithm
  - This way other services can verify the JWT using the public key.
  - Thereby no reason to call `/users/verify`, since each service can just have a dependency, that verifies the JWT.

### How do we logout?

By deleting the refresh token from persistant storage. We avoid generation of new tokens.

- Have a big "logout all" users in case of breach that deletes all refresh token.

#### Can we revoke JWTs that have not yet expired on logout?

Sort off.

Since each JWT comes with an expiration time `exp`, and we know the time to live for each new generated token.
We can conclude the following:

```
token time to live configured to: 5 minutes
Todo Service: is just a service that uses the Users API for auth.

{
  "user_id": "5ab704d7-33ce-493e-b7b3-27e5d0369ce5",
  "email": "john.doe@example.org",
  "refresh_token": "d6b3596c-3b17-41d1-8015-8119f3b71957"
}

[11:50:00] John hits logout: POST /users/logout
[11:50:00] Users API: Broadcast that 5ab704d7-33ce-493e-b7b3-27e5d0369ce5 revoked their Refresh token
[11:50:01] Todo Service: OK I will invalidate tokens from user 5ab704d7-33ce-493e-b7b3-27e5d0369ce5 which has an expiration time before 11:55:00
[11:53:00] Todo Service: Received a request JWT from John with an expire time 11:53:00, DENY.
[11:53:30] Todo Service: Received a request JWT from John with an expire time 11:56:10, ACCEPT.
```

### How and when do we generate the refresh token?

When hitting `POST /login` we generate a new refresh token and persist it (fx database), and return the refresh token.
The refresh token could then be saved as a cookie on the frontend.

### How do we delete users?

Since we no longer have foreign key associations to `user_id`, how do we make sure that once we delete a user in the user API that other services also delete relevant stuff?

#### Delete Service Solution

Create a service that calls delete with that user_id on other services.

#### User Events Solution

You call `DELETE /users/<user_id>`, and the User API then broadcasts events, that other API's can subscribe to (fx via eg webhook).
Make sure to protect the webhooks xd

##### Transactions

We can add transactions to this, that calls all the webhooks first, and then afterwards delete the user from the user api if all calls succeeds.

### How do we let other services know our JWT public key?

#### Solution A, shared public key file

One solution would just be to share the public key file. But if we want to rotate our keys it becomes a problem

#### Solution B, /users/public_keys

Have an endpoint that contains a associate array of keys, this also makes key rotation easier for clients to handle, since we SOME HOW should be able to see which key was used to encode the JWT with.
