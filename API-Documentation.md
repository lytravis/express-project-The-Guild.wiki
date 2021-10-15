# API Routes
This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Games
* GET /games
* GET /games/:id
* GET /games/:genreId

## Reviews
* GET /games/:gameId/reviews
* POST /games/:gameId/reviews
* PUT /games/:gameId/reviews/:id
* DELETE /games/:gameId/reviews/:id

## Game Shelves + Play Status
* GET /users/:userId/shelves
* GET /users/:userId/shelves/:game_shelfId
* POST /users/:userId/shelves
* PUT /users/:userId/shelves/:game_shelfId
* DELETE /users/:userId/shelves/:game_shelfId




