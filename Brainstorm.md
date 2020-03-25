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

### For February 12 2020: 

**POST + CAPTION** 
* User can only post a picture that is in following format: JPG, TIF or PNG. (1)
* Fix layout and resize picture to fit layout of post and picture. (1)
* Picture posted should be clickable with a mouse. (1)

**FOLLOW**
* Whoever you follow, you can unfollow. (7)
* You can follow anyone as long as you are logged in as a user. (4)

**COMMENT** 
* Comment block is the same size as the picture's width. (1)
* Comments are displayed in order of most recent comment. (4)
* Username displayed once comment has been added. (1)

### For March 2nd 2020: 

## **Task Breakdown for each additional user story and story points** 

**SEARCH BAR + BUTTON**
* Search for other accounts using respective usernames. (7) (Risk factor: 2)
* User has a history of all the users they've searched. (4) (Risk factor: 1)

**LIKE FEATURE**
* Allows the users to "like" other users' posts. (4) (Risk factor: 3)
* Counter is needed to track the number of likes received for every post. (2) (Risk factor: 2)

**VISIT A USER PROFILE**
* Create a user profile page. (2) (Risk factor: 4)
* The follow feature implementation will have to be majorly overhauled. (6) (Risk factor: 10)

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




