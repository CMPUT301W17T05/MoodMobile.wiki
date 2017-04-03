# Release Plan #
**Phase 1 (Estimated completion date: March 1, 2017)**
* ~~Allow users to create a profile/login with a unique username.~~
    * ~~Prevent new users from choosing a username that another user has.~~
    * ~~Get the device id/device type and hash it to increase security of accounts.~~
    * ~~This should be the first page users see if they have not used the application before.~~

* ~~Users can add a mood event with a required mood, optional trigger, optional social situation, and optional message.~~
    * ~~Moods should contain at least the following:~~
        + ~~Anger~~
        + ~~Confusion~~
        + ~~Disgust~~
        + ~~Fear~~
        + ~~Happiness~~
        + ~~Sadness~~
        + ~~Shame~~
        + ~~Surprise~~
    * ~~Social situation should contain the following options:~~
        + ~~Alone~~
        + ~~With one other person~~
        + ~~With multiple people~~
        + ~~With a crowd~~
    * ~~All messages in the mood events must be concise (20 or fewer characters).~~
    * ~~The date and time will be attached to all mood events when they are posted.~~

* ~~Users have the ability to edit and delete any of their mood events.~~

**Phase 2 (Estimated completion date: March 10, 2017)**
* ~~Create a list that contains the current user's moods sorted with most recent events coming first.~~
* ~~Have a filter for the user's mood list, with the following filter options:~~
    * ~~Moods posted in the most recent week.~~
    * ~~Moods with a particular emotion.~~
    * ~~Moods whose message contains a given word.~~
* ~~The list of mood events should contain the time, username, and mood.~~
* ~~Selecting any mood will display all available information for the mood (new activity?).~~
* ~~Start work on offline synchronization procedure.~~


**Phase 3 (Estimated completion date: March 22, 2017)**
* ~~Users can search for other users and follow their mood history, if the user allows them.~~
* ~~Create a list of mood events from users being followed, having the same format as the user's mood history.~~
* ~~Have a filter for the mood events of followed users, with the same options as the filter for the user's mood history.~~
* ~~Allow users to attach a photo to their mood events~~
    * ~~All photos must be under 65536 bytes for storage purposes.~~
    * ~~Photos are converted to a bitmap and stored in the database.~~
* ~~Add emoticons and colors to all moods available for users to post.~~

**Phase 4 (Estimated completion date: March 31, 2017)**
* ~~Add option of users to attach geographical location to mood events.~~
* ~~Display a map with moods that is populated with the user's mood events that have locations.~~
* ~~Display a map with moods and usernames that is populated from the user's following list.~~
* ~~Display all recent mood events of users that are within 5 km of the users current location.~~
* ~~Have offline capabilities, which make any changes made offline to be synced when the user gains connectivity.~~
    * ~~Save the user's mood events in a file, when offline.~~
    * ~~Post the saved mood events to the database when the connectivity is regained.~~

**Additional features to include with the final prototype, time permitting (WOW factors)**
* ~~Allow users to add an optional profile picture.~~
* ~~Allow user to select a picture from their gallery, or take a photo when attaching photos to posts.~~
* ~~Different Mood events in MapView is represented by different colors.~~

**Future features to implement**
* Additional moods, in addition to the ones listed above, with the emoticons and colors.
* When selecting a mood event, it expands to show additional information, and selecting again collapses it.
* Allow users to unfollow any user they are currently following.
* Click on a marker in MapView can view the detail of the Mood event.