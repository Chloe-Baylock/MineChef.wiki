# Account Creation, Login, Logout, Demo
## Sign Up
* As an unregistered and unauthorized user I want to be able to sign up for the website via a sign-up form
  * When I'm on the `/sign-up` page
    * I would like to be able to enter a username, email, password, and optional description on a clearly laid out form
    * I would like the website to log me in upon successful completion of the sign-up form
       * So that I can seamlessly access the site's functionality
 * When I enter invalid data on the sign-up form
   * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password)
       * So that I can try again without needing to refill forms I entered valid data into
## Log in
* As an unregistered/unauthorized user I want to be able to log in to the website via a login form
   * When I'm on the `/login` page
      * I would like to be able to enter my password and either my username or email on a clearly laid out form
      * I would like the website to log me in upon successful completion of the log-in form
        * So that I can seamlessly access the site's functionality
   * When I enter invalid data on the login form
      * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my 
        password)
         * So that I can try again without needing to refill forms I entered valid data into
## Demo User
* As an unregistered/unauthorized user I would like an easy-to-find and clear button on the `/login` page to allow me to 
  visit the site as a guest without manually signing up or logging in
   * When I'm on the `/login` page
      * I can click on a Demo User button to log me in and allow me access as a normal user
        * So that I can test the site's features and functionality without needing to stop and enter credentials
## Log Out
* As a logged in user I want to logout via an easy-to-find logout button on the navigation bar
   * While on any page of the site
      * I can log out of my account and be redirected to the login form
## Delete Account
* As a logged in user I want to be able to delete my account
    * Removing all my posts, friends, and votes
    * From my profile page
        * In case I grow older and regret the posts I made in my younger days

# Profile
## Viewing Profiles
* As a logged in or logged out user I want to view users' profile pages
## Create Profile
* As a logged in user I want to have a profile page
    * From the moment my account is created
    * At `/users/:userId/profile
## Edit Profile
* As a logged in user, when I am on my profile page I want to be able to
    * Change my username
    * Change my email
    * Change my description
    * Change my password
    * Update my profile picture
        * In case any of the provided information changes
        * To fully customize my profile
## Delete Profile
* As a logged in user, I want to be able to delete my account, thus deleting my profile

# Posts
## View Posts
* As any user I want to be able to view all posts
    * On the `/posts` page
        * So that I can improve at minesweeper
## Create Posts
* As a logged in user I want to be able to create posts about minesweeper
    * To educate newer players on basic strategy
    * To interact more with the minesweeper community
    * To brag about my skill
## Edit Posts
* As a logged in user I want to be able to edit my posts
    * In case I want to update something
## Delete Posts
* As a logged in user I want to be able to delete my posts
    * So that I do not have worry about the post too much
    * In case the minesweeper post becomes _outdated_

# Votes
## View Vote Score
* As any user I want to be able to view a post's vote score
    * Where the score is the difference between the post's upvotes and downvotes
    * So I know the quality of the post in advance
    * So I can know if I like the post without having to go and read it
## Vote
* As a logged in user on the
    * `/posts` or `/posts/:postId` page I want to be able to
        * Upvote the post (+1 to vote score)
        * Downvote the post (-1 to vote score)
            * To better inform other users of the quality of the post
## Edit/Delete Vote
* As a logged in user I want to be able to change my vote
    * To upvote, downvote, or neither (cancelling the vote)
        * If my opinion changes after reading the post

# Friends
## View Friends
* As A logged in user I want to be able to see information on my friends
    * I want to have an easily accessible panel displaying friend information
        * The panel should include
            * A list of all my friends
            * Links to my friends' profile pages
## Add Friends
* As logged in user I want to be able to add other logged in users as friends
    * I want to be able to send friend requests
        * I want to see the state of all my requests
            * If they are pending
            * If they are accepted
        * I want to know when someone sends me a friend request
            * I want to be able to accept the request
            * I want to be able to decline the request
    * I want to be able to see information on my friends
        * I want to have an easily accessible panel displaying friend information
            * The panel should include
                * A list of all my friends
                * Links to my friends' profile pages
## Remove Friends
* As a logged in user I want to be able to unfriend people
    * So I do not have to be friends with people I do not like anymore
    * So I can keep my friends list concise


# In the Future

### Messaging
* A logged in user might want to message their friends

### Minesweeper
* A logged in or logged out user might want to play minesweeper