# Let’s Go API Outline
> Outline of the DB models, routes, and general format of the API

## DB Models
- User
- Event
- Messages

## Avaliable Endpoints
Base URL: `/api`

#### _GET_ Routes
- `GET /api/user:token`
- `GET /api/events`
- `GET /api/events/nearby:radius`
- `GET /api/events/search:query`

#### _POST_ Routes
- `POST /api/user/signup`
- `POST /api/user/login`
- `POST /api/events/create`
- `POST /api/events/delete`

#### _PUT_ Routes
- `PUT /api/events/edit`
- `PUT /api/events/attend`
- `PUT /api/user/update:field`