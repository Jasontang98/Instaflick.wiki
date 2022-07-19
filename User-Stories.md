# Users
### Sign Up
* As an unregistered user, I want to be able to sign up for the website so I can log in as an authorized user of the website.

   Acceptance Criteria:
   * There should be a form on the `/signup` page that allows me to enter a username, email, and password.
   * The sign-up form should display any errors upon submission if any form validations fail.
   * User should be logged into the website after completion of the sign-up form. 

### Log in
* As a registered user, I want to be able to log in to the website with my username so I can access the entire website's functionality.

   Acceptance Criteria:
   * There should be a form on the `/login` page that allows me to enter username and password.
   * The log in form should display any errors upon submission if any form validations fail.
   * User should be logged into the website after correct completion of the log in form. 

### Demo User
* As an unregistered user, I want to be able to log in as a guest so I can access the entire website's functionality.

   Acceptance Criteria:
   * There should be a `Demo User` button on the `/login` page.
   * The demo user should have access to all the website's features without needing any further credentials.

### Log out
* As a logged in user, I want to be able to log out on any page of the site so I can keep my information secure.

   Acceptance Criteria:
   * There should be a `Logout` button on the nav bar whenever the user is logged in. 
   * The user should be redirected to the home page upon logout.
