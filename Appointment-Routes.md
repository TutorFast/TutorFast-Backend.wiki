# Appointment Routes

## GET /appointment
Requires authentication.  Gets all appointments involving users both as a learner and as a tutor.

returns
```javascript
{
  asTutor: Array<Appointment>,
  asLearner: Array<Appointment>,
}
```

## GET /appointment/:appointmentId
Requires auth.  Fetch an appointment that has the logged in user as the tutor or learner in the appointment.

```javascript
{
  appointment: Appointment,
  message: string,
}
```

## POST /appointment
Requires authentication by a user with a registered card.  Creates a proposed appointment between `startDate` and `endDate`, at `location` with `tutor`.

requires
```javascript
{
  tutor: string,
  startDate: Date,
  endDate: Date,
  location: string,
  subject: string,
}
```

returns
```javascript
{
  message: string,
  appointment: Appointment,
}
```

## POST /appointment/approve/:appointmentId
Requires authentication as a tutor.  Approves an appointment.  This triggers billing of the involved learner.

returns
```javascript
{
  message: string,
  appointment: Appointment,
}
```

## POST /appointment/reject/:appointmentId
Requires authentication as a tutor.  Rejects an appointment.

returns
```javascript
{
  message: string,
  appointment: Appointment,
}
```
