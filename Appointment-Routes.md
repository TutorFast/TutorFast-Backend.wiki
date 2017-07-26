# Appointment Routes

## POST /appointment
Requires authentication by a user with a registered card.  Creates a proposed appointment between `startDate` and `endDate`, at `location` with `tutor`.

requires
```javascript
{
  tutor: string,
  startDate: Date,
  endDate: Date,
  location: string,
}
```

returns
```javascript
{
  message: string,
  appointment: Appointment,
}
```