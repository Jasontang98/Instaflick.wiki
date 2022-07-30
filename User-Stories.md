# Users
### Sign Up
* As an unregistered user, I want to be able to sign up for the website so I can log in as an authorized user of the website.

   Acceptance Criteria:
   * There should be a form on the `/signup` page that allows me to enter a username, email, and password.
   * The sign-up form should display any errors upon submission if any form validations fail.
   * User should be logged into the website after completion of the sign-up form. 

### Log in
* As a registered user, I want to be able to log in to the website with my email so I can access the entire website's functionality.

   Acceptance Criteria:
   * There should be a form on the `/login` page that allows me to enter email and password.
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
   * The user should be redirected to the login page upon logout.

# Images
### Create
* As a registered user, I want to be able to post a image.

   Acceptance Criteria:
   * Users can click the create new post button on the nav bar to prompt post creation.
   * Once the form is completed and input is validated, users can click the submit button to submit a post.
   * User is redirected to the feed page, with their submitted photo populated at the bottom of the page.

### View
* As a logged in user, I want to be able to view a feed of images.

   Acceptance Criteria:
   * Users can go to the feed page and view posts submitted by other users.
   * There should be a `Feed` button on the nav bar whenever the user is logged in.
   * When logged in and on the `/feed` page, it should show images created by other users.

### Edit
* As a logged in user, I want to be able to edit my own submitted images.

   Acceptance Criteria:
   * Users can click on the edit button to update their description.
   * There should be a form that contains the picture and description.
   * The user should be redirected to the specific image page upon form submission.

### Delete
* As a logged in user, I want to be able to delete any post I've submitted so I can permanently remove them from the website.

   Acceptance Criteria:
   * There should be a `Delete` button when logged in on the specific image.
   * After clicking on the confirmation button the image will be deleted and the user should be redirected to the feed page upon form submission.

# Comments
### Create
* As a logged in user, I want to be able to submit a comment on an image.

   Acceptance Criteria:
   * On each image users can click on the view all comments button to show all the comments.
   * The form should display any errors upon submission if any form validations fail.
   * After the form is submitted your comment should appear in the comment section of that post.

### View
* As a logged in or logged out user, I want to be able to view all associated comments on a specific image so I can browse user feedback.

   Acceptance Criteria:
   * There should be a list of comments when viewing a specific image.

### Edit
* As a logged in user, I want to be able to edit any comments I've written so I can make permanent changes to the comment regarding the specific image.

   Acceptance Criteria:
   * There should be an `Edit` button when logged in and viewing a comment written by the user.
   * There should be a form that contains the comment's information that's being edited.
   * The user should be redirected to the image page upon form submission.

### Delete
* As a logged in user, I want to be able to delete any comments I've written so I can permanently remove them from the website.

   Acceptance Criteria:
   * There should be a `Delete` button when logged in and viewing a comment written by the user.

# Likes
### View
* As a logged in user, I want to be able to see how many likes an image has so I can be informed of how an image is rated.

   Acceptance Criteria:
   * The number of likes should be displayed under each specific image.

### Add/Remove
* As a logged in user, I want to be able to add and remove a like on a specific image so I can signal approval.

   Acceptance Criteria:
   * There should be a `Like` button when logged in and viewing an images and its comments.
   * The like number should go up when the button is clicked.
   * The like number should go down when the button is clicked again.
   * The user should not be redirected when the like is submitted.

# User Profile
### View
* As a logged in user, I want to be able to see all the images I have posted.
* As a logged in user, I want to be able to create a description.
* As a logged in user, I want to be able to upload my own profile pic.
* As a logged in user, I want to be able to update my username.

   Acceptance Criteria:
   * The profile picture will be displayed and if there is none, a default picture will be in place.
   * The images the user has posted should display on the profile page.
   * The number of likes should be displayed on every image.
   * There should be a edit form that will allow you to edit the username and description.

### Remove description/profile picture 
* As a logged in user, I want to be able to remove my description.
* As a logged in user, I want to be able to remove my profile picture.

   Acceptance Criteria:
   * There is a button to remove the user's description if on their profile page.
   * There is a button to remove the user's profile picture if on their profile page.
   * There is a button to remove the user's description if on their profile page.
   * There is a button to remove the user's profile picture if on their profile page.

### Delete profile
* As a logged in user, I can choose to delete my profile from the site.

   Acceptance Criteria:
   * When on my profile, I can navigate to delete my profile through the 'Edit Profile' button.
   * There is a link that I can click on that deletes my profile, and removes my profile from the site.
   * The user is now redirected to the login page.
