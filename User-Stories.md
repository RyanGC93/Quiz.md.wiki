
[](#login)Login
---------------

As an **unauthorized user**, I want to **be able to login to the website via a form**, so that I can **access my private information**.

### [](#FlashCard)Flash Card

*   Will the user enter a username or an email address to login?
    *   User will login via email and password
*   What routes should we use for login?
    *   User will login via `/auth/login` route
*   Where should the user be redirected after login?
    *   User will be redirected to the `/` homepage
*   Will we allow OAuth authentication via a third party?
    *   Not yet -- maybe in a future story
*   What happens if the user doesn't exist yet?
    *   Display the message `Login Failed For The Password and Email`
*   What happens if the user enters the wrong password?
    *   Display the message `Login Failed For The Password and Email`
*   Should this application include allowing a user to reset their password?
    *   Not yet -- maybe in a future story
*   Should logging in use session-based or use token-based authentication?
    *   We will use session-based auth

### [](#acceptance-criteria)Acceptance Criteria

1.  **Given** that I'm a logged-out user and
    *   **When** I'm on the `/auth/login` route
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
    *   **Then** I will be redirected to the `/auth/login` route

[](#signup)Signup
-----------------

As an **unauthorized user**, I want to **be able to sign up for the website via a signup form**, so that I can **access QuizMd**.

### [](#FlashCard-1)FlashCard

*   Will the user enter a username and an email address to signup?
    *   Yes, a username, email, and password is required for signup
*   Will we confirm their password during signup?
    *   Yes, the password will be compared with the 'confirm password' field
*   What routes should we use for signup?
    *   The /auth/signup route will be used for signup
*   Where should the user be redirected after signup?
    *   The user will be redirected to the homepage after signup
*   What happens if the user with the username or email already exists?
    *   If the user already exists, we will throw an error saying the email address is already in use 
*   What happens if the user enters the wrong password confirmation?
    *   If the user enters a wrong password confirmation we will throw an error saying 'Confirm Password does not match Password'

### [](#acceptance-criteria-1)Acceptance Criteria

1.  **Given** that I'm a user who has not signed up yet and
    *   **When** I'm on the `/auth/signup` route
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

### [](#FlashCard)Flash Card
*   How do I sign in as a demo user?
    *   A demo user has a 'demo login' button and signs in with demo credentials.
*   What can I do as a demo user?
    *   A demo user should be able to have full access to general user tools.


### [](#acceptance-criteria)Acceptance Criteria
1.  **Given** that I want to login without signing up to Worldly with an account
    *   **When** I click the 'login' button on the login page
    *   **Then** I will be given full access to Worldly



[](#logout)Logout
-----------------

As a **logged-in user**, I want to **logout via a button on the navigation bar**, so that I can **hide my account information to the rest of the users on this device**.

### [](#FlashCard)Flash Card
*   What routes should we use for logout?
    *   The 'auth/logout' route will be used to logout
*   Where should the user be redirected for logout?
    *   The user will be redirected to the '/auth/login' route when logging out
*   Where will the logout button be shown?
    *   The logout button will be shown in the top right-hand corner of every page

### [](#acceptance-criteria)Acceptance Criteria
1.  **Given** that I'm a logged in user
    *   **When** I click on the logout button in the top right-hand corner
    *   **Then** the '/auth/logout' route will be used
2.  **When** '/auth/logout' route is used
    *   **Then** The auth authentication will be revoked and they will be redirected to the '/auth/login' route


[](#see-all-the-FlashCard)See all Oened FlashCard Repos
-----------------------------------------

As a **logged-in user**, I want to **see all the FlashCard repos that I have created as a list on the profile page**.

### [](#FlashCard)FlashCard repos
*   What route should show all of the FlashCard Repos?
    *   The '/profile.' route should display all the FlashCards repos owned by the user

### [](#acceptance-criteria)Acceptance Criteria
1.  **Given** that I'm a logged in user
    *   **When** I'm on the '/' route
    *   **Then** all of the FlashCard repos will be displayed on the profile page
2.  **Given** that I am on the '/' route
    *   **When** there are FlashCard to be displayed
    *   **Then** the FlashCard will be ordered by newest first


[](#search-for-FlashCard)Search for Other FlashCard repos
-----------------------------------------
As a logged in user, I want to be able to search FlashCard repos by keyword that fulfill my search criteria and suggest repos.

### [](#FlashCard)FlashCard
*   What route is used to display matching FlashCard?
    *   The /api/search route will be used query the database for matching FlashCard
*   How should the FlashCard repos be queried?
    *   Any FlashCard repos that have a title that includes the search term will be shown.
*   What order should the matching FlashCard repos be displayed in?
    *   Matching FlashCard repos will be displayed by newest first


### [](#acceptance-criteria)Acceptance Criteria
1.  **Given** that I'm a logged in user on the '/' route
    *   **When** I type in a keyword that matches in the search bar and an auto suggest 
    *   **Then** the database  will be queried to find matching FlashCard and display them on the same page
2.  **When** a list of FlashCard is being displayed
    *   **Then** the FlashCard will be ordered by newest first



[](#create-a-FlashCard)Create a FlashCard
---------------------------------

As a **logged-in user**, I want to **create a FlashCard repo via a form, so that I can **ask FlashCard to other users**.

*   What route should be used to create a FlashCard?
    *   We will use the '/repo/' route to create a FlashCard
*   Should the page be redirected after creating a FlashCard?
    *   Yes, redirect to the main page
*   Should we confirm that FlashCard have content filled in?
    *   Yes, all content should be required to be filled in.

### [](#acceptance-criteria)Acceptance Criteria
1.  **Given** that I'm a logged in user on the any route
    *   **When** I click the 'Create Quiz' button on the navbar
    *   **Then** A Modal will appear with a form with input for repo title upon submission is redirected to the '/create/${id}' page and given a form to fill out
2.  **Given** that I am on the '/create/{id}' page
    *   **When** I fill in all of the form elements and click the add svg
    *   **Then** The FlashCard Q/A will be created and added to the list for that repo

[](#edit-a-FlashCard)Edit a FlashCard
-----------------------------

As a **logged-in user**, I want to **be able to edit my own FlashCard that I created and show others that I edited it**, so that I can **better convey my thoughts and let others know that my thoughts may have changed**.



### [](#FlashCard)FlashCard
*   What route should be used to edit posts?
    *   The '/create/{id}' route
*   Who should be allowed to edit posts?
    *   Only the user who created the post



### [](#acceptance-criteria)Acceptance Criteria
1.  **Given** that I'm a logged in user on a  page
    *   **When** I click the 'edit' button at the bottom of the FlashCard
    *   **Then** I will be redirected to the '/FlashCard/FlashCardId/edit' page and given a form to fill out
2.  **Given** that I am on the '/FlashCard/FlashCardId/edit' page
    *   **When** I modify the form elements and click the 'Edit FlashCard' button
    *   **Then** I will be redirected to the edited FlashCard


[](#delete-a-FlashCard)Delete a FlashCard
---------------------------------

As a **logged-in user**, I want to **be able to delete my own FlashCard**, so that I can **retract my thoughts from the rest of the users so none of the users in QuizMd can see it anymore, including myself**.

### [](#FlashCard)FlashCard
*   What route should be used to delete a post?
    *   The '/create/{id}' route
*   Who should be allowed to deleted a post?
    *   Only the user who created the post should be able to delete it
*   Will the user be redirected after deleting a FlashCard?
    *   Yes, the user will be redirected to the home page

### [](#acceptance-criteria)Acceptance Criteria
1.  **Given** that I'm a logged in user on a FlashCard page
    *   **When** I click the 'trash can' icon to the right of the FlashCard
    *   **Then** the event will be deleted using the 'api/repo/{id}' delete method route 
    *   **Then** the redux store will be updated causing a rerender to the list React list component removing the deleted item from the list



