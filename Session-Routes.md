# Session Routes

## Create New Session

Authentication NOT required.  Returns a token for the user email if the password is correct.

`POST /session`

requires
```javascript
{ 
  email: String,
  password: String
}
```

returns
```javascript
{
  token: String
}
```