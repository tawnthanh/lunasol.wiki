# User Stories


## Login

- As an unauthorized user, I want to be able to login to the website via form in order to have access to my personal information. 

### Questions
- Will the user enter a username or an email address to login?
  * User will login via email and password
- What routes should we use for login?
  * User will login via "/home" or "/" route
- Where should the user be redirected after login?
  * User will be redirected to the "/profile"
- Will we allow OAuth authentication via a third party?
  * Not yet -- maybe in a future story
- What happens if the user doesn't exist yet?
  * Display the message "Your moon and stars are not found, please consider signing up first."
- What happens if the user enters the wrong password?
  * Display the message "The moon and stars are not aligned, please try again."
- Should this story include allowing a user to reset their password?
  * Not yet -- maybe in a future story
- Should logging in use session-based or use token-based authentication?
  * We will use token-based auth for now

### Acceptance Criteria
1. Given that I'm a logged-out user and
  * Then there will be a login form with an email and password field and a "Login" button to submit the form in the header.

2. When I try to fill out the form with an invalid email and password combination and press Enter or press the "Login" button
  * Then at the top of the form, I will see a red message "The moon and stars are not aligned, please try again."

3. When I try to fill out the form with an email that doesn't exist in the system and press Enter or press the "Login" button
  * Then at the top of the form, I will see a red message "Your moon and stars aren't found, please consider signing up."

4. When I try to fill out the form with a valid email and password and press Enter or press the "Login" button
  * Then I will be redirected to the homepage at the "/profile" route.

5. Given that I am a logged-in user
  * When I refresh the homepage at the "/profile" route
  * Then I will still be logged in


# Signup
As an **unauthorized user**, I want to be able to sign up for the website via a signup form, so that I can access National Routes.

### Questions
- Will the user enter a username and an email address to signup?
  * yes
- Will we confirm their password during signup?
  * yes
- What routes should we use for signup?
  * "/signup"
- Where should the user be redirected after signup?
  * redirect "/edit-profile"
- Will we allow OAuth authentication via a third party?
  * Currently not at this time.
- What happens if the user with the username or email already exists?
  * Gives error message "This user is already aligned in our system."
- What happens if the user enters the wrong password confirmation?
  * Gives specific error message "Invalid password validation. Please try again"

### Acceptance Criteria
1. Given that I'm a user who has not signed up yet and
  * When I'm on the / route
  * Then there will be a signup form with an email, username, and password field and a "Sign Up" button to submit the form on the sidebar.

2. When I try to fill out the form with an email or username that already exists with a valid password and press Enter or press the "Sign Up" button
  * Then at the top of the form, I will see a red message User with that email or username already exists.

3. When I try to fill out the form with a password shorter than 6 characters and press Enter or press the "Sign Up" button
  * Then at the top of the form, I will see a red message "Password must be at least 6 characters long."

4. When I try to fill out the form with a valid email, username, and password and press Enter or press the "Sign Up" button
  * Then I will be redirected to "/edit-profile" route.

5. Given that I am a user that just signed up
  * When I refresh the homepage at the "/profile" route
  * Then I will still be logged in

# Demo User
As a first-time user who wants to demo **Astro-App (WIP)**, I want to be able to try out the site with a demo user login via a single button click on the login and signup form, so that I can access **Astro-App(WIP)** without having to go through the trouble of creating a new account.

### Questions
1. What pre-existing data would be available for the demo user?
  * The demo user will already have a profile setup, friends to message

# User Profile
As an authorized user, the first thing I will see is my sun, moon and rising chart.

### Questions
- Does the user need to login to see their profile?
  * Yes, each user has their own unique birth chart and will need to create an account in order to see the information.
- How do we find profile?
  * It is the main page the authorized user sees, but a link will also be provided if they navigate outside of it.
- What are actions available to the profile?
  * The user can read details about their birth chart.
  * User can click on "Edit" button to update their birthdate.

### Acceptance Criteria
1. When going to /profile page
 * Then show the 3 columns that represent the sun, moon, and rising
2. When clicking on "Edit", user will be redirected to "/edit-profile" page.

# See other profiles
As an authorized user, I want to be able to search for friends and add them as my friend to see compatibility.

