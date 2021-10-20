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

## /users/:id
This page displays the user profile and bookshelves
* GET /users/:id
* POST /users/:id/game_shelves/:id

## /game_shelves/:id
This page displays the contents of a user's specific shelf
* GET /game_shelves/:id
* POST /game_shelves/:id
* DELETE /game_shelves/:id

## /games/:id
This page displays information, reviews, and a rating for a game
* GET /games/:id
* DELETE /games/:id

## /games/:id/reviews
This page displays the reviews for the selected game
* GET /games/:id/reviews
* POST /games/:id/reviews

## /genres
This page displays the game genres
* GET /genres

## /genres/:id
This page displays the games associated with a specific genre
* GET /genres/:id

## /reviews/:id
This page displays a form for adding or deleting reviews
* GET /reviews/:id
* PUT /reviews/:id
* DELETE /reviews/:id


