# User 

## Sign up
 - As a new user, I would like to be able to sign up and create a new account so I can host a spot

### Acceptance Criteria:
 - When I open the app, I am greeted by a splash page where in the navbar I can sign up as a user
 - In the nav bar there will be profile icon where if clicked It will open a drop down menu containing the text "Sign up".
 - After clicking on sign up I will be present with a sign up modal where a form will be present for me to fill out.
 - There will be custom error handling and as well as a button at the bottom of the form saying "Sign Up" where if the credentials are correct, I will be successfully logged in with that credentials.

## Log in
 - As a logged-in user, I want to be able to create a spot or to be able to review other users spots

### Acceptance Criteria:
 - When I open the app, I am greeted by a landing page where in the navbar I can login as a user
 - In the nav bar there will be profile icon where if clicked It will open a drop down menu containing the text "Login".
 - After clicking on "Login" I will be present with a login modal where a form will be present for me to fill out.
 - There will be custom error handling and as well as a button at the bottom of the form saying "Login" where if the credentials are correct, I will be successfully logged in with that credentials.

## Log Out
 - As a logged-in user, I want to be able to log out of my account when I am no longer using my site to keep my account and privacy secured.

### Acceptance Criteria:
 - In the nav bar there will be profile icon where if clicked It will open a drop down menu containing the text "Log Out".
 - After clicking on "Log out" I will be successfully logged out of my account and redirected to the landing page.

# Spots

## Post Spots
 - As a user I want to be able to list my spot for people to be booked as a reliable source of income

### Acceptance Criteria:

 - In the nav bar there will be "+" Icon where if clicked I will be rerouted to another page with a form to be filled out.
 - This form will have error handling and if the form is satisfied there will be a button at the bottom to submit.
 - After clicking on submit I will be rerouted to my profile page where I can see my newly listed spot

### View Image/Post

## View Spot/s

 - As a user I want to be able to see my spots and as well as other users spots. I want to be able to see my competition and as well as see that other users can see my spots.
 - A non registered are able to see all posts to see if there are any spots worth renting and will be prompted to signup or login if they want to book a spot

### Acceptance Criteria:
 - When I click on my profile I should be able to see my posting on there.
 - Logged in or out, there will be a route where I can see a listing of all spots

## Edit Spot

 - As a user I want to be able to update any information whether if the prices or the structure of the house has been changed

### Acceptance Criteria:
 - When I am on a spot detail page that I created There should be a ... Menu where if clicked a modal will appear and will have the "Edit" text.
 - When clicked on the edit Text another modal will populate where a form should populate similar to the form to post.
 - This form will already have the information filled out with the information from the spot's detail page.
 - This form will still have the same error handling as Post.
 - If the form has been successfully submitted all modals will close and I should see my spot details be updated dynamically without needing to refresh the page.

## Delete Spot
 - As a user I want to be able to delete my listings of spots if necessary If I no longer want it being listed or If I have sold the property.

### Acceptance Criteria:
 - When I am on a spot detail page that I created There should be a ... Menu where if clicked a modal will appear and will have the "Delete" text.
 - When clicked a confirmation for deleting a post will appear as a modal.
 - only then if that confirmation button is clicked the spot will be deleted and I will be routed back to my profile page and see the spot no longer being listed.

# Reviews

## Post Reviews
 - As a user I want to be able to leave reviews for spots that I have booked so other users are able to see if it is worth renting or not.

### Acceptance Criteria:
 - At the bottom of the spots details page There will be a section called "Reviews: " and to the right of that there will be a button that will say "add review"
 - When clicked a modal will appear with a form with the necessary fields to submit a review and a button at the bottom that will say "Submit Review"
 - Form will have error handling and If the Review has been validated and submitted correctly the form will close and the review will appear in the Reviews section dynamically without needing to refresh the page.

## Read Reviews
 - As a user I want to be able to read reviews of all spots to see how my spots are being rated as well as my competition.

### Acceptance Criteria:
 - At the bottom of the spots details page There will be a section called "Reviews: "
 - At the bottom of "Reviews:" I will be able to see all reviews of a given spot.

## Edit Reviews
 - As a user I want to be able to edit my reviews incase I wanted certain information to be changed or If my current review is not longer how I feel about it.

### Acceptance Criteria:
 - At the bottom of the spots details page There will be a section called "Reviews:" where reviews will be populated
 - If the review is mine then to the right of the text "review" there will be a ... menu where when clicked a modal will appear that will contain the text "Edit Review"
 - Once clicked a modal will appear that will have a review form already populated with its current information.
 - This form will have the same error handling and will have a button that will say Submit Edit"
 - once validated all modals will close and I will see my review updated with the new information dynamically without needing to refresh the page.

## Remove Reviews
 - As a user I want to be able to remove my reviews If I feel that it is no longer necessary or I dont want to have my reviews shown.

### Acceptance Criteria:
 - At the bottom of the spots details page There will be a section called "Reviews:" where reviews will be populated
 - If the review is mine then to the right of the text "review" there will be a ... menu where when clicked a modal will appear that will contain the text "Delete Review"
 - Once clicked a nested modal will appear confirming if I really want to delete this review.
 - Once confirmed all modals will close and the review should be removed dynamically without needing to refresh the page.

