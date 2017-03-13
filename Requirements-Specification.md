# Use cases

## UC01.01  
**Use Case Name:** Profile setting  
  
**Primary Actor:** User  
  
**Goal:** Be able to set details about an account's profile  
   
**Trigger:**  User clicks the "Edit Profile" button
  
**Precondition:** User already has an account and logged in 
  
**Postcondition:**  The profile setting is updated
  
**Basic Flow:**  
  
1. (User creates a new account)   
  
2. User login  
  
3. Click 'Edit Profile' button  
  
4. User views the current profile settings and can change parameters
  
5. Click 'Save' button  
  
6. Check if the is a connection to the Internet 
  
7. If there is a connection, then save the changes to elasticSearch  
  
8. If there is no connection, then toast a message 'No Connection' and remain on this page
    
**Exceptions:**  
1. User wiped the name without input a valid new one  
2. No Internet connection
  
## UC01.02  
**Use Case Name:** Changing profile picture  
  
**Primary Actor:** User  
  
**Goal:** Update the profile picture  
   
**Trigger:**  User clicks the profile picture  
  
**Precondition:** N/A  
  
**Postcondition:**  The profile picture is updated.
  
**Basic Flow:**  
  
1. (User creates a new account)   
  
2. User login  
  
3. Click 'Edit Profile' button  
  
4. Click profile picture  
  
5. Click 'Select local file'  
  
6. User selects a local picture or takes a picture
  
7. Click 'Save' button  
  
8. Check if the Internet is connected  
  
9. If there is a connection, then save the changes to elasticSearch.  
  
10. If there is no connection, then toast a message 'No Internet' and go back to profile setting page.  
    
**Exceptions:**  
1. The selected picture is too big. Make a related toast and go back to profile setting page.  
2. Internet Issue.  Toast a message 'No Internet' and go back to profile setting page  
3. Selected file is not a picture. Go back to profile setting page.  
    
  
## UC02.01  
**Use Case Name**: Add a new Mood  
  
**Primary Actor:** User  
  
**Goal:** To add a new mood related to current account and save changes.  
  
**Trigger:**  User clicks add—new mood button in the main activity.  
  
**Precondition:**  User already logged into an account.  
  
**Postcondition:**  A new Mood related to this account is stored.   
  
**Basic Flow:**  
  
1. (User creates a new account)   
  
2. (User login)  
  
3. Click 'Add New Mood' button  
  
4. Set the current mood by selecting from a list of options.  
  
5. Click 'Publish' button 
  
6. Check if the Internet is connected
  
7. Check if user select 'Attach the location'. If so, attach the location into mood.  
  
8. If there is a connection, then save the new mood related to the current account to elasticSearch  
  
9. If there is no connection, then save the new mood related to the current account to local and put it to toSync().
  
10. Return to Main page  
  
**Exceptions:**  
1. Click add without selecting a mood.  
  
## UC02.02  
**Use Case Name**: Add an image to new mood  
  
**Primary Actor:** User  
  
**Goal:** To add an image related to this mood.  
  
**Trigger:**  User clicks add—new mood button in the main activity.  
  
**Precondition:**  N/A  
  
**Postcondition:**  An image related to this mood is stored.   
  
**Basic Flow:**  
  
1. (User creates a new account)   
  
2. (User login)  
  
3. Click 'Add New Mood' button  
  
4. Click 'Add an image' button
  
5. User selects an image or takes a picture
  
6. Click 'Choose this' button

7. Check the size of the selected image
   
8. Save this image to cache if it is not too large
  
9. Return to 'Add a new mood' Activity    
  
**Exceptions:**  
1. User is not able to click 'Choose this' if he/she does not select a picture  
2. Image selected is too large. Toast a message 'Selected image too large' and return to the 'Add a new mood' Activity
  

## UC03  
**Use Case Name:** View/Edit a Mood  
  
**Primary Actor:** User  
  
**Goal:**  To view or edit a Mood and save changes.
  
**Trigger:**  Click the mood in the list and transfer to View/Edit mood activity.
  
**Precondition:**  There is at least one mood in that list.
  
**Postcondition:**  One mood is updated and synced to elasticSearch when Internet exists.
  
**Basic Flow:**  
  
1. (User creates a new account)   
  
2. (User login)  
  
3. Click the mood which needs to be updated.  
  
4. Show current mood and be able to change it.  

