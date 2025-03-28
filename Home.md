# Scenario

A Day in the Life of Sarah
Morning
Sarah sits at the kitchen table, sipping her coffee and staring at the ingredients in her fridge. There’s a chicken breast, some spinach, and a half-empty jar of pesto. “What can I make with this?” she wonders.
She remembers seeing a recipe online last week that used similar ingredients, but she didn’t save it. Flipping through her phone’s browser history feels like a chore, so she gives up and decides to make a sandwich instead.
 
Late Morning
At work, Sarah chats with her coworker, Amanda, who mentions a great lasagna recipe they tried over the weekend. “Send it to me!” Sarah says enthusiastically. But when Amanda emails her the recipe, Sarah files it away in her inbox and forgets about it.
 
Lunch
Over lunch, Sarah thinks about how many recipes she’s saved in random places—screenshots, bookmarked websites, scraps of paper. “I need to organize these somehow,” she mutters to herself.
She writes “Organize recipes” on a sticky note, but it ends up buried under a pile of other notes by the end of the day.
 
Afternoon
On her way home, Sarah stops by the grocery store. She wants to try something new for dinner but doesn’t know what to buy. Without a plan, she ends up buying the same staples: pasta, tomatoes, and ground beef.
Back home, she realizes she already had pasta and tomatoes in the pantry. “Why do I always overbuy?” she sighs.
 
Evening
Sarah tries to find a recipe for dinner but quickly gets frustrated by the clutter on her phone and in her kitchen. There are loose papers with half-written recipes, random screenshots, and a few cookbooks she barely uses.
She ends up making spaghetti—again—and promises herself she’ll figure out a better system for her recipes. But the day ends with the same disorganized stack of notes.


### Business Requirement
Create a software that helps increase the number of recipes Sarah makes when she is at home. 

### Use Cases
#### UC1: Collect recipes
  * ID: Recipe name
  * Actor: Sarah
  * Flow:
    1. Sarah finds a recipes she likes
    2. Sarah logs the name of the recipe
    3. If recipe name already exists, alert and ask if she wants to replace it
    4. Sarah enters the ingredients needed to complete this recipe
    5. System stores the information
  * Frequency of use: random
##### Functional Requirements
  * [Sarah enters the recipe name](https://github.com/khuraibet/CS690-FinalProject/issues/1)
  * [Sarah enters the ingredients](https://github.com/khuraibet/CS690-FinalProject/issues/2)
  * [System store information persistently](https://github.com/khuraibet/CS690-FinalProject/issues/3)
  * [System checks input against list to see if recipe already exists](https://github.com/khuraibet/CS690-FinalProject/issues/6)
##### Non-functional Requirements
  * [Platform must be easy to navigate and enter info](https://github.com/khuraibet/CS690-FinalProject/issues/4)
  * [Platform must be ready to accept recipe on a whim](https://github.com/khuraibet/CS690-FinalProject/issues/5)
  * [Platform must clearly state when a recipe exists and prompt for overwrite](https://github.com/khuraibet/CS690-FinalProject/issues/6)

#### UC2: Return recipes by name
##### Functional Requirements
  * [Sarah enters name of recipe previously entered](https://github.com/khuraibet/CS690-FinalProject/issues/7)
  * [System returns ingredients list and instructions](https://github.com/khuraibet/CS690-FinalProject/issues/8)
##### Non-functional Requirements
  * [Platform must be easy to navigate and enter info](https://github.com/khuraibet/CS690-FinalProject/issues/4)
  * [Platform must be ready to accept recipe on a whim](https://github.com/khuraibet/CS690-FinalProject/issues/5)

#### UC3: Return recipes by ingredients
##### Functional Requirements
  * [Sarah enters an ingredient](https://github.com/khuraibet/CS690-FinalProject/issues/9)
  * [System returns all possible recipe names that contain that ingredient](https://github.com/khuraibet/CS690-FinalProject/issues/10)
  * Sarah enters another ingredient (same as above)
  * System returns all possible recipe names based on the provided ingredients (same as above)
  * [Sarah selects a recipe from that list and system returns complete recipe with highlighted missing ingredients](https://github.com/khuraibet/CS690-FinalProject/issues/11)
##### Non-functional Requirements
  * [Platform must be easy to navigate and enter info](https://github.com/khuraibet/CS690-FinalProject/issues/4)
  * [Platform must be ready to accept recipe on a whim](https://github.com/khuraibet/CS690-FinalProject/issues/5)

### Constraints
* Program will be built using .NET version 8
* Program will be a console-based application
* All data stored in a text file
