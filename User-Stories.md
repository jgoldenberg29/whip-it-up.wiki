## Users

***

###  Sign Up
* As an unregistered and unauthorized user, I will be able to click the 
  * When I am on the /landing page
    * I can click the profile button and a menu will drop down with the 'signup' or 'login' button 
    * When I click signup, it will open a modal for me to enter my: first name, last name, email, username, and password. 
    * When I click the sigup button with valid information it will log me in.
    * If my information is invalid the form will display messages telling me which fields need to be changed and why the information was invalid.

### Login
* As a registered but unauthorized user, 
  * When I am on the /landing page
    * I can click the profile button and a menu will drop down with the 'signup' or 'login' button 
    * When I click login, it will open a modal for me to enter my credentials. 
    * When I click login, if my credentials are invalid, the form will tell me.
    * When I click login, if my credentials are valid, It will log me in
    * As an authorized user
      * The profile dropdown will now show a 'saved recipes' button and a 'logout' button
      * There should also now be a 'Share a Recipe' button in the nav bar


## Recipes

***

### Read
* As an authorized or unauthorized user when I arrive on the /landing page, 
  * I will see a collection of recipe cards, with enticing images and recipe titles. 
    * When I can click on any of the recipe cards.
      * If will bring up a large modal of the recipe with a preview of the recipe description, prep and cook time, ingredients and cooking instructions. 
* As an authorized user 
  * if I hover over a recipe card, a save button should appear


#####  Authorized Users Only

### Create
* When I click the share a recipe button, it will take me to the /share page with a form to share a recipe
  * The form will include inputs for: 'title', 'recipe url', 'image', 'description', 'prep time', 'cook time', 'servings' and 'instructions'
  * There will also be three inputs for each ingredients: quantity, measurement, item. It will start with three rows and it will have a button to add a new ingredient row.
  * When I click the share recipe button at the bottom of the form it should take me to my profile page where my new recipe should be shown at the first position of the 'my recipes'.

### Edit
* If I hover over one of my recipes on my profile page it should show an edit and delete button.
* if I click the edit button, it will take me to the edit form where all of my information is prepopulated and I can change anything I would like.

### Delete
* If I click the Delete button, it will bring up a modal that asks me to confirm or cancel my delete. 
  * If I click cancel the modal will close with no change. 
  * If I click delete the modal will close and my recipe should be gone from the carousel.

## Saves

***

### Create
* As a logged in user, if I hover over a recipe on the home page and click the save button, A little circle with a plus sign will show of the edge of the profile button to indicate that I have added the recipe.

### Read - Profile Page
* If I navigate to the profile page I should be able to toggle from 'my recipes' to 'saved recipes' it will show me all of my saved recipes and view all of my saved recipes.
  * If I hover over any of the saved recipes it should render a remove button on top of the card.

### Delete
* if I click on the remove button on a saved recipe, it should remove the recipe from my profile page. 



 