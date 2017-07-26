# Card Routes

## POST /user/card
Requires authentication.  Set or reset user's credit card information.

requires
```javascript
{
  cardToken: String,
}
```

returns
```javascript
{
  message: String,
  user: User,
}
```

## DELETE /user/card
Requires authentication.  Unset user's credit card information.

returns
```javascript
{
  message: String,
  user: User,
}
```