# API Routes
This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Games
* GET /games
* GET /games/:id
* GET /games/:genreId

## Reviews
* GET /games/:id/reviews
* POST /games/:id/reviews
* PUT /games/:id/reviews/:id
* DELETE /games/:id/reviews/:id

## Game Shelves + Play Status
* GET /users/:id/shelves
* GET /users/:id/shelves/:game_shelfId
* POST /users/:id/shelves
* PUT /users/:id/shelves/:game_shelfId
* DELETE /users/:id/shelves/:game_shelfId




