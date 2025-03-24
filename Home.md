Welcome to the CS690-FinalProject wiki!

### Business Requirement
Create a software that helps increase the number of recipes the user (Sarah) makes when she is at home. 

### Use Cases
#### UC1: Collect recipes
  * ID: Recipe name
  * Actor: Sarah
  * Flow:
    1. Sarah finds a recipes she likes
    2. Sarah logs the name of the recipe
    3. Sarah enters the ingredients needed to complete this recipe
    4. System stores the information
  * Frequency of use: random
##### Functional Requirements
  * [Sarah enters the recipe name](https://github.com/khuraibet/CS690-FinalProject/issues/1)
  * [Sarah enters the ingredients](https://github.com/khuraibet/CS690-FinalProject/issues/2)
  * [System store information persistently](https://github.com/khuraibet/CS690-FinalProject/issues/3)
##### Non-functional Requirements
  * (Platform must be easy to navigate and enter info)[https://github.com/khuraibet/CS690-FinalProject/issues/4]
  * (Platform must be ready to accept recipe on a whim)[https://github.com/khuraibet/CS690-FinalProject/issues/5]

#### UC2: Return recipes by name
##### Functional Requirements
  * Sarah enters name of recipe previously entered
  * System returns ingredients list and instructions

#### UC3: Return recipes by ingredients
##### Functional Requirements
  * Sarah enters an ingredient
  * System returns all possible recipe names that contain that ingredient
  * Sarah enters another ingredient
  * System returns all possible recipe names based on the provided ingredients
  * Sarah selects a recipe from that list
  * System returns complete recipe