### Questions
- Are other user details available to unauthorized users?
  * No, this is only available for authorized users and if both users are friends
- How can I access park information?
  * Authorized user must "Add Friend" with the user profile they found. 
- What information is available
  * Sun, moon and rising chart as well as compatibility chart. 

### Acceptance Criteria
1. When provided id in "/user/ {{ username }}" is invalid
  * Then show 404 error

    ### > For logged-in users
    1. When logged-in user visit's friends's page
    * Then show friend's sun, moon, rising chart
    * And show tab to see compatibility

# See all the friends for the user
##### For logged in users only

### Questions
- What route is used?
  * /friends
- What would a new user see?
  * User is friends with the creators, Thanh and Michelle with the option to remove us.
  * If user deletes all friends, then the list will say "No other being exists in your alignments"
- What would users with many friends see?
  * A grid display of all their friends with a unique image and username.

### **Acceptance Criteria**

### > As a logged-out user
1. When navigating to "/friends"
  * Then shows 404 page

### > As logged-in user
2. When a new user's created
    * Then user's friendship with creators are displayed on list.
3. When the user has many friends
    * Then friends are listed in a grid design
    * And friends unique image and username are displabled
    * And friends are listed in alphabetical order
4. When clicking on the friend name
     * Then redirected to friend profile page ('/profile/:username')

# Send messages to friends
As a logged in user, I can send a message to my friend through their profile page or /messages page.

### **For logged in users only**

### Questions
- How can user send message to friend?
  * On the friend's profile page ('/profile/:username'), user can click button "send message" or go to "/messages" and create a new one.

### Acceptance Criteria
1. When a logged-out user goes to the friend's page or '/messages' page
  * Then user gets redirected to '/' to login or signup
2. When a logged-in user goes to the friend's page or '/messages'
  * Then send message button on friend's profile page
  * And send message button to create new chat

# Remove friends

### **For logged-in users only**

### Questions
- How can the user remove friend from list?
  * On the /friends page select friend and press the remove button on profile page
  * On the /profile/:username page under image or top corner?

### Acceptance Criteria
1. When on /friends page and edit list
    * Then button appears under each friend to delete
    * And when clicked, "Add Friend" will show

# Remove chats
As a logged in user, I want to be able to rate a park and add it to my visited list, so that I can record where I have been and my experience at the park out of 5 stars.

### Questions
- Will the user need to login before they can rate and add a park to their visited list? 
	- Yes, user will need to login.
- Where can the user rate the park? 
	- User can access the /parks/:id page and click the amount of stars they rate the park. 
- Where can the user add the park to their visited list? 
	* User can add the park they have visited by visiting park page and clicking "Visited" button.

### Acceptance Criteria
#### Given that I'm a logged-out user
1. When I try to rate park or add park to my visited list
	- Then I will be prompted to login.

#### Given that I'm a logged in user
2. When I rate a park on the park's page
	- Then the park will display the stars you rate it
3. When I mark the park as visited
	- Then the park's page will show in bold that the park has been visited
	- Then the park will display on the "Visited" list in /routes page


# Pages

Note: It can be assumed that logged-in users also have the same capabilities as the visitor, but not vice-versa.

## Home Page ("/")
* As a visitor: Can search and view existing parks. Displays a form that asks for name, email, password, password confirmation.
* Throws an error if email already exists or password failed confirmation.  
* As a logged-in user: You will gain a profile tab and the ability to save parks to routes (which are displayed on profile). A welcome message is shown.

## Search Results Page ("/search")
* Shows a list of results from the search input for parks by Name or State.

## Personal Profile Page ('/profile')
* As a visitor: Can view park information and read reviews.
* As a logged-in user: Can add a park to routes and set status(Will Visit/Visited), as well as, create/update/delete a review. (<------ BONUS?)

## Edit Profile Page ('/profile/edit')

## Profile Pages ('/profile/:username')
* A logged-in user only has access to this feature: Defaults to "Visited" lists. Displays all parks user has chosen from the search with the status of Will Visit/Visited. Contains "Custom Route" option which creates a new route with chosen parks. 

## Friends List ('/friends')

## Message List ('/messages')

## Logout
As a logged-in user, I want to logout via a button on the navigation bar, so that I can hide my account information from the rest of the users on this device.