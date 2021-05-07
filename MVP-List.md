<div class='title'>Most Viable Product</div>


# Feature List

## 1. Hosting on Heroku
- Hosted on a live link that never sleeps

## 2. New account creation, login, and guest/demo login
- Users can sign up, sign in, log out
- Users can access, upon authorization, their questions repo and the questions to those repos and be able to manage them
- Users can use a demo login to try the site
- Users will have the option to remember login id using local storage
- User will see error messages if they fail any of the login, signup validations
- Non authorized users will be redirected to a login/signup landing page
- Upon signup page redirects to logged in landing page
- If logged in user goes to signup route he will be redirected to logged in landing page

## 3. User FlashCard Management
- An authenticated user can  create a flashcard repo  in which a user can create multiple Q/A flashcards
- An authenticated user can delete a flashcard repo and cascade delete all Q/A that belong to that repo
- User can view can view all flashcard repos that belong to the authenicated user
- An authenticated user can create,edit, and delte questions in an owned repo
- All changes will be auto updated after a delay to the database

## 4. FlashCard Study
- A logged in user can study a flashcard repo owned by any user
- A logged user can flip from study to watch for the different sides of the flashcards
- The flashcard is displayed in markdown
- A logged in user can also do an 'auto study' option that cycles through the flashcards
- All questions will be displayed after the flashcard component as a list
- All questions can be toggle to display markdown or regular content

## 5. Profile
- Users can see all of the flashcard repos that are owned.
- Each repo is displayed as a card with options that redirect to editing the card or studying the card


## 7. Search bar
- Logged in users can search for flashcard repo
- Clicked on will redirect you to the the detail page of the event
- The search bar has an autosuggest feature that displays five repos that satisfy the regular expression
