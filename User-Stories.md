# User Stories
## Sign Up
* As an unregistered user, I want to be able to sign up for The Guild via a sign-up form.
  * When I'm on the /sign-up page:
    * I would like to be able to enter my email, username, and password on a sign-up form.
      * I would like the website to re-direct me upon successful completion of the sign-up form.
        * So that I can access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.
## Log in
* As a registered user, I want to be able to log in to The Guild via a log-in form.
  * When I'm on the /sign-in page:
    * I would like to be able to enter my email and password on a clearly laid out form.
      * I would like the website to log me in upon successful completion of the sign-in form.
        * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.
## Demo User
* As an unregistered and unauthorized user, I would like a clear and easy to find button on both the /signup and /login pages that allows me to visit the site as a guest without signing up or logging in.
  * When I'm on either the /signup or /login pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.
## Log out
* As a logged in user, I want to be able to easily log out through the navigation bar
    * I want to be able to log out on any page:
        * After logging out, I want to be redirected to the home 

## Games
### Read
* As a logged in or logged out user, a user should be able to view the game library
    * When I'm on the "/" page:
        * I want to see the most popular genres and a few games included
        * When I click on a game, I want to be taken to a page (/games/:gameId?) dedicated to that game that 
          will display all the information associated with that game (name, ratings, reviews, description, 
          genre, image)
    * When I use the search bar:
        * I should be able to search for keywords that return a list of games containing those keyword
          * If the searched string matches a single game name, I want to be redirected to that games landing 
            page (/games/:gameId)
          * If the searched string partially matches any game name, I want to be redirected to the results page 
            (games/results/:searchedTerm?) that shows list of games with matching name to search term
          * If the searched string does not match any games, I want to be redirected to the results page that 
            shows a message of "no games found"
### Update
* As a logged in user, I want to be able to add a game to a game shelf from that game's landing page
    * When I'm on a games landing page (/games/:gameId)
       * I should see a "add game to shelf" button
       * When I click that button, a dropdown menu appears showing all my current shelves
          * I should be able to select a shelf then hit an "add to shelf" button and have that game added to that shelf
       * If the game is already on that shelf, I should see an error message saying "game already exists on this shelf"
       * If the game is successfully added to that shelf, I should see a confirmation message saying "game added to shelf!"

### Create/Update/Delete
* No user should be able to add, or remove games to the library

## Game Shelves
### Read
* As a logged out user, I want to have no access to game shelves
   * If I try to access any game shelf, I will be redirected to the login page. (/login)
* As a logged in user, I want to be able to see and click on each of my shelves
   * I would like to be able to see the 3 default shelves (have played, am playing, will play) (/users/:id/shelves)
### Create
* As a logged in user, I would not be able to create new shelves
   * When I'm looking at my shelves (users/:id/shelves) there will be a button that says "create new shelf" that opens a form that asks for a "Shelf Name" and when that form is submitted, redirects you to that newly created shelf's landing page (/users/:id/shelves/:id)
### Update
* As a logged in user, I would like to be able to change a shelf's name
   * I would see a an "edit" next to each shelf name that when clicked, 
### Delete
* As a logged in user, I would like to be able to delete shelves
   * All shelves will have a "delete shelf" button that when clicked, removes that shelf from the database
  

## Reviews
### Read
* As a logged out user, I can read reviews but not post them
   * When you go to a game's landing page, when I click on the button that says "leave a review" I get rerouted to the login page
* As a logged in user, I can read reviews (games/:id/reviews)
### Create
* As a logged in user, I can post reviews and rate games (/games/:id/reviews)
   * When I am at a game's landing page, I can click a button that says "leave a review" and the form pops up with a selectable rating out of 5 and a text input box where I can write my review
### Delete
* As a logged in user, I can delete reviews and ratings (/games/:id/reviews/:id)
   * When I'm at a review's landing page, I can click a button that says "delete comment" that removes the comment from the database


## Shelving Games
### Read
* As a logged in user, I can see games on shelves
### Create
* As a logged in user, I can add games to a specific shelf from the game's landing page (/games/:id)
   * When I am at a games landing page, I can click a button that says "add game to shelf"
      * When I click that button, a dropdown list of my current shelves shows up and I can select one of my shelves and click a "submit" button that adds that game to the selected list
### Delete
* As a logged in user, I can delete games from shelves and delete custom shelves
   * When I am at a shelf's landing page, each game on that list will have a button that says "remove game from list" that when clicked, removes the game from the list




 





