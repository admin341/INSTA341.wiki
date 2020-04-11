## **Deadlines for Sprint 2** 

### For February 7 2020: 

**Front end team:** 
* Complete login page

**Back end team:** 
* Learn basics of Python + research on how to implement the core features
* Complete implementation of first core feature
  * Post + caption
* Start implementation of second core feature
  * Leave comments
* Write few lines of codes for last core feature
  * Follow

## **Ideas for Sprint 3** 

### For February 14 2020: 

**Front end team:** 
* Create Buttons
  * Linking pages: login page and home page
  * Display button for counter

**Back end team:** 
* Counter needs to be created to track the amount of likes
* Sub user stories are implemented 
  * Unfollow 
     * Still deciding whether it will be the same button as follow or a separate button 
* Additional Features Ideas 
  * Send a direct message to an account that the user is already following
  * Be able to delete your own posts.
  * Have moderator accounts able to delete any comment and posts.
  * Add a profile picture to a user profile.

## **Task Breakdown for each user story and story points** 

### For February 12 2020 and Final Update on April 10 2020

**POST + CAPTION [25 points]** 
* Frontend: 14
  * Create login, logout, register pages (3)
  * Create page to upload a picture (1)
  * Create page when picture is posted (2) 
  * Create and style homepage (5) 
  * Styling of login, logout, register, post_form and post_detail pages (3)
* Backend: 11 
  * User registration (3)   
  * User login/logout (1)
  * User is able to post a picture with a title (4)
  * Post is linked to the user in database (1)
  * User can only post a picture that is in following format: JPG, TIF or PNG. (1)
  * Test (1) 

**FOLLOW [7 points]**
* Frontend: 1 
  * Follow button appears for non-followed users, and unfollow for followed users (1)
* Backend: 6
  * Users should be able to follow other users (2)
  * Users should be able to unfollow users they are following (2)
  * Users can’t follow themselves (1)
  * Test (1)

**COMMENT [7 points]** 
* Frontend: 3 
  * Create comment page (1)
  * Styling of the comment page (2)
* Backend: 4 
  * Able to post comments. (2) 
  * Comments linked to post and users (1) (Risk factor: 2)
  * Test (1) 


### For March 2nd 2020 and Updated on April 10 2020 

## **Task Breakdown for each additional user story and story points** 

**SEARCH BAR + BUTTON [12 points]**
* Frontend: 6 
  * JS dropdown suggestions (2)
  * Navbar and search button (4)
* Backend: 6 
  * Search for other accounts using respective usernames. (3) (Risk factor: 2) 
  * User has suggestions (2) (Risk factor: 1) 
  * Test (1) 


**LIKE FEATURE [8 points]**
* Frontend: (1)
  * Like button under pictures and switches to unlike when a picture is liked (1)

* Backend: 7
  * Allows the users to "like" other users' posts. (4) (Risk factor: 3)
  * Users should see total number of likes on posts (2) 
  * Test (1) 


**VISIT A USER PROFILE [10 points]**
* Frontend: 4
   * Design and styling of a user’s profile page (4)

* Backend: 6 
  * Create a user profile page (2) (Risk factor: 4)
  * The follow feature implementation will have to be majorly overhauled. (3) (Risk factor: 10)
  * Test (1)


## **Acceptance Tests for Core Features**

**POST**

Scenario #1
***
* Given I'm not a signed-in user
* When I try to post
* Then I am redirected to the "Login Page" 

Scenario #2
***
* Given I'm in a role of signed-in user 
and I am directed to the "Post page"
* When I leave the form with either title or image field blank,
* Then the post is not made and an error message pops up according to the field that is left.

Scenario #3
***
* Given I'm in a role of signed-in user 
and I am directed to the "Post page"
* When I have filled both the title and image field,
* Then the post has been made and only your followers will be able to see the post you've made


**COMMENT**

Scenario #1
***
* Given I'm in a role of signed-in user
* When I am done choosing my post and do not add a comment to my post
* Then error message "Comment can't be blank!" pops up on the screen

Scenario #2
***
* Given I'm in a role of signed-in user
* When I have filled the comment with content and click "comment"
* Then the comment is successfully posted with my username and respective date/time is indicated.

**FOLLOW**

Scenario #1
***
* Given I'm in a role of a signed-in user
* If I do not already follow a specific user
* Then I see a "Follow" button on the navbar on the "User/Profile Page"
* Then I am successfully able to follow by clicking the follow button 
* And the relationship is saved

Scenario #2
***
* Given I'm in a role of a signed-in user
* If I do already follow a specific user
* Then I see an "Unfollow" button on the navbar on the "User/Profile Page"
* Once you are "unfollowing a user", their posts are not longer visible

## **Acceptance Tests for Additional Features**

**SEARCH BAR + BUTTON**

Scenario #1
***
* Given I'm in a role of a signed-in user
* When I want to follow a specific user
* Then I write the username or email I wish to follow in the search bar and click "Search"

Scenario #2
***
* Given I'm in a role of a signed-in user
* When I want to follow a specific user and I do not know the correct username of who I wish to follow
* Then I can write part of the username or email, the pattern will be matched to the most similar option.

**LIKE BUTTON**

Scenario #1
***
* Given I'm in a role of a signed-in user
* When I view my follower's posts and like them 
* Then I can click "Like" button and it will display the amount of likes next to the picture

Scenario #2
***
* Given I'm in a role of a signed-in user
* If I want to like the post of someone I am not following
* Then I will visit their profile page which includes the display of all the posts  
* Then I can click "Like" button and it will display the amount of likes next to the picture

Scenario #3
***
* Given I'm in a role of a signed-in user
* If I want to unlike a post that has been previously liked by myself
* Then I can click "Unlike" button and the counter will not be present anymore. 

**VISIT A USER PROFILE**

Scenario #1
***
* Given I'm in a role of a signed-in user
* If I do not already follow a specific user
* Then I see a "Follow" button on the navbar on the "User/Profile Page"
* And I am directed to a Profile Page that includes the username and posts about the person I am following




