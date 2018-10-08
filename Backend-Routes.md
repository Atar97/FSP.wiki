# HTML
- `GET /StaticPagesController#root`

# API Endpoints

## `users`
- `POST /api/users`

## `session`
- `POST /api/session` -login
- `DELETE /api/session` -logout

## `routes`
- `GET /api/routes` -all routes for route index page
- `GET /api/routes/:id` -route show page
- `POST /api/routes` -create a route
- `DELETE /api/routes/:id` -delete a route
- `PATCH /api/routes/:id` -update a route

## `workouts`
- `GET /api/:user_id/workouts` -all workouts for route index page
- `GET /api/:user_id/workouts/:id` -route show page
- `POST /api/:user_id/workouts` -create a route
- `DELETE /api/:user_id/workouts/:id` -delete a route
- `PATCH /api/:user_id/workouts/:id` -update a route

## `friends`
- `GET /api/friends/` -grab all the friends
- `POST /api/:user_id/friends` -create a new friend connection
- `DELETE /api/friends/:id` -delete a friend connection

## `comments`
- `GET /api/:commentable_id/comments/` -grab all the comments for a route or workout
- `POST /api/:commentable_id/comments` -create a new friend connection
- `DELETE /api/comments/:id` -delete a comment

## `Maps`
- `GET /google_maps_api`
