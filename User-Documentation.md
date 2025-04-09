This document is to show how to run and use a running application.

### Run the application
* You can follow the steps in the [deployment document](https://github.com/khuraibet/CS690-FinalProject/wiki/Deployment-Document) to run it in your local

### Usage
* You will face a menu to select one of the following modes:
  * Add a Recipe
  * Search for a Recipe
  * See All Recipes
  * Enter the number of passengers boarded
  * Application will ask you to continue entering data or exit
    * `continue` will make you select the next stop and enter passenger count again
    * `exit` will exit the program

* Select "Add a Recipe" to add a new recipe
  * Enter the recipe name
  * Enter the source name (who provided you with the recipe)
  * Enter each ingredient one at a time
    * `Add another` will make you add another ingredient to the list
    * `That's all` will save the recipe

* Select "Search for a Recipe" to search for a previously saved recipe
  * Enter the search term (name, ingredient, source)
  * If an item in the recipes list matches the search term, it will return the complete entry
  * Otherwise, it will show "No recipes found"

* Select "See all recipes" to see all recipes that have been previously saved