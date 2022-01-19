# 1. Account Creation, Login, Logout, and Demo
* Users can sign up, login, and log out
* Users cannot log in until they have created an account
* Users that are not logged in (excluding demo users) do not have full access to the site until they log in
* Logged in users cannot view the `/login` and /`sign-up` pages
* Logged in users are redirected to the home page.
* There is a Demo Login option to display the functionality of Mine Chef from the perspective of a logged in user

# Profile
* When a user creates an account a profile page is generated
* The logged in creator of the profile page can edit their profile
* A logged in user may delete their account
* Any user can view another user's profile page which contains
    * Links to each post that user has made
    * The total number of upvotes that user's posts have received
    * When logged in, the viewer may send a friend request to the profile's owner
    * The user's username, description, and profile picture

# 2. Posts
* A logged in user may create a post about minesweeper
    * Any user can view this post
    * Logged in users can upvote or downvote the post
    * The post will display a cumulative vote score
    * When logged in, the poster may edit or delete their post

# 3. Votes
* All posts display a vote score (the difference between upvotes and downvotes)
    * A logged in user may upvote (+1 to vote score) or downvote (-1 to vote score) a post
    * A logged in user may cancel their vote by voting the same way on the same post a second time
* All users can view a posts vote score
* Logged out users cannot vote

# 4 Friends
* For logged in users, friend information is displayed in a minimized panel at the bottom of every page
    * Clicking on the panel with expand it
    * A user's friend panel includes
        * The number of friends the user has added
        * A list of all the user's friends
        * A link to all the friends' profiles
* Logged in users may send friend requests to other logged in users
    * If the friend request is accepted, the user's friend panel will update to reflect this
    * If the friend request is rejected, the users will not be counted as friends
* Once friends, one friend may unfriend the other, removing the friendship from both sides

# 5. Direct Messaging (bonus)

# 6. Minesweeper Game (bonus)

