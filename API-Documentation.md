# Let’s Go API Outline
> Outline of the DB models, routes, and general format of the Let's Go REST API

Table of Contents
- [Database Models](#db-models)
- [Endpoints](#avaliable-endpoints)
  - [GET Requests](#get-routes)
  - [POST Requests](#post-routes)
  - [PUT Requests](#put-routes)

---

## DB Models
- Event
- User

## Avaliable Endpoints
Base URL: `/api/v0`

#### _GET_ Routes
- `GET /auth:token`
  - token: Valid JWT
  - returns: JSON data dump of user
- `GET /events`
  - returns: List of public events
- `GET /events/nearby:radius`
  - radius: Integer, Miles
    - min: **1**, max: **50**
  - returns: List of events within the radius
    
- `GET /api/events/search:query`
  - query: Query string
  - returns: List of events matching the query

#### _POST_ Routes
- `POST /auth/signup`
- `POST /auth/login`
- `POST /events/create`
- `POST /events/delete`

#### _PUT_ Routes
- `PUT /events/edit`
- `PUT /events/attend`
- `PUT /auth/update:field`