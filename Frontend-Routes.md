# User-facing routes

## /
This page displays the homepage
* GET /

## /login
This page displays the login form
* GET /login
* POST /login

## /signup
This page displays the signup form
* GET /signup
* POST /signup

## /user/:id
This page displays the user profile and bookshelves
* GET /user/:id

## /user/:id/shelves
This page displays the user's shelves
* GET /user/:id/shelves

## /shelves/:shelfId
This page displays the contents of a user's specific shelf
* GET /shelves/:shelfId
* POST /shelves/:shelfId
* PUT /shelves/:shelfId
* DELETE /shelves/:shelfId

## /games/:gameId
This page displays information, reviews, and a rating for a game
* GET /games/:gameId
* DELETE /games/:gameId

## /games/:gameId/reviews
This page displays the reviews for the selected game
* GET /games/:gameId/reviews

## /reviews/:reviewId
This page displays a form for adding or deleting reviews
* GET /reviews/:reviewId
* POST /reviews/:reviewId
* UPDATE /reviews/:reviewId
* DELETE /reviews/:reviewId


