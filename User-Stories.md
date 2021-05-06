
[](#login)Login
---------------

As an **unauthorized user**, I want to **be able to login to the website via a form**, so that I can **access my private information**.

### [](#flashcard)flashcard

*   Will the user enter a username or an email address to login?
    *   User will login via email and password
*   What routes should we use for login?
    *   User will login via `/users/login` route
*   Where should the user be redirected after login?
    *   User will be redirected to the `/` homepage
*   Will we allow OAuth authentication via a third party?
    *   Not yet -- maybe in a future story
*   What happens if the user doesn't exist yet?
    *   Display the message `Login Failed For The Password and Email`
*   What happens if the user enters the wrong password?
    *   Display the message `Login Failed For The Password and Email`
*   Should this story include allowing a user to reset their password?
    *   Not yet -- maybe in a future story
*   Should logging in use session-based or use token-based authentication?
    *   We will use session-based auth

### [](#acceptance-criteria)Acceptance Criteria

1.  **Given** that I'm a logged-out user and
    *   **When** I'm on the `/users/login` route
    *   **Then** there will be a login form with an email and password field and a "Login" button to submit the form.
2.  **When** I try to fill out the form with an invalid email and password combination and press Enter or press the "Login" button
    *   **Then** at the top of the form, "I will see a Login Failed For The Password and Email"`
3.  **When** I try to fill out the form with an email that doesn't exist in the system and press Enter or press the "Login" button
    *   **Then** at the top of the form, I will "Login Failed For The Password and Email"`
4.  **When** I try to fill out the form with a valid email and password and press Enter or press the "Login" button
    *   **Then** I will be redirected to the homepage at the `/` route.
5.  **Given** that I am a logged-in user
    *   **When** I refresh the homepage at the `/` route
    *   **Then** I will still be logged in
6.  **Given** that I am a logged-out user
    *   **When** I try to navigate to the homepage at the `/` route
    *   **Then** I will be redirected to the `/users/login` route

[](#signup)Signup
-----------------

As an **unauthorized user**, I want to **be able to sign up for the website via a signup form**, so that I can **access Fitness Overflow**.

### [](#flashcard-1)flashcard

*   Will the user enter a username and an email address to signup?
    *   Yes, a username, email, and password is required for signup
*   Will we confirm their password during signup?
    *   Yes, the password will be compared with the 'confirm password' field
*   What routes should we use for signup?
    *   The /users/signup route will be used for signup
*   Where should the user be redirected after signup?
    *   The user will be redirected to the homepage after signup
*   What happens if the user with the username or email already exists?
    *   If the user already exists, we will throw an error saying the email address is already in use 
*   What happens if the user enters the wrong password confirmation?
    *   If the user enters a wrong password confirmation we will throw an error saying 'Confirm Password does not match Password'

### [](#acceptance-criteria-1)Acceptance Criteria

1.  **Given** that I'm a user who has not signed up yet and
    *   **When** I'm on the `/users/signup` route
    *   **Then** there will be a signup form with an email, username, and password field and a "Sign Up" button to submit the form.
2.  **When** I try to fill out the form with an email or username that already exists with a valid password and press Enter or press the "Sign Up" button
    *   **Then** at the top of the form, I will see a red message `User with that email or username already exists.`
3.  **When** I try to fill out the form with a password that lacks an uppercase letter, a lowercase letter, a number or a special character and press Enter or press the "Sign Up" button
    *   **Then** at the top of the form, I will see a red message `Password must contain an uppercase and lowercase letter, number and special character .`
4.  **When** I try to fill out the form with a valid email, username, and password and press Enter or press the "Sign Up" button
    *   **Then** I will be redirected to the homepage at the `/` route.
5.  **Given** that I am a user that just signed up
    *   **When** I refresh the homepage at the `/` route
    *   **Then** I will still be logged in

[](#demo-user)Demo User
-----------------------

As a **first-time user who just wants to demo Worldly**, I want to **be able to try out the site with a demo user login via a single button click on the login and signup form**, so that I can **access Worldly without having to go through the trouble of creating a new account**.

### [](#flashcard)flashcard
*   How do I make sign in as a demo user?
    *   A demo user is filled into the login form by default.
*   What can I do as a demo user?
    *   A demo user should be able to have full access to general user tools.


### [](#acceptance-criteria)Acceptance Criteria
1.  **Given** that I want to login without signing up to Worldly with an account
    *   **When** I click the 'login' button on the login page
    *   **Then** I will be given full access to Worldly



[](#logout)Logout
-----------------

As a **logged-in user**, I want to **logout via a button on the navigation bar**, so that I can **hide my account information to the rest of the users on this device**.

### [](#flashcard)flashcard
*   What routes should we use for logout?
    *   The 'users/logout' route will be used to logout
*   Where should the user be redirected for logout?
    *   The user will be redirected to the '/users/login' route when logging out
*   Where will the logout button be shown?
    *   The logout button will be shown in the top right-hand corner of every page

### [](#acceptance-criteria)Acceptance Criteria
1.  **Given** that I'm a logged in user
    *   **When** I click on the logout button in the top right-hand corner
    *   **Then** the '/users/logout' route will be used
2.  **When** '/users/logout' route is used
    *   **Then** The users authentication will be revoked and they will be redirected to the '/users/login' route


[](#see-all-the-flashcard)See all Flashcard Repos
-----------------------------------------

As a **logged-in user**, I want to **see all the flashcard repos that users have created as a list on the profile page**.

### [](#flashcard)Flashcard repos
*   What route should show all of the flashcard Repos?
    *   The '/profile.' route should display all the flashcards repos owned by the use

### [](#acceptance-criteria)Acceptance Criteria
1.  **Given** that I'm a logged in user
    *   **When** I'm on the '/' route
    *   **Then** all of the flashcard repos will be displayed on the profile page
2.  **Given** that I am on the '/' route
    *   **When** there are flashcard to be displayed
    *   **Then** the flashcard will be ordered by newest first


[](#search-for-flashcard)Search for Other flashcard repos
-----------------------------------------
As a logged in user, I want to be able to search flashcard repos by keyword that fulfill my search criteria and suggest repos.

### [](#flashcard)flashcard
*   What route is used to display matching flashcard?
    *   The /api/search route will be used query the database for matching flashcard
*   How should the flashcard repos be queried?
    *   Any flashcard repos that have a title that includes the search term will be shown.
*   What order should the matching flashcard repos be displayed in?
    *   Matching flashcard repos will be displayed by newest first
*   Will searching for flashcard repos require a page refresh?
    *   No, the page will use AJAX to update the flashcard repos to only show the matching flashcard repos


### [](#acceptance-criteria)Acceptance Criteria
1.  **Given** that I'm a logged in user on the '/' route
    *   **When** I type in a keyword that matches in the search bar and click search
    *   **Then** the database  will be queried to find matching flashcard and display them on the same page
2.  **When** a list of flashcard is being displayed
    *   **Then** the flashcard will be ordered by newest first



[](#create-a-Flashcard)Create a Flashcard
---------------------------------

As a **logged-in user**, I want to **create a Flashcard repo via a form, so that I can **ask flashcard to other users**.

*   What route should be used to create a Flashcard?
    *   We will use the '/flashcard/ask' route to create a Flashcard
*   Should the page be redirected after creating a Flashcard?
    *   Yes, redirect to the main page
*   Should we confirm that flashcard have content filled in?
    *   Yes, all content should be required to be filled in.

### [](#acceptance-criteria)Acceptance Criteria
1.  **Given** that I'm a logged in user on the '/' route
    *   **When** I click the 'Ask a Flashcard' button on the top of the page
    *   **Then** I will be redirected to the '/flashcard/ask' page and given a form to fill out
2.  **Given** that I am on the '/flashcard/ask' page
    *   **When** I fill in all of the form elements and click the 'Post Flashcard' button
    *   **Then** The Flashcard will be created and I will be redirected to the main page
3.  **Given** that I have not completely filled out the 'create Flashcard' form
    *   **When** click the 'Post Flashcard' button
    *   **Then** an error will be thrown displaying the inputs that we left blank

[](#edit-a-Flashcard)Edit a Flashcard
-----------------------------

As a **logged-in user**, I want to **be able to edit my own Flashcard that I created and show others that I edited it**, so that I can **better convey my thoughts and let others know that my thoughts may have changed**.



### [](#flashcard)flashcard
*   What route should be used to edit posts?
    *   The /Flashcard/FlashcardId/edit route
*   Who should be allowed to edit posts?
    *   Only the user who created the post



### [](#acceptance-criteria)Acceptance Criteria
1.  **Given** that I'm a logged in user on a flashcard page
    *   **When** I click the 'edit' button at the bottom of the Flashcard
    *   **Then** I will be redirected to the '/Flashcard/FlashcardId/edit' page and given a form to fill out
2.  **Given** that I am on the '/Flashcard/FlashcardId/edit' page
    *   **When** I modify the form elements and click the 'Edit Flashcard' button
    *   **Then** I will be redirected to the edited Flashcard


[](#delete-a-Flashcard)Delete a Flashcard
---------------------------------

As a **logged-in user**, I want to **be able to delete my own Flashcard**, so that I can **retract my thoughts from the rest of the users so none of the users in Fitness Overflow can see it anymore, including myself**.

### [](#flashcard)flashcard
*   What route should be used to delete a post?
    *   The /Flashcard/FlashcardId/delete route
*   Who should be allowed to deleted a post?
    *   Only the user who created the post should be able to delete it
*   Will the user be redirected after deleting a Flashcard?
    *   Yes, the user will be redirected to the home page

### [](#acceptance-criteria)Acceptance Criteria
1.  **Given** that I'm a logged in user on a flashcard page
    *   **When** I click the 'delete' button at the bottom of the Flashcard
    *   **Then** a I will be redirected to a page to confirm the deletion
2.  **Given** I want to delete the Flashcard
    *   **When** I click 'yes'
    *   **Then** The Flashcard will be deleted and I will be redirected to the homepage
3.  **Given** I don't want to delete the Flashcard
    *   **When** I click 'cancel'
    *   **Then** The Flashcard will not be deleted and I will be put back on the main page


