###Requirements Specification

Might format in tables for better readability.
Try to be consistent when writing, e.g. always starting with uppercase first letter and always writing button names in quotes.

Some user cases do not consider when internet is off.
There is also size limit for images.

UC02.02
“2. Compress the image if it's too big” - probably unnecessary.

UC08.01, UC08.02
You will need to send a range for search by location.

UC08.03
Don’t think that this is necessary, try to move priority for this to low as it’s not required

UC09.01
Where is syncing part? Or you just don’t delete if no internet?

UC10.01
Nice to have, but don’t think that this is necessary, try to move priority for this to low as it’s not required

###User Interface Mockup and Storyboard

There should be more details? Not all user cases are covered.

###Release Planning

Great, but try to experiment with syncing in first two weeks. You need to use an interface (repository pattern) instead of direct implementation of a class that works with elasticSearch. We can discuss this on a lab.

***
### Addressing Feedback

1. fixed grammar errors in Requirements Specification (uppercase/lowercase, button name in quotes, etc..)
2. Off-line behaviour was added on some use cases.
3. UC08.01, UC08.02 A search range of 5 km was set.
4. UC09.01, Toast a message if there is no Internet Connection.
5. few UI mockups were added, and more comments are added.
6. Release Planing was modified.
