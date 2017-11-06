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
    isNull: bool,
    _id: ObjectId
}
```
_A `ProfileId` is an `ObjectId` that exists in the Profile Collection_

### Routes

#### Signup `POST /signup`
Body:
```js
{
    name: String,
    email: String,
    password: String,
    phoneNumber: String
}
```
Response:
```js
{
    
userId: String,
    profile: Profile,
    token: Token
}
```

#### Login `POST /login`
Body:
```js
{
    email: String,
    password: String
}
```
Response:
```js
{
    userId: ObjectId,
    name: String,
    phoneNumber: String,
    profile: Profile,
    token: Token
}
```
_Anything below here needs a token_
#### Get User's Profile `GET /profile/:userId`
Response:
```js
{
    profile: Profile
}
```
#### Update User's Profile `PUT /profile/:userId`
Body:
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
}
```
_each field is nullable, only update non null fields_
Response:
```js
{
    profile: Profile
}
```

#### Append new skills `PATCH /profile/:userId/skill`
```js
{
    newSkills: String[]
}
```
Response:
```js
{
    skills: String[]
}
```
_This will append to the skills list, PUT will replace_
