# Users
## Sign Up
* As an unregistered and unauthorized user, I want to be able to sign up so I can have an account on the site

* Acceptance Criteria
   * I am logged out
   * I have clicked the sign up button from the main dropdown or the sign up link from the log in page
      * I am redirected to the sign up page
         * A link to the log in page
         * A form is presented with email, username, profile picture URL(optional), password and confirmed password fields 
         * There is a button on both password fields that allows me to see the password typed in plain text
         * There is a signup button underneath the form
         * I fill out the form successfully
            * I hit enter or click the signup button
               * My account is created
               * I am logged in
         * I fill out the form unsuccessfully
            * I hit enter or click the signup button
               * I am informed of the validations I failed


## Log in
* As a registered and unauthorized user, I want to be able to log in to the website so that I can use the site

* Acceptance Criteria
   * I am logged out
   * I have clicked the log in button from the main dropdown or the log in link from the sign up page
      * I am redirected to the login page
         * There is a sign up link
         * A form is presented with email and password fields
         * There is a button on the password field that allows me to see the password typed in plain text
         * There is a login button under the form
         * I fill out the form successfully
            * I hit enter or click the signup button
               * My account is created
               * I am logged in
         * I fill out the form unsuccessfully
            * I hit enter or click the signup button
               * I am informed of the validations I failed
         

     

## Demo User
* As an unregistered and unauthorized user, I would like login as a Demo user, so that I can use the site without having an account

* Acceptance Criteria
   * I am logged out
   * I have clicked the demo button from the main dropdown, sign up, or the log in form
      * I am logged in as the demo user

  
## Log Out
* As a logged in user, I want to log out so that someone else can log in

* Acceptance Criteria
   * I am logged in
   * I have clicked the logout button from the main dropdown
      * I am redirected to the home splash page
      
## Editing User
* As a logged in user, I want to edit my user account so that my user data is more accurate

* Acceptance Criteria
   * I am logged in
   * I am not the Demo user
   * I have clicked the Edit User button from the main drop down
      * I am redirected to the edit user page
         * I am presented with my user data, with an edit button beside each piece of user data
            * I click one of the edit buttons
               * I am presented with a form asking for the new data and my password
               * There is a submit button underneath the form
               * I fill out the form successfully
                  * I hit enter or click the submit button
                     * My user data is updated
               * I fill out the form unsuccessfully
                  * I hit enter or click the submit button
                     * I am informed of the validations I failed



## Delete User
* As a logged in user, I want to delete my account so that I can no longer log in

* Acceptance Criteria
   * I am logged in user
   * I am not the Demo user
   * I have clicked the Edit User button from the main drop down
      * I am redirected to the edit user page
         * At the bottom of the page, I am presented with a delete account button
            * I click the button
               * I am presented with warning modal popup 
               * there is an input box asking for my password
               * there is a delete account button underneath the input box
                  * I type the correct password
                     * I hit enter or click the delete account button
                        * My user is deleted
                  * I type the incorrect password
                     * I hit enter or click the delete account button
                        * I am informed of the validations I failed
   

## View User data
* As a logged in user, I want to view my user data, so that I can see what data is on my account

* Acceptance Criteria
   * I am logged in
   * I click on the my profile button 
      * I am redirected to my user's profile
   * I click on the edit account from the main drop down
      * I am redirected to the edit user page

* As any user, when I click on a user, I want to view that user's profile

* Acceptance Criteria
   * I click on a product card
      * I am redirected to the product page
      * I am presented with a button that has the seller's name and photo on it
      * I click on the seller button
         * I am redirected to the sellers profile page


# Items

## view items
* As any user, when I am on the homepage, search results page, or a profile page I want to see a product card
* when I click on the card, I want to be redirected to the products page

## Create new Item
* As a logged in user, I want a button in the main drop down that redirects me to a create new listing page
   * I want a form on the left side that takes in the data for the new item for sale
      * title
      * price
      * category
      * condition
      * description
      * photo URL 
   * I want a button under the form that I will click when I have filled out the form
      * When I enter invalid data:
         * I would like the website to inform me of the validations I failed to pass
            * So that I can try again
      * When I enter valid data:
         * I want the website to redirect me to the new product page

