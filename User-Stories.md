# Users
## Sign Up
* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
   * When I'm on the `/signup` page:
      * I would like to be able to enter my email, username, profile picture URL(optional), password and confirmed password on a clearly laid out form.
      * I would like the website to log me in upon successful completion of the sign-up form.
         * So that I can seamlessly access the site's functionality
   * When I enter invalid data on the sign-up form:
      * I would like the website to inform me of the validations I failed to pass
         * So that I can try again
## Log in
* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
   * When I'm on the `/login` page:
       * I would like to be able to enter my email and password on a clearly laid out form.
       * I would like the website to log me in upon successful completion of the log-in form.
            * So that I can seamlessly access the site's functionality
   * When I enter invalid data on the log-in form:
      * I would like the website to inform me of the validations I failed to pass
          * So that I can try again
## Demo User
* As an unregistered and unauthorized user, I would like an easy to find and clear demo user button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
   * When I'm on either the `/signup` or `/login` pages:
      * I can click on a Demo User button to log me in and allow me access as a normal user.
         * So that I can test the site's features and functionality without needing to stop and enter credentials.
## Log Out
* As a logged in user, I want to log out via an easy to find log out button in the main drop down on the navigation bar
   * While on any page of the site:
      * I can log out of my account and be redirected to the home page
         * So that I can easily log out to keep my information secure.
## Editing User
* As a logged in user that is not the Demo user, I want a button in the main drop down that allows me to edit my user's data
* As a logged in user that is not the Demo user, I want a button at the top of my profile page that allows me to edit my user's data
   * I can click edit next to my email, username, icon or password
      * I can type the new data that I want my selection changed to
      * I can type my password to verify that I am still me
      * I can hit enter or click the submit button to submit the form
         * When I enter invalid data:
            * I would like the website to inform me of the validations I failed to pass
               * So that I can try again
## Delete User
* As a logged in user that is not the Demo user, I want a button at the bottom of the edit user modal that allows me to delete my users account
   * When I click the delete user button, I want another modal to pop up as a warning
      * I want to type my password to verify that I am still me
         * I want to click the confirm delete button to confirm that I do want to delete my account
            * When I enter invalid data:
               * I would like the website to inform me of the validations I failed to pass
                  * So that I can try again
            * When I enter valid data:
               * I want to be redirected to the home page

## View User data
* As a logged in user, I want a button in the main drop down that allows me to view my profile
* As any user, when I click on a user, I want to view that user's profile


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



