# User Stories


## Login

- As an unauthorized user, I want to be able to login to the website via form in order to have access to my personal information. 

### Questions
- Will the user enter a username or an email address to login?
  * User will login via email and password
- What routes should we use for login?
  * User will login via "/" route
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
As an **unauthorized user**, I want to be able to sign up for the website via a signup form, so that I can access Lunasol.

### Questions
- Will the user enter a username and an email address to signup?
  * yes
- Will we confirm their password during signup?
  * yes
- What routes should we use for signup?
  * "/"
- Where should the user be redirected after signup?
  * redirect "/profile/:username"
- Will we allow OAuth authentication via a third party?
  * Currently not at this time.
- What happens if the user with the username or email already exists?
  * Gives error message "This user is already aligned in our system."
- What happens if the user enters the wrong password confirmation?
  * Gives specific error message "Invalid password validation. Please try again"

### Acceptance Criteria
1. Given that I'm a user who has not signed up yet and
    * When I'm on the "/" route
    * Then there will be a signup form with an email, username, and password field and a "Sign Up" button to submit the form on the sidebar.

2. When I try to fill out the form with an email or username that already exists with a valid password and press Enter or press the "Sign Up" button
    * Then at the top of the form, I will see a red message User with that email or username already exists.

3. When I try to fill out the form with a password shorter than 6 characters and press Enter or press the "Sign Up" button
    * Then at the top of the form, I will see a red message "Password must be at least 6 characters long."

4. When I try to fill out the form with a valid email, username, and password and press Enter or press the "Sign Up" button
    * Then I will be redirected to "/profile/edit" route.

5. Given that I am a user that just signed up
    * When I refresh the homepage at the "/profile" route
    * Then I will still be logged in

# Demo User
As a first-time user who wants to demo **Lunasol**, I want to be able to try out the site with a demo user login via a single button click on the login and signup form, so that I can access **Lunasol** without having to go through the trouble of creating a new account.

### Questions
1. What pre-existing data would be available for the demo user?
    * The demo user will already have a profile setup, friends to message

# User Profile
As an authorized user, the first thing I will see is my sun, moon, and rising chart.

### Questions
- Does the user need to login to see their profile?
  * Yes, each user has their own unique birth chart and will need to create an account in order to see the information.
- How do we find profile?
  * It is the main page the authorized user sees, but a link will also be provided if they navigate outside of it.
- What are actions available to the profile?
  * The user can read details about their birth chart.
  * User can click on "Edit" button to update their birthdate.

### Acceptance Criteria
1. When going to '/profile' page
    * Then show the 3 columns that represent the sun, moon, and rising
2. When clicking on "Edit", user will be redirected to "/profile/edit" page.

# See other profiles
As an authorized user, I want to be able to search for friends and add them as my friend to see compatibility.

### Questions
- Are other user details available to unauthorized users?
  * No, this is only available for authorized users and if both users are friends
- How can I access profile information?
  * Authorized user must "Add Friend" with the user profile they found. 
- What information is available
  * Sun, moon and rising chart as well as compatibility chart. 

### Acceptance Criteria
1. When provided id in "/profile/:username" is invalid
    * Then show 404 error

    ### > **For logged-in users**
    - When logged-in user visits friends's page:
      * Then show friend's sun, moon, rising chart
      * And show tab to see compatibility

# See all the friends for the user
As a logged in user I can see all of my own friends in an alphabetical list

### Questions
- What route is used?
  * '/friends'
- What would a new user see?
  * User is friends with the creators, Thanh and Michelle with the option to remove us.
  * If user deletes all friends, then the list will say "No other being exists in your alignments"
- What would users with many friends see?
  * A grid display of all their friends with a unique image and username.

### **Acceptance Criteria**

### > **As a logged-out user**
1. When navigating to "/friends"
    * Get redirected to '/'

### > **As logged-in user**
2. When a new user's created
    * Then user's friendship with creators are displayed on list.
3. When the user has many friends
    * Then friends are listed in a grid design
    * And friends unique image and username are displayed
    * And friends are listed in alphabetical order
4. When clicking on the friend name
     * Then redirected to friend profile page ('/profile/:username')

# Send messages to friends
### > **As a logged-in user**:  
- I can send a message to my friend through their profile page or '/messages' page.

### Questions
- Where can the user message their friends? 
	- Add a button on friend's profile nav to start up a message
	- visit '/messages' where there will be a record of all messages and an option to start up a new message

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

###  **Acceptance Criteria**
1. When on /friends page and edit list
    * A button appears under each friend to delete
    * And when clicked, "Add Friend" will show


# Interact with friends
### > **As a logged-in user**:  
- I want to be able to search for friends, view their profiles, compare charts, and message them.
- Should be able to see and interact with pending friendships

### Questions
- Will the user need to login before they can search for their friends? 
	- Yes, user will need to login.
- Will signs be visible to people who have not been friended yet? 
	- Yes, usernames and signs will be visible but not compatibility or status updates 

### **Acceptance Criteria**
### > **As a logged-out user**
1. When on '/profile/:username' they will be redirected to '/'
### > **As a logged-in user**
2. When trying to find a friend there will be a search bar
3. When viewing friend's profile they will see their status updates and chart comparisons
4. There will be an option to message
5. Option to request friend
    * if already requested they will see "pending"


# Pages

Note: It can be assumed that every visitor has to be a logged-in user.

## Home Page ("/")
### > **As a logged-out user**: 
- Displays a form that asks to sign up or log in.
- Throws an error if email already exists or password failed confirmation.  
### > **As a logged-in user**: 
- You will be redirected to '/profile'

## Edit Profile Page ('/profile/edit')
### > **As a logged-in user**:
- Update birth info
- Delete statuses

## Profile Pages ('/profile/:username')
### > **As a logged-out user**:  
-They will be redirected to '/signup' or '/login'
### > **As a logged-in user**: 
* If personal profile: 
- you will be greeted by a daily affirmation
- scrolling down further will show friends' status updates
- If not friend: Can view user's signs, and username.
- If friend: Can view user's signs, username, compatibility, status updates, and shared messages

## Friends List ('/friends')
### > **As a logged-in user**: 
- users can only view their own friends
- user will see pending friend requests to accept

## Message List ('/messages')
### > **As a logged-in user**: 
- users can only view all their messages

## Logout
As a logged-in user, I want to logout via a button on the navigation bar, so that I can hide my account information from the rest of the users on this device.