## update item for sale
* As a logged in user, I want a button on my products card and on the products page, that allows me to edit the product for sale
   * I want a filled out form on the left side that takes in the data for the item for sale
      * title
      * price
      * category
      * condition
      * description
      * photo URL 
   * I want a button under the form that I will click when I have filled out the form
      * When I enter invalid data:
         * I would like the website to inform me of the validations I failed to pass
            * So that I can try again
      * When I enter valid data:
         * I want the website to redirect me to the new product page

## delete item for sale
* As a logged in user, I want a button on my products page, that allows me to delete the product for sale
   * When I click the delete item button, I want another modal to pop up as a warning
      * I want to type my password to verify that I am still me
         * I want to click the confirm delete button to confirm that I do want to delete my account
            * When I enter invalid data:
               * I would like the website to inform me of the validations I failed to pass
                  * So that I can try again
            * When I enter valid data:
               * I want to be redirected to the home page

# Message Board

## view message boards
* As a logged in user, I want a button on my profile page and a button in the main drop down that redirects me to my messages page
   * On this page, I want to see the message boards on the left
      
## create message board
* As a logged in user, I want a button on a profile page and a button on a product page (not mine) that allows me to create a new message board

## delete message board
* As a logged in user, when I go to another page, from a message board, with no messages I want the message board to be removed

# Messages
## view messages
* As a logged in user, I want a button on my profile page and in the main drop down that redirects me to my messages page
   * On this page, I want to see the message boards on the left
      * When I click on a message board, I can see the messages in that message board
* As a logged in user, I want a button on a product page (not owned by me) that redirects me to my messages page to the inside of a message board
      * I can see the messages in that message board

## create message
* As a logged in user, I want a button on my profile page and in the main drop down that redirects me to my messages page
   * On this page, I want to see the message boards on the left
      * When I click on a message board, I enter that message board
         * When I type a message and either press enter or click the submit button, it creates a new message in that message board

* As a logged in user, I want a button on a product page (not owned by me) that redirects me to my messages page to the inside of a message board
      * When I type a message and either press enter or click the submit button, it creates a new message in that message board

## update message
* As a logged in user, I want a button on my profile page and in the main drop down that redirects me to my messages page
   * On this page, I want to see the message boards on the left
      * When I click on a message board, I enter that message board
         * I want a edit msg button next to the messages that are mine
            * when I click that button, I want that message to change to an input box with the message auto-filled in and I want a submit button added
               * when I hit enter or click the submit button, I want the message converted back to a text from an input, removed the submit button and 
                 updated the msg

* As a logged in user, I want a button on a product page (not owned by me) that redirects me to my messages page to the inside of a message board
      * I want a edit msg button next to the messages that are mine
            * when I click that button, I want that message to change to an input box with the message auto-filled in and I want a submit button added
               * when I hit enter or click the submit button, I want the message converted back to a text from an input, removed the submit button and 
                 updated the msg


## delete message
* As a logged in user, I want a button on my profile page and in the main drop down that redirects me to my messages page
   * On this page, I want to see the message boards on the left
      * When I click on a message board, I enter that message board
         * I want a delete msg button next to the messages that are mine
            * when I click that button, I want that message be deleted

* As a logged in user, I want a button on a product page (not owned by me) that redirects me to my messages page to the inside of a message board
      * I want a delete msg button next to the messages that are mine
            * when I click that button, I want that message be deleted

# search

## search items for sale
* I want a search bar at the top of the page, between the home icon and the main dropdown button
* I want a dropdown to the left of the search bar that shows all the categories available
   * when I click on one of the categories, I want to be redirected to a search results page with every item being the selected category
* I want a dropdown to the left of the search bar that shows all the categories available, along with the option 'All categories'
   * When I either hit enter or click the search button, if I have anything in the search bar I want to be redirected to a search results page with every 
     page matching both, the category selected and the search query typed



