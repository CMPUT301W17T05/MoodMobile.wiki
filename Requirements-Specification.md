# Use cases

## UC01  
**Use Case Name:** Profile setting  
  
**Primary Actor:** User  
  
**Goal:** Be able to set details about an account's profile  
   
**Trigger:**  User clicks the profile picture  
  
**Precondition:** User already has an account and logged in.  
  
**Postcondition:**  The profile setting has updated.
  
**Basic Flow:**  1. (User create a new account)   
  
************ 2. (User login)  
  
************ 3. Click the profile picture  
  
************ 4. User views the current profile setting and be able to change it  
  
************ 5. Click the Save button to save the changes to elasticSearch.

    
**Exceptions:**  
** 1. User wiped the name without input a valid new one.  
** 2. No Internet.

    
  
## UC02  
**Use Case Name**: Add a new Mood  
  
**Primary Actor:** User  
  
**Goal:** To add a new mood related to current account into elasticSearch.  
  
**Trigger:**  User clicks add—new mood button in the main activity.  
  
**Precondition:**  User already logged in an account.  
  
**Postcondition:**  A new Mood related to this account is stored online.  
  
**Basic Flow:**  1. (User create a new account)   
  
************ 2. (User login)  
  
************ 3. Click add-new mood button  
  
************ 4. set the current mood in text box.  
  
************ 5. click add and then save the new mood related to the current account to elasticSearch.
  
**Exceptions:**  1. No Internet  
  
************ 2. Click add without filling the text box.  
  
  
## UC03  
**Use Case Name:** View/Edit a Mood  
  
**Primary Actor:** User  
  
**Goal:**  To View, edit a Mood and save changes to elasticSearch.
  
**Trigger:**  Click the mood in the list and transfer to View/Edit activity.
  
**Precondition:**  There is at least one mood in that list.
  
**Postcondition:**  One mood has been updated and synced to elasticSearch.
  
Basic Flow:  1. (User create a new account)   
  
************ 2. (User login)  
  
************ 3. Click the mood which needs to be updated.  
  
************ 4. Show current mood and be able to change it.  
  
************ 5. click save button and update the mood to elasticSearch.   
  
Exceptions:  
  
## UC04.01  
**Use Case Name:** Login  
  
**Primary Actor:** User  
  
**Goal:** To login an account  
   
**Trigger:**  Click login button  
  
**Precondition:** The account to log in is already created    
  
**Postcondition:**  Logged into the account according to the username
  
**Basic Flow:**  1. Type the Username  
  
************ 2. Click login button  
  
**Exception:**  
  

## UC04.02  
**Use Case Name:** Create an account  
  
**Primary Actor:** User  
  
**Goal:** To create a new account  
   
**Trigger:**  Click 'Create' button  
  
**Precondition:** Typed username is not already existing in elasticSearch   
  
**Postcondition:** Save a new user in elasticSearch    
  
**Basic Flow:**  1. Click 'create an account' in login Activity  
  
************ 2. Type the Username  
  
************ 3. Click 'Create' button  
  
************ 4. Check Validation from elasticSearch  
  
************ 5. Save the new username in elasticSearch  
  
************ 6. Return login Activity  
  
**Exceptions:**  
  
  
  
## UC05  
**Use Case Name:** Filter my Moods  
  
**Primary Actor:** User  
  
**Goal:** Get a filtered result list of moods  
  
**Trigger:** Click the 'show result' button in Filter activity.  
  
**Precondition:** N/A  
  
**Postcondition:** There is a result list showed on the screen.  
  
**Basic Flow:**  1. (User create a new account)   
  
************ 2. (User login)  
  
************ 3. Click the filter combo box, then click the filter type.  
  
************ 4. Show the filtered mood list  
  
  
**Exceptions:**  
  
  
## UC06.01  
**Use Case Name:** View friends' Moods  
  
**Primary Actor:** User  
  
**Goal:** To view a list of friends with their current mood.   
  
**Trigger:** Clicks a 'Friends' button  
  
**Precondition:**  N/A  
  
**Postcondition:**  Pull out the list of friends with their current mood from the side of the screen.  
  
**Basic Flow:**  1. (User create a new account)   
  
************ 2. (User login)  
  
************ 3. Click the 'Friend' button.  
  
************ 4. Pull out the friend list with their current mood from the side of the screen.  
  
**Exceptions:**  
   
## UC06.02   
**Use Case Name:** Filter friend's mood   
  
## UC07  
**Use Case Name:** Add a friend by name searching.
  
**Primary Actor:** User  
  
**Goal:** To send a friend request to that friend.  
  
**Trigger:** Click the add button in adding friend activity.  
  
**Precondition:** The friend is an existing account.  
  
**Postcondition:** Sent a friend request to the friend.    
  
**Basic Flow:**  1. (User create a new account)   
  
************ 2. (User login)  
  
************ 3. Click the 'add Friend' button.  
  
************ 4. User types the name of the account  
  
************ 5. Click add button.  
  
************ 6. Send the name and do the search from elasticSearch  
  
************ 7. Get the result from elasticSearch  
  
************ 8. Check the result  
  
************ 9. Send the friend request if it pass the check  
  
**Exceptions:**  1. No Internet  
  
************ 2. invalid account Name  
  
************ 3. requested friend already in current account's friend list  
  
  
## UC08.01  
**Use Case Name:** View Moods in map 
  
**Primary Actor:** User  
  
**Goal:**  To show other users in map who are close to current user's location and their current mood.  
  
**Trigger:**  Click the map button  
  
**Precondition:** The phone location setting is on and the application is allowed to get current location from the system.  
  
**Postcondition:**  Show a map with the user as the center. The nearby accounts and their current mood are pinged on the map.
  
**Basic Flow:**  1. (User create a new account)   
  
************ 2. (User login)  
  
************ 3. Click map button  
  
************ 4. Send a request to elasticSearch with the current location.  
  
************ 5. Get the result from elasticSearch.  
  
************ 6. Show a map with the user as the center. The nearby accounts and their current mood are pinged on the map.  
      
**Exceptions:**  
  
********## UC08.02  ********
********Use Case Name: Change mode of map view  ********
  
********## UC08.03  ********
********Use Case Name: Send friend request friend in map view  ********
  
## UC09   
**Use Case Name:** Delete a mood  
  
**Primary Actor:** User  
  
**Goal:** Delete a mood  
  
**Trigger:** Click the delete button in View/Edit activity or hold click for the mood.  
  
**Precondition:**  There is at least one mood in current account's mood list.  
  
**Postcondition:**  A mood is removed from this account on elasticSearch.  
  
**Basic Flow:**   
  
**Exceptions:**  
  
***
   
  
## UC10  
**Use Case Name:** Grant permission  

