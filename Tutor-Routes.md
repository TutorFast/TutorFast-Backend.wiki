# Tutor Routes

## GET /tutor

This route does not require authorization.  Basic route to search tutors.

requires URL encoded
```javascript
{
  username: ?string,
  zipCode: ?number,
  subjects: ?[string],
  minWage: ?number,
  maxWage: ?number
}
```

returns
```javascript
{
  tutors: [User]
}
```