# Let’s Go API
> Outline of the DB models, routes, and general format of the **Let's Go** REST API

### Table of Contents
- [Database Models](#db-models)
- [Endpoints](#avaliable-endpoints)
  - [GET Requests](#get-endpoints)
  - [POST Requests](#post-endpoints)
  - [PUT Requests](#put-endpoints)
  - [DELETE Requests](#delete-endpoints)

---

## DB Models
- Event
- User

## Authorization
We handle authorization through JSON Web Tokens. These are passed through the `Authorization` request header in the format: `Authorization: Token {token}`. This is a slight variation from the standard `Authorization: Bearer {token}`, and may be changed in `v1`, but until then keep in mind that the header parser will __not__ not be able to parse tokens that are passed in a different way, and will throw an unauthorized exception.

#### Example
```javascript
const token = 12345;
fetch(URL, {
    Authorization: `Token ${token}`,
})
```

## Response
All endpoints return the response:
```javascript
{
  error: Boolean,
  message: String,
  data: Object
}
```

## Available Endpoints
Base URL: `/api/v0`

_*Note that endpoints with `IMPL` next to them are deployed, and endpoints with `TODO` next to them are yet to be deployed._

#### _GET_ Endpoints
- `GET /auth/:token` _IMPL_
  - token: Valid JWT
  - returns: JSON data dump of user

- `GET /events/public/:page` _IMPL_
  - page: Current page of events (PAGE_LIMIT = 40)
  - returns: List of public events

- `GET /events/byIDs` _TODO_
  - ids: List of event IDs
  - returns: List of event objects from IDs

- `GET /events/recommended/:page` _TODO_
  - page: Current page of events (PAGE_LIMIT = 40)
  - returns: List of recommended events

- `GET /events/nearby/:radius` _IMPL_
  - radius: Integer, Miles
    - min: **1**, max: **50**
  - returns: List of events within the provided radius
    
- `GET /events/search/:query` _IMPL_
  - query: Query string
  - returns: List of events matching the query

- `GET /events/attendees/:id` _IMPL_
  - id: Event ID
  - returns: List of attendees (user objects) of that event

#### _POST_ Endpoints
- `POST /auth/signup` _IMPL_
  - user: Valid User Object
  - returns: User that was saved to DB

- `POST /auth/login` _IMPL_
  - user:
    - email: Email of the user
    - password: Password
  - returns: Valid JWT of the user

- `POST /events/create-event` _IMPL_
  - event: Valid event object
  - returns: Event that was added to DB or failure

#### _PUT_ Endpoints
- `PUT /events/edit` _IMPL_
  - eventID: ID of the event to edit
  - fields: Array of fields to be updated
  - values: Array of values to be inserted into those fields

- `PUT /events/attend/` _IMPL_
  - eventID: ID of the event to attend
  - returns: Success status

- `PUT /auth/update` _IMPL_
  - fields: Array of fields to be updated
  - values: Array of values to be inserted into those fields

#### _DELETE_ Endpoints
- `DELETE /events` _IMPL_
  - eventID: ID of the event to delete