5. User updates the detail of the mood  
  
5. click 'Save' button.  
  
6. If there is an Internet connection, save the updated mood related to the current account to elasticSearch  
  
7. If there is not an Internet connection, then save the updated mood related to the current account to cache and put it to toSync().  
  
**Exceptions:**  
1. Not able to click, when no mood in moodlist  


## UC03.01
**Use Case Name:** Delete a Mood  
  
**Primary Actor:** User  
  
**Goal:**  To remove a mood from the listview, and remove the mood from being stored on the server
  
**Trigger:**  Long click the mood in the list.
  
**Precondition:**  There is at least one mood in that list.
  
**Postcondition:**  One mood is deleted and synced with elasticSearch when Internet exists.
  
**Basic Flow:**  
  
1. (User creates a new account)   
  
2. (User login)  
  
3. Long click the mood which needs to be deleted.  
  
4. If there is an Internet connection, deleted the selected mood related to the current account from elasticSearch.  
  
5. If there is not an Internet connection, then delete the selected mood related to the current account to cache and put it to toSync().  
  
**Exceptions:**  
1. Not able to click, when no mood in moodlist  
    

  
## UC04.01  
**Use Case Name:** Login  
  
**Primary Actor:** User  
  
**Goal:** To login an account  
   
**Trigger:**  Click login button  
  
**Precondition:** The account to log in is already created    
  
**Postcondition:**  Logged into the account according to the username
  
**Basic Flow:**  
  
1. Type the Username  
  
2. Click 'Login' button  

3. Check if login successful 
  
4. If successful, bring the user to main page. If not, pop a message and remain on the Login page. 
  
**Exception:**  
  
1. Pop a message when the account to log in is not created
2. No Internet connection. Create a message 'No Connection' and remain on page
  
 

## UC04.02  
**Use Case Name:** Create an account  
  
**Primary Actor:** User  
  
**Goal:** To create a new account  
   
**Trigger:**  Click 'Create' button  
  
**Precondition:** Typed username is not already existing in elasticSearch   
  
**Postcondition:** Save a new user in elasticSearch    
  
**Basic Flow:**  
  
1. Click 'Create an Account' in login Activity  
  
2. Type the Username  
  
3. Click 'Create' button  
  
4. Check Validation from elasticSearch  
  
5. If valid, save the new username to elasticSearch. If not, pop "Account name exists" and remain on this page.  
  
6. Return to login Activity  
  
**Exceptions:**  
  
1. Pop 'Account name exists' when account already exists in elasticSearch  
  
2. Internet Issue, pop a message 'No Connection" and remain on the page
  
  
## UC05  
**Use Case Name:** Filter my Moods  
  
**Primary Actor:** User  
  
**Goal:** Get a filtered result list of moods  
  
**Trigger:** Make a selection in the combo box and type the word if needed in Filter activity.  
  
**Precondition:** N/A  
  
**Postcondition:** There is a result list showed on the screen.  
  
**Basic Flow:**  
  
1. (User create a new account)   
  
2. User login  
  
3. Check the 'Recent Week' box to filter moods posted in the last week
  
4. Change the 'State' drop-down list to filter by a particular mood 
  
5. Set filter's text field to filter by a particular keyword  
  
6. Show the filtered mood list  
  
  
**Exceptions:**  
1. Filter's word is too long
  
  
## UC06.01  
**Use Case Name:** View following List  
  
**Primary Actor:** User  
  
**Goal:** To view a list of following accounts with their current mood.   
  
**Trigger:** Clicks 'Friends' button  
  
**Precondition:**  N/A  
  
**Postcondition:**  Show a list of following accounts with their current mood.  
  
**Basic Flow:**  
  
1. (User creates a new account)   
  
2. (User login)  
  
3. Click the 'Friends' button.  
  
4. Show a list of following accounts with their current mood.  
  
**Exceptions:**  
1. Show an empty list if there is no following account.
2. No Internet connection, pop a message 'No Connection' and remain on page
   
## UC06.02   
**Use Case Name:** Filter following mood   
  
**Primary Actor:** User  
  
**Goal:** Only show certain type of following accounts with current mood in the list which fit the filter.  
  
**Trigger:** After user types anything in 'With word' text box.  
  
**Precondition:** N/A  
  
**Postcondition:** User can see the certain type of following accounts with current mood he/she wants to see.  
  
