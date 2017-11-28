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
    data: {
        name: String,
        email: String,
        password: String,
        phoneNumber: String
    }
}
```
Response:
```js
{
    data: {
        token: String,
        id: ObjectId,
        type: String
    },
    relationships: {
        profile: {           
            location: {
                longitude: Float,
                latitude: Float 
            },
            skills: String[],
            about: String,
            education: String,
            birthdate: Date,
            isNull: bool,
            id: ObjectId,
            type: String
        }
    }
}
```

#### Login `POST /login`
Body:
```js
{
    data: {
        email: String,
        password: String
    }
}
```
Response:
```js
{
    data: {
        attribute : {
            phoneNumber: String,
            name: String,
            token: String
        },
        id: ObjectId,
        type: String
    },
    relationships: {
        profile: {           
            data: {
                attributes: {            
                    location: {
                        longitude: Float,
                        latitude: Float 
                    },
                    skills: String[],
                    about: String,
                    education: String,
                    birthdate: Date,
                    isNull: bool,
                },
                id: ObjectId,
                type: String
            },
            relationships: {
                education: [{

                }],
                expirience: [{

                }],
                skills: [],
                occupation: [{

                }]
            }
        }
    }
}
```
_Anything below here needs a token_
#### Get User's Profile `GET /profile/:userId`
Response:
```js
{
    data: {           
        location: {
            longitude: Float,
            latitude: Float 
        },
        skills: String[],
        about: String,
        education: String,
        birthdate: Date,
        isNull: bool,
        id: ObjectId,
        type: String
    }
}
```
#### Update User's Profile `PUT /profile/:userId`
Body:
```js
{
    data: {           
        location: {
            longitude: Float,
            latitude: Float 
        },
        skills: String[],
        about: String,
        education: String,
        birthdate: Date,
        isNull: bool,
        id: ObjectId,
        type: String
    }
}
```
_each field is nullable, only update non null fields_
Response:
```js
{
    data: {           
        location: {
            longitude: Float,
            latitude: Float 
        },
        skills: String[],
        about: String,
        education: String,
        birthdate: Date,
        isNull: bool,
        id: ObjectId,
        type: String
    }
}
```

#### Append new skills `PATCH /profile/:userId/skill`
```js
{
    data: [{
        name: String,
        id: String, //JSON API Requires this, but it doesn't make sense
        type: String
    }]
}
```
Response:
```js
{
    data: [{
        name: String,
        id: String, //JSON API Requires this, but it doesn't make sense
        type: String
    }]
}
```
_This will append to the skills list, PUT will replace_

### Skill

### Chat

The routes for Chat Functionality

#### Create new







/profiles/:userId ❌ 
/users/:userId/profile ✔️


