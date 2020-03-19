# Let’s Go API Outline
> Outline of the DB models, routes, and general format of the Let's Go REST API

Table of Contents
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
All Javascript Web Tokens are to be sent in the `Authorization` request header in the format: `Authorization: Token yourToken`

The header parser will __not__ not be able to parse tokens that are passed in a different way, and will throw an unauthorized exception.

## Avaliable Endpoints
Base URL: `/api/v0`

#### _GET_ Endpoints
- `GET /auth/:token`
  - token: Valid JWT
  - returns: JSON data dump of user

- `GET /events/public/:page`
  - page: Current page of events (PAGE_LIMIT = 40)
  - returns: List of public events

- `GET /events/nearby/:radius`
  - radius: Integer, Miles
    - min: **1**, max: **50**
  - returns: List of events within the provided radius
    
- `GET /events/search/:query`
  - query: Query string
  - returns: List of events matching the query

- `GET /events/attendees/:id`
  - id: Event ID
  - returns: List of attendees (user objects) of that event

#### _POST_ Endpoints
- `POST /auth/signup`
  - user: Valid User Object
  - returns: User that was saved to DB

- `POST /auth/login`
  - user:
    - email: Email of the user
    - password: Password
  - returns: Valid JWT of the user

- `POST /events/create-event`
  - event: Valid event object
  - returns: Event that was added to DB or failure

#### _PUT_ Endpoints
- `PUT /events/edit`
  - eventID: ID of the event to edit
  - fields: Array of fields to be updated
  - values: Array of values to be inserted into those fields

- `PUT /events/attend/`
  - eventID: ID of the event to attend
  - returns: Success status

- `PUT /auth/update`
  - fields: Array of fields to be updated
  - values: Array of values to be inserted into those fields

#### _DELETE_ Endpoints
- `DELETE /events`
  - eventID: ID of the event to delete