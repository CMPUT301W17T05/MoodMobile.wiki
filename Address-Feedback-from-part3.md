### TA's feedback
 
* Try to be consistent in field naming, e.g. ‘profile_photo’ -> ‘profilePhoto’, ‘Type’ -> ‘type’ and other.
Try to come up with simple and informative names, e.g. change ‘Reason_why’ to ‘reason’.
Change ‘activity’ to ‘Activity’.

* Specify return types for methods, otherwise it’s not clear.

* Add controllers to Follow Requests and Friend requests.

* There are no links between Main Page and MoodController, otherwise there is no way it will show moods.

* The same for following list, but not sure which controller it will use.

* Models not likely to use ElasticSearchManager for anything, but controllers will need it to perform CRUD operations.

* The intent of MoodContent interface is not clear, so add a description for it.

***
### Improvement

1. Changed field names for consistency.
2. Added return values for methods.
3. Connected MainPage and FllowingList to MoodController.
4. Connected Follow Requests to ProfileController.
5. Connected MoodController, MapController, and ProfileController to ElasticSearchManager.
6. Modified UML diagram.