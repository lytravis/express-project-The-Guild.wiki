# API Routes
This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Games
* GET /games
* GET /games/:gameId
* GET /games/:genreId

## Reviews
* GET /games/:gameId/reviews
* POST /games/:gameId/reviews
* PUT /games/:gameId/reviews/:reviewId
* DELETE /games/:gameId/reviews/:reviewId

## Game Shelves + Play Status
* GET /users/:userId/gameshelves
* GET /users/:userId/gameshelves/:gameshelfId
* POST /users/:userId/gameshelves
* PUT /users/:userId/gameshelves/:gameshelfId
* DELETE /users/:userId/gameshelves/:gameshelfId




