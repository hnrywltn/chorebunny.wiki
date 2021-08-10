######  - *We need to think of more questions for the last section of this*




## log in, log out
1. Given that I'm coming to ChoreBunny for the first time.
  * When I navigate to the `/` page
    * Then I will be redirected to a welcome page
      * This page will be simplistic
      * An about section explaining what the site is
      * Continue as demo button
        * When clicked, I will be redirected to `/` route as the demo user
          * the demo user will be a bunny(tasker)
      * Signup button
        * When clicked, I will be redirected to `/signup-page` route

2. Given that I'm on the signup-page route for the first time
  * I will be given a form where I can choose to be a bunny(tasker) or not
    * If I choose not to be a bunny, I'll be asked for:
      * basic profile information
    * If I choose to be a bunny, I'll be asked for:
      * basic profile information
      * be able to select the different chores I specialize in 
  * When I hit the submit button, I will be redirected to the `/` route as a signed in user
      
3. Given that I'm at the `/` route as a signed in user
  * There will be a navbar that includes
  * logout button
  * profile button
  * search bar
  * a link per route(excluding signup page)

4. Given that I'm at the `/login` route as a logged out user
  * There will be a form that accepts
    * username
    * password
    * submit button
      * When Submitted, redirect to / as a logged in user
    * If any part of the form isn't filled out correctly there will be a page reload and an error message
      * Please fill out entire form
      * Invalid Username
      * Invalid Password





## profile page
> As a logged in user, this is where I will be able to see the tasks associated with my account. I'll be able to view, edit, and cancel them here. Additionally if I'm a bunny(tasker), I'll be able to see my workflow and mark things complete here. 

* As a bunny I want to be able to view, edit and delete the chores I specialize in on my profile page.
  * Additional features:
    * Marking chores complete
    * A list of all current and previous chores associated with my account 



## home page

> As a logged in user, this is where I will be able to search through ChoreBunnys' categories to find the chore I need help with. Additionally for bunnys(taskers), this is the same list you will choose from when signing up. 

* Given that I’m a logged in user and I’m on the homepage; when I view a chore, a form will populate giving me the ability to choose a price range. 
  * After I choose a price range:
     * Then I will be redirected to a Comment Form page.
        * A list of bunnys who specialize in that chore will populate
          * Clicking on one of the bunnys is how I will confirm and be associated with a chore/bunny










## Q & A - comments / acceptance criteria

#### Will logged-out users be able to signup for chores?
   > No, logged-out users will only be able to view existing categories/tasks
#### How can logged-out users change their status to be able to signup for chores?
   > Logged-out users will be given the option to log in via the route /home/login or to create an account via the route /home/signup
#### Will the user see the profile button if they are not logged in?
   > No, profile buttons will only be visible if a user is logged in
#### Will users be required to enter data in all form fields?
   > Yes, all form fields are mandatory 
#### Will a bunny selection field display information about its author?
   > Yes, the username and profile photo of the author will be displayed

