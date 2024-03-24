# Epic 1 - **As a user, I want to effortlessly input ingredients in the app.**

### User Stories 

* As a user, I want to be able to scan barcodes using the phone's camera.
* As a user, I want the option to take a picture of a receipt and have the app extract the ingredients from it.
* As a user, I want to be able to take a picture of handwritten ingredient lists and have the app recognize and input the ingredients.
* As a user, I want to be able to recognise ingredients just through my phone's camera.
* As a user, I want the ability to manually enter ingredients through a catalog in case the other methods are not available or accurate.
* As a user, I want to be able to request the addition of ingredients to the app's database if I cannot find a certain ingredient.

### Tasks  

- [ ] Implement a place to manually enter ingredients.
- [ ] Implement object recognition in the app.
- [ ] Implement text recognition in the app.
- [ ] Be able to add unrecognized barcodes in the database.

***
# Epic 2 - **As a user, I want a public/private profile and interact with other profiles.**

### User Stories : 

* As a user, I want to see recipes suggestion and top recipes of the moment.
* As a user, I want to be able to upload and share my personal recipes to the app.
* As a user, I want other users to be able to rate and comment on my uploaded recipes, providing feedback.
* As a user, I want to be able to follow other users to stay updated on their new recipe uploads
* As a user, I want a personalized feed of content from users I'm interested in.

### Tasks  
- [ ] Create a "Following" button on the user profile page and a list of followers in the Database.
- [ ] Implement interface to create/upload a recipe to user's profile on the user profile page.
- [ ] Find a template for all recipes, to easily add them to the database and filter recipes.
- [ ] Create a grading scale, so when users view a recipe they can grade it
- [ ] Fetch user's followers and their recipe list
- [ ] Fetch top recipes


***

# Epic 3 - **As a user, I want to generate a recipe based on the ingredients I inputed**

### User stories 

* As a user, I want to download a groceries list of ingredient that I need for a recipes.
* As a user, I want to download a groceries list of ingredient that I am missing for a recipes.
* As a user, I want recipes recommendations that incorporate additional ingredients I need to purchase.
* As a user, I want to have suggestion of recipes containing strictly the ingredients I already have.
* As a user, I want recipes recommendations that incorporate additional ingredients I need to purchase.

### Tasks  
- [ ] Create button to download ingredients of a recipe
- [ ] Create button to download missing ingredients to bake a recipe
- [ ] Fetch recipe's based on the ingredients and filters the user gave.


***

# Epic 4 - **As a user, I want the possibility to filters recipes.**

### User Stories 

* As a user, I want suggestions of certain types of food (vegan, vegeterian, country-specific, etc).
* As a user, I want the option to filter recipes by budget, cooking difficulty and dietary preferences.
* As a user, I want to be able to filter recipes that based on phyiscal constraints (time/oven/pan...).
* As a user, I want recipes to have a certain amount of nutrients.


### Tasks
- [ ] Create UI to filter out recipe based on user's need.
- [ ] Build efficient recipe template to allow easy filtering.

***

# Epic 5 - **As a user, I want to be able to use the app in offline mode.**

### User Stories 

* As a user, I want to access preiously saved recipes without internet connexion.
* As a user, I want to chose which recipes I can view offline.
* As a user, I want to be able to be able to precreate a recipe and it automatically post it when I go back online.

### Tasks  

- [ ] Create 'Offline' button on the recipe view.
- [ ] Create a place to view Offline recipes.
- [ ] Keep the create button and save them on internal storage till back online.



***

# Optionnal features 

* _As a user, I want the app to provide maps of nearby shops based on my GPS location, making it easier to find ingredients locally._
* _As a user, I want the app to support multiple languages so that I can use it in my preferred language._