**Basic Flow:**  
  
1. (User creates a new account)   
  
2. (User login)  
  
3. Click the 'Friends' button.  
  
4. Show a list of following accounts with their current mood.  
  
5. Click the Combobox after 'By type'  
  
6. Select a type  
  
7. Input in the Textbox after 'With Word'  
  
8. Show following accounts with their current mood in the list which fits the filter.  
  
**Exception:**  
  

  

## UC07  
**Use Case Name:** Follow an account by name searching.
  
**Primary Actor:** User  
  
**Goal:** To send a following request to the input account.  
  
**Trigger:** Click 'Send a friend request' button.  
  
**Precondition:** The account user wants to follow is an existing account.  
  
**Postcondition:** Sent a following request to the input account.    
  
**Basic Flow:** 
   
1. (User creates a new account)   
  
2. (User login)  
  
3. Click 'Add Friend' button.  
  
4. User types the name of the account  
  
5. Click 'Send a following request' button.  
  
6. Send the name and do the search from elasticSearch  
  
7. Get the result from elasticSearch  
  
8. Check the result  
  
9. Send the following request if it pass the check  
  
10. Back to 'Add friend' Activity  
  
**Exceptions:**  
  
1. No Internet  
  
2. Invalid account Name  
  
3. Requested following account already in current account's following list  
  
  
## UC08.01  
**Use Case Name:** View Moods in map   
  
**Primary Actor:** User  
  
**Goal:**  To show other users in map who are close to current user's location and their current mood.  
  
**Trigger:**  Click the map button  
  
**Precondition:** The phone location setting is on and the application is allowed to get current location from the system.  
  
**Postcondition:**  Show a map with the user as the center. The nearby accounts and their current mood are pinged on the map.
  
**Basic Flow:**  
  
1. (User creates a new account)   
  
2. (User login)  
  
3. Click map button  
  
4. Send a request to elasticSearch with the current location and range.
  
5. Get the result from elasticSearch.  
  
6. Show a map with the user as the center. The nearby accounts and their current mood are pinged on the map  
      
**Exceptions:**  
  
1. Ask for permission if Android is not giving the app position.  
2. Ask for switching on if Android position function is switched off.  
  
## UC08.02  
**Use Case Name:** Change mode of map view  
  
**Primary Actor:** User  
  
**Goal:** Switch the mode of map view    
  
**Trigger:** Click the top right Combobox and select one of the modes
  
**Precondition:** Position is switched on in Android system and granted permission to use position in Android system   
  
**Postcondition:**  Show certain map related to the mode user has chosen  
  
**Basic Flow:**   
  
1. (User create a new account)   
  
2. (User login)  
  
3. Click map button  
  
4. Send a request to elasticSearch with the current location and range  
  
5. Get the result from elasticSearch  
  
6. Click the top right Combobox  
  
7. Select one of the modes  
  
8. Send a request to elasticSearch with the current location and range. 
  
9. Get the result from elasticSearch. 
  
10. Show a map related to chosen mode in screen  


**Exceptions**  
  
1. Ask for permission if Android is not giving the app position.  
2. Ask for switching on if Android position function is switched off.   
  
 
## UC08.03
**Use Case Name:** Send following request friend in map view  
  
**Primary Actor:**  User  
  
**Goal:** Send a friend request to selected account  
  
**Trigger:**  Click 'Add' in submenu when user clicks a nearby account icon in the map  
  
**Precondition:** There is at least one nearby account icon in the map  
  
**Postcondition:** Send a friend request to selected account  
  
**Basic Flow:**   
  
1. (User create a new account)   
  
2. (User login)  
  
3. Click map button  
  
4. Send a request to elasticSearch with the current location.  
  
5. Get the result from elasticSearch.     
  
6. Show a map related to chosen mode in screen  
  
7. Click an account shows in the map  
  
8. Shows a submenu right on that account  
  
9. Click "Add" button in submenu  
  
10. Send following request to chosen account  
   
**Exceptions:** 
  
1. Toast a message, if there is no Internet connection  
  
## UC09.01   
**Use Case Name:** Delete a mood in View/Edit activity  
  
**Primary Actor:** User  
  
**Goal:** Delete a mood  
  
**Trigger:** Click the delete button in View/Edit activity    
  
**Precondition:**  There is at least one mood in current account's mood list.  
  
