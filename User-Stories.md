# Users
## Sign Up
### As an unregistered and unauthorized user, I want to be able to sign up so I can have an account on the site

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
### As a registered and unauthorized user, I want to be able to log in to the website so that I can use the site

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
### As an unregistered and unauthorized user, I would like login as a Demo user, so that I can use the site without having an account

* Acceptance Criteria
   * I am logged out
   * I have clicked the demo button from the main dropdown, sign up, or the log in form
      * I am logged in as the demo user

  
## Log Out
### As a logged in user, I want to log out so that someone else can log in

* Acceptance Criteria
   * I am logged in
   * I have clicked the logout button from the main dropdown
      * I am redirected to the home splash page
      
## Editing User
### As a logged in user, I want to edit my user account so that my user data is more accurate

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
### As a logged in user, I want to delete my account so that I can no longer log in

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
### As a logged in user, I want to view my user data, so that I can see what data is on my account

* Acceptance Criteria
   * I am logged in
   * I click on the my profile button 
      * I am redirected to my user's profile
   * I click on the edit account from the main drop down
      * I am redirected to the edit user page

### As any user, when I click on a user, I want to view that user's profile

* Acceptance Criteria
   * I click on a product card
      * I am redirected to the product page
         * There is a button that has the seller's name and photo on it
         * I click on the seller button
            * I am redirected to the sellers profile page


# Items

## view items
### As any user, I want to see the items available for sale, so that I can find what I want to buy

* Acceptance Criteria
   * I am on the homepage, the search results page or a profile page
      * There is a product card
      * I click on the product card
         * I am redirected to product page


## Create new Item
### As a logged in user, I want to list an item for sale, so that others can see what I have for sale

* Acceptance Criteria
   * I am logged in
   * I click the create new listing button in the main dropdown
      * I am redirected to a create new listing page
         * I am presented with a form on the left side
         * The form has a title field
         * The form has a price field
         * The form has a category field
         * The form has a condition field
         * The form has a description field
         * The form has a photo URL field
         * There is a button under the form 
         * I fill out the form successfully
            * I hit enter or click the submit button
               * The product is listed for sale
               * I am redirected to product page
         * I fill out the form unsuccessfully
            * I hit enter or click the submit button
               * I am informed of the validations I failed



## update item for sale
### As a logged in user, I want to edit a product that I have for sale, so that the product is always up to date


* Acceptance Criteria
   * I am logged in
   * I am on the homepage, the search results page or a profile page
      * There is a product card
      * I click on the product card
         * I am redirected to product page
            * I am the seller of the product
            * There is a edit product button
            * There is a delete product button
               * I Click the edit product button
                  * I am redirected to a edit listing page
                     * I am presented with a form on the left side
                     * The form is already filled out
                     * The form has a title field
                     * The form has a price field
                     * The form has a category field
                     * The form has a condition field
                     * The form has a description field
                     * The form has a photo URL field
                    * There is a button under the form 
                     * I fill out the form successfully
                        * I hit enter or click the submit button
                           * The product is updated
                           * I am redirected to product page
                     * I fill out the form unsuccessfully
                        * I hit enter or click the submit button
                           * I am informed of the validations I failed

## delete item for sale
### As a logged in user, I want to delete a product that I have listed for sale, so that others no longer see it available to buy

* Acceptance Criteria
   * I am logged in
   * I am on the homepage, the search results page or a profile page
      * There is a product card
      * I click on the product card
         * I am redirected to product page
            * I am the seller of the product
            * There is a edit product button
            * There is a delete product button
               * I Click the delete product button
                  * I am presented with warning modal popup 
                  * there is an input box asking for my password
                  * there is a delete account button underneath the input box
                     * I type the correct password
                        * I hit enter or click the delete account button
                           * My user is deleted
                     * I type the incorrect password
                        * I hit enter or click the delete account button
                           * I am informed of the validations I failed

# Message Board

## view message boards
### As a logged in user, I want to see my message boards so that I can see who I've been messaging

* Acceptance Criteria
   * I am logged in
   * I click the my profile button in the main dropdown
      * there is a messages button
      * I click the button
         * I am redirected to my messages page
            * There is a list of the message boards on the left
   * I click the messages button in the main dropdown
      * I am redirected to my messages page
         * There is a list of the messages boards on the left
   

      
## create message board
### As a logged in user, I want to create a message board, so that I can send messages to another user

* Acceptance Criteria
   * I am logged in
   * I am on a profile page (not mine) or a product page (not mine)
      * There is a message button
      * I click the button
         * A new message board is created
         * I am redirected to my messages with the new message board selected

## delete message board
### As a logged in user, I want to delete a message board so that I don't have unwanted conversations


* Acceptance Criteria
   * I am logged in
   * I am on my messages page
      * I have a message board selected
      * The message board has no messages
      * I click away
         * The Message board is deleted

# Messages
## view messages
### As a logged in user, I want to view my messages

* Acceptance Criteria
   * I am logged in
   * I am on my messages page
   * I have a message board selected



## create message
### As a logged in user, I want to send a new message

* Acceptance Criteria
   * I am logged in
   * I am on my messages page
   * I have a message board selected
      * There is an input text box at the bottom
         * There is a submit button to the right of the input text box
         * I type out a message
            * I hit enter or click the submit button
               * A message is created and added to the message board
   
            


## update message
### As a logged in user, I want to edit my sent message, so that I can correctly say what I intend to say

* Acceptance Criteria
   * I am logged in
   * I am on my messages page
   * I have a message board selected
   * Next to my messages that I have sent there is an edit message button
   * I click that button
      * My message text converts to an input box with the text in the input box
      * There is a submit button
      * I hit enter or click the submit button
         * My message is updated
         * The input box is converted back to text
         * The submit button is removed



## delete message
### As a logged in user, I want to delete my messages, so that I can remove a message from a message board

* Acceptance Criteria
   * I am logged in
      * I am on my messages page
      * I have a message board selected
      * Next to my messages that I have sent there is an edit message button
      * I click that button
         * My message is deleted 
         * My message is removed from the message board


# search

## search items for sale
### I want to search for available products so that I can see what is available for sale

* Acceptance Criteria
   * There is a categories button
   * There is a input box
   * There is a dropdown menu
   * There is a search button
   * I click the categories button
      * I am presented with a dropdown
      * The dropdown has a link for all the different categories
      * I click a category link
         * I am redirected to the search results page
   * I choose a category from the dropdown
      * I type a search query
         * I hit enter or click the search button
            * I am redirected to the search results page




