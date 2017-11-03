### Schema

#### User
```js
{
    name: String,
    email: String,
    password: String,
    phone#: nullable String,
    profile: profileId,
    _id: ObjectId
}
```

#### Profile
```js
{
    location: {
        longitude: Float,
        latitude: Float 
    },
    skills: String[],
    about: String,
    education: String,
    birthdate: Date,
    _id: ObjectId
}
```
_A `ProfileId` is an `ObjectId` that exists in the Profile Collection_

### Routes

#### Signup `POST /signup`
Body:
```js
{
}
```

#### Login `POST /login`
```js
{
}
```
Response:
```js
{
}
```

#### Get User's Profile `GET /profile/:userId`
Response:
```js
{
}
```
#### Update User's Profile `PUT /profile/:userId`
Body:
```js
{
}
```
Response:
```js
{
}
```
