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
* Adding the use of emojis in comment section. (10)
* Comments are displayed in order of most recent comment. (4)
* Username displayed once comment has been added. (1)

### For March 2nd 2020: 

## **Task Breakdown for each additional user story and story points** 

**SEARCH BAR + BUTTON**
* Search for other accounts using respective usernames. (7) (Risk factor: 2)
* User has a history of all the users they've searched. (4) (Risk factor: 1)

**ADD EMOJIS ON CAPTIONS**
* Add emojis to Comment section and Post titles. (4) (Risk factor: 3)
* Emojis not allowed in usernames. (2) (Risk factor: 2)

**VISIT A USER PROFILE**
* Create a user profile page. (2) (Risk factor: 4)
* The follow feature implementation will have to be majorly overhauled. (6) (Risk factor: 10)

## **Listing the steps (in text) for a user story - Story is considered finished if no problems occur**

**POST:**
1. Try to post
2. If not logged in, redirected to login page.
3. If logged in, display a form with titles and image fields.
4. If the user leaves either of those blank, the post is not made.
5. If both are filled out, the image is posted and all users can see it.

**COMMENT:**
1. If logged in, be able to post the comment on detailed view of posts page.
2. If comment box is blank, no action is taken.
3. If user is logged in, and comment box has content, the comment is successfully posted.

**FOLLOW:**
1. Be logged in.
2. See a follow button if not already following a specific user.
3. See an unfollow button if already following a specific user.
4. Redirected to login page if trying to follow while logged out.
5. Successfully able to follow by clicking the follow button and the relationship is saved. 
6. Once unfollowing a specific user, their posts are no longer visible.
