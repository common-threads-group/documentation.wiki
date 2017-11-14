1) Get an auth token using:
`POST /gatekeeper/v1/oauth2/token`
Request
```js
{
  "client_id": <id>,
  "client_secret": <secret>,
  "grant_type":"client_credentials"
}
```
**Response**
```js
{
    "token_type": "Bearer",
    "access_token": <token>
}
```

2) Create the Account
`POST /gatekeeper/v1/accounts`
Header
```
Content-Type:application/json
Authorization:bearer <token>
```
Body
```js
{
  "account": {
  	"username": "test",
  	"password": "1234",
  	"email": "test@test.com"
  }
}
```
**Response**
```js
{
    "account": {
        "username": "test",
        "email": "test@test.com",
        "created_by": "5a02944ad05605078a17da82",
        "_id": "5a0a642979976414d1f888d1",
        "_stat": {
            "created_at": "2017-11-14T03:34:01.677Z"
        },
        "scope": [],
        "enabled": true
    }
}
```
_we can now use that \_id to create a user_

3) Create the user
`POST /v1/user/:accountId`
Header
```
Content-Type:application/json
Authorization:bearer <token>
```
Body
```js
{
    data: {
      firstName: String,
      lastName:  String,
      city: String,
      state: String,
      radius: Number,
    }
}
```
**Response**
```js
{
    data: {
        id: user._id,
        type: String
    },
    relationships: {
        profile: {
            attributes: profile,
                id: profileId,
                type: "Profile"
        }
    }
}
```