**Postcondition:**  A mood is removed from this account  
  
**Basic Flow:**  
  
1. (User create a new account)   
  
2. (User login)  
  
3. Click the mood which user wants to delete in the mood list  
  
4. Show mood detail  
  
5. Click delete button  
  
6. Delete that mood from user's account  

7. If no Internet connection, send the delete request to toSync()
  
8. Back to Main page  
  
**Exceptions:**  
  
1. Toast a message if there is no Internet Connection  
  
## UC09.02   
**Use Case Name:** Delete a mood by holding click on the mood in mood list  
  
**Primary Actor:** User  
  
**Goal:** Delete a mood  
  
**Trigger:** Click the delete button hold click for the mood.  
  
**Precondition:**  There is at least one mood in current account's mood list.  
  
**Postcondition:**  A mood is removed from this account   
  
**Basic Flow:**   
  
1. (User creates a new account)   
  
2. (User login)  
  
3. App show the list of moods on Main page  
  
4. User hold click the mood he/she wants to delete  
  
5. Pop out an dialog asking if the user wants to delete  
  
6. Select "Yes" -> Delete that mood from the account. "No" -> Back to Main page without doing anything  
  
  
**Exceptions:**  
  
1. Push the delete command to toSync if there is no Internet connection  
   
  
## UC10.01  
**Use Case Name:** Show unreplied requests    

**Primary Actor:** User  
  
**Goal:** Show a list of unreplied requests   
  
**Trigger:**  User Clicks "See who add me button"  
  
**Precondition:**  N/A  
  
**Postcondition:**  Show a list of unreplied requests in screen
  
**Basic Flow:**   
  
1. (User creates an account)  
  
2. (User login)  
  
3. Click 'Friends' on Main page  
  
4. Click 'See who added who added me'  
  
5. App shows a list of accounts who sent the following request to user  
  
**Exceptions:**  
  
1. Internet Issues  
  
2. Show an empty list if there is no new following request  
  
  
## UC10.02  
**Use Case Name:** Approve following request    

**Primary Actor:** User  
  
**Goal:** Approve following request   
  
**Trigger:** Click 'Approve' button  
  
**Precondition:**  User received at least one friend request  
  
**Postcondition:**  Approved account is added to user's friend list. Also user is added to approved account's friend list
  
**Basic Flow:**   
  
1. (User creates an account)  
  
2. (User login)  
  
3. Click 'Friends' on Main page  
  
4. Click 'See who added who added me'  
  
5. App shows a list of accounts who sent the following request to user  
  
6. User click the request he/she wants to process  
  
7. App show details about the requesting account  
  
8. User clicks 'Approve' button  
  
9. Approved account is added to user's friend list. Also user is added to approved account's friend list  

10. Delete this request     
  
11. Back to show a list of accounts who sent the following request to user  
  
**Exceptions:**  
1. Toast message when no Internet connection  
    
  
## UC10.03  
**Use Case Name:** Disapprove Friend request    

**Primary Actor:** User  
  
**Goal:** Disapprove friend request   
  
**Trigger:** Click 'Deny' button  
  
**Precondition:**  User received at least one friend request  
  
**Postcondition:**  Delete this friend request from this account    
  
**Basic Flow:**  
  
1. (User creates an account)  
  
2. (User login)  
  
3. Click 'Friends' on Main page  
  
4. Click 'See who added who added me'  
  
5. App shows a list of accounts who sent the following request to user  
  
6. User click the request he/she wants to process  
  
7. App show details about the requesting account  
  
8. User clicks 'Deny' button  

10. Delete this request     
  
11. Back to show a list of accounts who sent the following request to user  
  
**Exceptions:**  
  
1. Toast message when no Internet connection  

  
## UC11    
**Use Case Name:** Sync  

**Primary Actor:** App  
  
**Goal:** Sync offline changes to online database when their is an Internet connection   
  
**Trigger:** Once app detect the Internet connection    
  
**Precondition:**  There is at least one change pushed to Sync  
  
**Postcondition:**  Updated the online database by local changes about mood  
  
**Basic Flow:**  
  
1. App detect if there is any local changes  
  
2. If there is, save the changes to elasticSeach, If no, do nothing  
  
3. Delete local changes which pushed to sync  
  
**Exceptions:**  
  
1. Lose connection while syncing  
  
2. Do not do anything if there is no offline changes  
  
