# User Routes

## Create New User

Authorization token NOT required.  Creates a new user and returns a session token along with the user data.

`POST /user`

requires
```javascript
{
  email: String,
  username: String,
  password: String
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
  username: String
}
```