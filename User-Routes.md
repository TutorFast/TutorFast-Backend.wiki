# User Routes

## Create New User

Authorization token NOT required.  Creates a new user and returns a session token along with the user data.

`POST /user`

requires
```javascript
{
  email: String,
  username: String,
  password: String,
  isTutor: ?Boolean,
  subjects: ?Array<String>,
  zipCode: ?Number,
  wage: ?Number,
}
```

returns
```javascript
{
  token: String,
  user: {
    _id: String,
    email: String,
    username: String
    isTutor: Boolean,
    subjects: Array<String>,
    zipCode: Number,
    wage: Number,
  }
}
```

## Get User

Authorization required.  Returns the given tokens user information.

`GET /user`

returns
```javascript
{
  _id: String,
  email: String,
  username: String,
  isTutor: Boolean,
  subjects: Array<String>,
  zipCode: Number,
  wage: Number,
}
```

Get single user.  requires auth.

`GET /user/:userId`

returns
```javascript
{
  user: User,
  message: string,
}
```


## Delete User

Authorization required.  Deletes the user account if the password of the account associated with the provided authorization token is provided. 

`DELETE user/`

requires
```
{
  password: String
}

returns
```javascript
{
  user: User,
  message: String
}
```

## Update User
Authorization required.  If the field exists in the User model, update that field with the given value.  Fields that are not part of the user model will be ignored.

`PATCH /user`

requires
```javascript
{
  username: ?String,
  email: ?String,
  password: ?String,
  isTutor: ?Boolean,
  subjects: ?Array<String>,
  zipCode: ?Number,
  wage: ?Number,
}
```

returns
```javascript
{
  user: User
}
```